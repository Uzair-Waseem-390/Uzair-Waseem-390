# Keeping Redis Workloads Separate: Key Prefixes First, DB Indexes When You Can

*Written from the GazaBridge backend (Django, DRF, Celery, Channels).*

GazaBridge uses one Redis server for five different jobs:

| Workload | Keys | Loss if wiped |
|---|---|---|
| Celery broker and results | Celery queues | Queued emails are lost |
| Channels layer | `asgi:*` | In-flight chat messages are lost |
| API cache | `django_cache:*` | Slower responses until it refills |
| Auth state | `auth:refresh:*`, `auth:blacklist:*` | Everyone is logged out |
| Rate limiting | `rl:user:*`, `rl:ip:*` | Counters reset |

Each one fails differently, and each is wiped for different reasons. A cache flush after a deploy is normal. A token flush logs every user out. Mixing them in one flat keyspace makes "just flush Redis" a dangerous sentence.

## Two layers of separation

**1. Key prefixes (always on).** The cache uses `KEY_PREFIX = "django_cache"`. Auth keys are `auth:blacklist:{jti}` and a refresh-token key per `jti`. The rate limiter uses `rl:user:{id}` and `rl:ip:{ip}`. You can inspect or delete one workload with `SCAN MATCH` and never touch the others.

**2. A separate DB index per workload (when the provider allows it).** Settings read three variables:

```python
REDIS_BROKER_DB     = int(os.getenv("REDIS_BROKER_DB", 0))      # Celery + Channels
REDIS_CACHE_DB      = int(os.getenv("REDIS_CACHE_DB", 0))       # cache + auth tokens
REDIS_RATE_LIMIT_DB = int(os.getenv("REDIS_RATE_LIMIT_DB", 0))  # rate-limit counters

CACHES = {"default": {
    "BACKEND": "django.core.cache.backends.redis.RedisCache",
    "LOCATION": f"{REDIS_URL}/{REDIS_CACHE_DB}",
    "KEY_PREFIX": "django_cache",
}}
CELERY_BROKER_URL = f"{REDIS_URL}/{REDIS_BROKER_DB}"
```

Locally you can set them to `0`, `1` and `2` and use `FLUSHDB` on one without touching the rest.

## Why the defaults are all 0

Several managed Redis plans only expose database 0. If the code hard-coded DB 1 and 2, the app would fail on exactly the hosted plan most people deploy to. So the safe default is "prefixes only", and DB indexes are an opt-in upgrade.

## A bug this exposed

An earlier version of the settings had comments describing a DB 0 / 1 / 2 layout, but the code didn't match: the rate limiter was on DB 0, and the cache passed `'db': 1` as an option while the URL path said `/0`. When the URL contains a database, it takes precedence over client options, so the comment described a design the code didn't implement. Moving the choice into three explicit variables made the layout visible in one place and testable.

**Takeaway:** a comment describing infrastructure is a claim. Put the claim in config the code actually reads.

## One more rule: fail on purpose

The blacklist check treats a Redis error as "blacklisted" (fail closed), because letting a revoked token through is worse than a brief outage. The rate limiter does the opposite and fails open, because blocking all traffic when a counter store blips is worse than skipping a limit for a minute. Choose per workload, and write it down.
