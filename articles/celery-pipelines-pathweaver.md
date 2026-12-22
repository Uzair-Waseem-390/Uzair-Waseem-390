# Chained Celery Tasks Without a Scheduler: Lessons from PathWeaver

*Written from `jobs/tasks.py` and `ai_agent/job_analyzer.py` in PathWeaver.*

PathWeaver scrapes remote job boards, scores each job against a parsed resume with an LLM, and emails a tailored resume. It runs as chained Celery tasks. It does **not** use Celery Beat, and that was a deliberate choice.

## The shape of the pipeline

```
scraper task  ->  (if new jobs saved)  ->  analysis task  ->  email
```

Each scraper saves jobs, then dispatches analysis only if something new was saved:

```python
if total_saved > 0:
    run_job_analysis_task.apply_async(countdown=1)
```

Views call `.delay()` and return a task id immediately, so the request never waits on scraping or an LLM.

## Idempotence in the task, not in a scheduler

Instead of a Beat schedule, every scraper task starts with a guard that reads its own run log:

```python
if not force and not ScraperLogSelector.should_run_scraper("joinrise", hours=24):
    return {"skipped": True, "reason": "ran_recently"}
```

A `finally` block always writes a `ScraperRunLog` row (found, saved, status, error). Consequences:

- Triggering the task twice is harmless. The second call exits early.
- One worker process is enough; there's no second `beat` process to deploy or keep alive.
- `force=True` lets an operator override the guard.
- The log gives a free "what happened on the last run" view.

The trade-off is honest: nothing triggers the work on its own, so something (a user action, a management command, an external cron) must start it. For a per-user job assistant that's acceptable.

## Handling a flaky, rate-limited LLM

The analyzer tries a primary model and a fallback. On a 429 it parses the retry delay out of the provider's error text (several message formats), waits, and retries up to a limit. If every model and attempt is exhausted it raises `RateLimitExhausted`, which the task catches, logs to the database and turns into a clear "retry later" result for the user, rather than a stack trace.

Two smaller decisions:

- **One agent per user per run**, reused for all of that user's jobs, instead of rebuilding an HTTP client per job (which caused errors).
- **Pydantic validation** of LLM output, and each user's API key stored encrypted (Fernet).

## Takeaways

1. A scheduler is one more thing to run. If the work can be made idempotent, a guard inside the task may be simpler.
2. Chain on a condition (`if total_saved > 0`), not unconditionally.
3. Treat external quotas as a normal state with its own result type, not as an exception.
