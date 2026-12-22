# A Sliding-Window Rate Limiter in Django Middleware

*Written from `backend/middleware.py` in GazaBridge.*

The goal: limit each client to N requests per minute, using O(1) memory per client, with a single Redis round trip, and without trusting spoofable headers.

## The algorithm: sliding window counter

A fixed window ("100 requests per clock minute") lets a client send 100 requests at 12:00:59 and 100 more at 12:01:00. A true sliding log fixes that but stores every timestamp.

The sliding **window counter** keeps two counters per client, the current window and the previous one, and weights the previous one by how much of it still overlaps the sliding window:

```python
current_slot = int(now) // window
elapsed = now - current_slot * window
prev_weight = 1.0 - elapsed / window

estimated = prev_count * prev_weight + curr_count
allowed = estimated <= limit
```

Ten seconds into a 60-second window, about 83% of the previous window's traffic still counts. The result approximates a true sliding window with two keys per client.

## One round trip

```python
pipe = redis.pipeline()
pipe.incr(curr_key)
pipe.expire(curr_key, window * 2)   # covers the current and the next window
pipe.get(prev_key)
curr, _, prev = pipe.execute()
```

`INCR` is atomic, so concurrent requests can't lose updates. The `EXPIRE` makes keys clean themselves up; nothing needs a cleanup job.

## Who is "a client"?

```python
if request.user.is_authenticated:
    return f"rl:user:{request.user.id}"
return f"rl:ip:{ip}"
```

Authenticated users are keyed by id (stable, hard to fake). Anonymous traffic is keyed by IP. The tiers are configurable: 100 per minute for users, 20 for anonymous clients.

## Not trusting `X-Forwarded-For`

Behind a proxy, `REMOTE_ADDR` is the proxy, so you need the forwarded header. But any client can send that header. The rule:

```python
if remote_addr in settings.RATE_LIMIT_TRUSTED_PROXIES:
    xff = request.META.get("HTTP_X_FORWARDED_FOR", "")
    if xff:
        return xff.split(",")[0].strip()
return remote_addr
```

The forwarded header is only honored when the direct connection comes from a proxy you listed. Otherwise a client could rotate fake IPs and never hit the limit.

## Failure modes

- **Redis is down:** the pipeline raises, the limiter logs and **fails open**. A broken counter store should not take the API down.
- **Unexpected error in the middleware:** also logged and skipped, never raised.
- **Over the limit:** `429` with `{"detail": "Too many requests."}`.

## A bug I found while writing this

The first version keyed clients with `request.user.is_authenticated`. But DRF authenticates JWTs inside the view, after middleware has run, so `request.user` was always anonymous there. Every request would have been counted per IP at the anonymous limit, and the 100-per-minute user tier would never have applied. (The middleware was also commented out in settings, so nothing was enforced at all.)

The fix: the middleware validates the Bearer token itself with the same authentication class DRF uses, which checks signature, expiry and the logout blacklist, and reads the user id claim. That needs no database query. An invalid, expired or revoked token falls back to the anonymous, per-IP tier.

Two smaller fixes came from writing tests with an in-memory fake Redis:

- `pipeline()` was created outside the `try`, so a Redis outage escaped the counter instead of failing open. It's inside the `try` now.
- The limiter is switched off while running the Django test suite (so 140+ tests aren't throttled), and it has its own tests that switch it back on: tier limits, previous-window weighting, spoofed `X-Forwarded-For`, revoked tokens, `Retry-After`, and Redis failure.

**Lesson:** "implemented" and "enforced" are different claims. Only a test that sends real-looking requests through the middleware tells you which one you have.
