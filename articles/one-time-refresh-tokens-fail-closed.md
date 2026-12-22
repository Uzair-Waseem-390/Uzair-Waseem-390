# One-Time Refresh Tokens and a Fail-Closed Blacklist with Redis

*Written from `auth_app` in GazaBridge (Django REST Framework + SimpleJWT).*

Stateless JWTs are great until you need to log someone out. GazaBridge keeps JWTs for speed but adds a small amount of Redis state to get revocation right.

## The design

- Access tokens live **15 minutes**. Refresh tokens live **7 days**.
- On login, the refresh token's `jti` is stored in Redis with a TTL equal to its lifetime.
- **Refresh tokens are one-time use.** Refreshing checks the `jti` exists, deletes it, then issues a new pair and stores the new `jti`.
- **Logout** deletes the refresh `jti` and puts the access token's `jti` in `auth:blacklist:{jti}` with a TTL equal to the access token's remaining life.
- A custom authentication class checks that blacklist on every authenticated request.

## Why one-time refresh

If a refresh token is stolen and used, the real user's next refresh fails, because the `jti` is already gone. A reused token becomes a visible signal instead of a silent second session.

## Why the blacklist TTL matters

Blacklisting only has to last as long as the token could otherwise be valid. Setting the TTL to the access token's remaining lifetime means the blacklist can never grow without bound and needs no cleanup job.

## Fail closed

```python
def is_access_token_blacklisted(jti):
    try:
        return cache.get(_BLACKLIST_KEY.format(jti=jti)) is not None
    except Exception:
        logger.exception("Redis error checking blacklist jti=%s", jti)
        return True   # Redis down -> treat as blacklisted
```

If Redis is unreachable, the check returns "blacklisted", so the request is rejected. This is a conscious trade: during a Redis outage users get 401s instead of a window in which logged-out tokens work again. For a platform used by vulnerable people, I chose the safe failure.

(Not every Redis dependency should fail this way. The rate limiter fails open, because stopping all traffic over a counter outage is worse than skipping a limit briefly.)

## Where the state lives

Both the refresh store and the blacklist use the Django cache, under `auth:*` keys, so they share a Redis workload with the cache but are separable by prefix. Because losing this state logs everyone out, it should be kept apart from throwaway cache data when the Redis provider supports multiple databases (`REDIS_CACHE_DB`).

## Tested

The auth app has 37 tests, and the whole project has 140+ covering auth, chat, password reset and users.
