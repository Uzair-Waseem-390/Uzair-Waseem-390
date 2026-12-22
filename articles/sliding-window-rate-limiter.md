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

## Status and a lesson

The middleware is implemented and sits in `backend/middleware.py`, but in `settings.MIDDLEWARE` it is currently commented out. There is also an ordering subtlety. JWT authentication happens inside DRF views, so a middleware that runs before them sees every request as anonymous. To get real per-user limits, the middleware has to resolve the JWT user itself or run after authentication. I'm documenting this rather than hiding it, because "implemented" and "enforced" are different claims.
