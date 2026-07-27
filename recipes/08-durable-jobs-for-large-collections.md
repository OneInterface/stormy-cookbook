# Durable jobs for large collections

**Networks:** all six
**Endpoints:** `POST /api/v1/jobs` · `GET /api/v1/jobs/{job_id}` · `GET /api/v1/jobs` · `DELETE /api/v1/jobs/{job_id}`
**Cost:** same rate card — **$8.00** per 100 fresh discovery results. Jobs add no fee.
**Difficulty:** 🔴 Advanced

---

## The problem

You need 1,000 results, or 400 verified emails, or anything that will outlive an HTTP request. Holding a socket open for ten minutes and hoping is not an architecture.

## What a durable job actually buys you

| | Synchronous call | Durable job |
| --- | --- | --- |
| Survives your process dying | ❌ | ✅ |
| Retries transient provider failures | ❌ | ✅ bounded exponential backoff |
| Behaviour on provider rate limit | `429` + `Retry-After`, you handle it | `throttled`, **no attempt consumed**, auto-resumes |
| Duplicate protection | Idempotency key on one request | Idempotency key on the whole job |
| Status timeline | — | `mcp_job_events` via `?include_events=true` |
| Cancellable | ❌ | ✅ while non-terminal |

## The three operations

`operation` must be one of `search_people`, `lookup_profile`, `find_emails`. `arguments` are exactly the body of the matching synchronous endpoint.

```jsonc
// search_people
{"operation": "search_people",
 "arguments": {"platform": "youtube", "query": "roofing creators in Ohio", "limit": 100, "fresh": true}}

// lookup_profile
{"operation": "lookup_profile",
 "arguments": {"target": "https://tiktok.com/@homebarista", "platform": "tiktok", "fresh": true, "include_posts": true}}

// find_emails  — still capped at 25 targets
{"operation": "find_emails",
 "arguments": {"platform": "instagram", "targets": ["@creator_one", "@creator_two"]}}
```

## Queue one

```bash
curl -X POST 'https://stormy.ai/api/v1/jobs' \
  -H "Authorization: Bearer $STORMY_API_KEY" \
  -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: ohio-roofers-2026-07' \
  -d '{
    "operation": "search_people",
    "arguments": {"platform": "youtube", "query": "roofing creators in Ohio", "limit": 100, "fresh": true},
    "delay_seconds": 0,
    "priority": 0,
    "max_attempts": 5
  }'
```

Returns **`202 Accepted`**:

```json
{
  "ok": true,
  "job": {
    "id": "5582fc8d-54ee-450a-9386-450010e92c4b",
    "status": "queued",
    "attempt": 0,
    "max_attempts": 5,
    "progress_current": 0,
    "progress_total": 100,
    "terminal": false,
    "delayed": false,
    "poll_after_seconds": 5,
    "next_action": "poll_after_delay",
    "can_cancel": true
  }
}
```

| Field | Range / meaning |
| --- | --- |
| `delay_seconds` | `0`–`604800` (seven days) |
| `priority` | `-10`–`10`, higher claimed first |
| `max_attempts` | `1`–`10`, exponential backoff between attempts |
| `poll_after_seconds` | **Wait exactly this long.** It reflects the real provider cooldown |
| `terminal` | `true` for `succeeded` / `failed` / `cancelled` — stop polling |
| `next_action` | `"poll_after_delay"` or `"stop"` |
| `can_cancel` | `true` while `queued` / `scheduled` / `throttled` / `retrying` |

## The eight statuses

```
queued ──► scheduled ──► running ──► succeeded   ✅ terminal
                │           │
                │           ├──► retrying ──► running        (transient error, consumes an attempt)
                │           ├──► throttled ──► running       (provider cooldown, NO attempt consumed)
                │           └──► failed                      ❌ terminal
                └──► cancelled                               ❌ terminal
```

`throttled` and `retrying` are **waiting states, not failures.** The single most common integration bug is treating them as an error and resubmitting.

## Python: a correct poller

```python
import os
import time
from dataclasses import dataclass

import requests

API = "https://stormy.ai/api/v1"
HEADERS = {"Authorization": f"Bearer {os.environ['STORMY_API_KEY']}"}
TERMINAL = {"succeeded", "failed", "cancelled"}


@dataclass
class JobError(Exception):
    job: dict

    def __str__(self) -> str:
        error = self.job.get("error") or {}
        return f"job {self.job.get('id')} {self.job.get('status')}: {error.get('code')} {error.get('message')}"


def start_job(operation: str, arguments: dict, *, idempotency_key: str,
              delay_seconds: int = 0, priority: int = 0, max_attempts: int = 5) -> dict:
    response = requests.post(
        f"{API}/jobs",
        headers={**HEADERS, "Idempotency-Key": idempotency_key},
        json={
            "operation": operation,
            "arguments": arguments,
            "delay_seconds": delay_seconds,
            "priority": priority,
            "max_attempts": max_attempts,
        },
        timeout=30,
    )
    response.raise_for_status()          # 202 on success
    return response.json()["job"]


def get_job(job_id: str, *, include_events: bool = False) -> dict:
    response = requests.get(
        f"{API}/jobs/{job_id}",
        headers=HEADERS,
        params={"include_events": str(include_events).lower()},
        timeout=30,
    )
    response.raise_for_status()
    return response.json()["job"]


def await_job(job_id: str, *, budget_seconds: int = 3600, on_tick=None) -> dict:
    """The only correct polling loop: obey poll_after_seconds, stop on terminal."""
    deadline = time.monotonic() + budget_seconds
    while True:
        job = get_job(job_id)

        if on_tick:
            on_tick(job)

        if job.get("terminal"):
            if job["status"] != "succeeded":
                raise JobError(job)
            return job

        if time.monotonic() >= deadline:
            raise TimeoutError(f"job {job_id} still {job['status']} after {budget_seconds}s")

        # NEVER a fixed sleep. The server tells you when it is worth asking again.
        time.sleep(max(1, int(job.get("poll_after_seconds") or 5)))


def show(job: dict) -> None:
    current, total = job.get("progress_current"), job.get("progress_total")
    bar = f"{current}/{total}" if total else str(current)
    print(f"  {job['status']:<10} attempt {job.get('attempt')}/{job.get('max_attempts')}  {bar}  {job.get('progress_message') or ''}")


job = start_job(
    "search_people",
    {"platform": "youtube", "query": "roofing creators in Ohio", "limit": 100, "fresh": True},
    idempotency_key="ohio-roofers-2026-07",
)
print("queued", job["id"])

done = await_job(job["id"], on_tick=show)
result = done.get("result") or {}
print(f"{len(result.get('results') or [])} results · ${(result.get('usage') or {}).get('cost_usd')}")
```

```
queued 5582fc8d-54ee-450a-9386-450010e92c4b
  queued     attempt 0/5  0/100  Queued
  running    attempt 1/5  38/100  Started
  throttled  attempt 1/5  38/100  Provider pool cooling down
  running    attempt 1/5  74/100
  succeeded  attempt 1/5  100/100  Completed
100 results · $8.00
```

Note the `throttled` step did **not** raise the attempt counter.

## Fan out 1,000 results across many jobs

`limit` is capped at 100 per search. Break the space into narrower queries rather than paginating — you get better coverage and less duplication.

```python
SLICES = [
    "roofing contractors in Ohio",
    "roof repair and storm damage creators Ohio",
    "commercial roofing companies Ohio",
    "gutter and siding contractors Ohio",
    "roofing sales training channels",
]

CAMPAIGN = "ohio-roofers-2026-07"

# 1. Queue everything. Stable keys mean a crashed script can just re-run this block.
jobs = {
    query: start_job(
        "search_people",
        {"platform": "youtube", "query": query, "limit": 100, "fresh": True},
        idempotency_key=f"{CAMPAIGN}:{index}",
        priority=0,
        max_attempts=5,
    )["id"]
    for index, query in enumerate(SLICES)
}

# 2. Collect. Do not let one failure discard four successes.
everything, spend, failures = {}, 0.0, []
for query, job_id in jobs.items():
    try:
        done = await_job(job_id, budget_seconds=1800)
    except (JobError, TimeoutError) as exc:
        failures.append((query, str(exc)))
        continue

    result = done.get("result") or {}
    spend += float((result.get("usage") or {}).get("cost_usd") or 0)
    for row in result.get("results") or []:
        key = row.get("channel_id") or row.get("handle") or row.get("url")
        if key:
            everything[key] = row       # dedupe across overlapping slices

print(f"{len(everything)} unique channels · ${spend:.2f}")
for query, reason in failures:
    print(f"FAILED {query}: {reason}")
```

```
384 unique channels · $38.72
```

Five overlapping slices returned 484 rows and 384 unique channels — the overlap is the price of coverage, and dedup is free.

## Email enrichment in 25-target batches

```python
from itertools import islice


def chunked(items, size):
    iterator = iter(items)
    while batch := list(islice(iterator, size)):
        yield batch


handles = [row.get("handle") for row in everything.values() if row.get("handle")]

email_jobs = {
    index: start_job(
        "find_emails",
        {"platform": "youtube", "targets": batch},
        idempotency_key=f"{CAMPAIGN}:emails:{index}",   # distinct stable key per batch
        max_attempts=5,
    )["id"]
    for index, batch in enumerate(chunked(handles, 25))
}

emails, email_spend = [], 0.0
for index, job_id in email_jobs.items():
    try:
        done = await_job(job_id, budget_seconds=1800)
    except (JobError, TimeoutError) as exc:
        print(f"batch {index} failed: {exc}")
        continue
    result = done.get("result") or {}
    email_spend += float((result.get("usage") or {}).get("cost_usd") or 0)
    emails.extend(hit for hit in (result.get("results") or []) if hit.get("found"))

print(f"{len(emails)} verified emails · ${email_spend:.2f}")
```

**Each batch needs its own stable key.** Reuse one key across batches and you'll get the first batch's result back every time.

## Recover instead of resubmitting

After a crash, ask what's already running before you spend again:

```python
response = requests.get(f"{API}/jobs", headers=HEADERS, params={"limit": 50}, timeout=30)
for job in response.json()["jobs"]:
    print(f"{job['id']}  {job['status']:<10} {job['operation']:<15} terminal={job['terminal']}")
```

Filter server-side with `?status=running`, `?status=throttled`, `?status=queued`, and so on.

## Cancel

```bash
curl -X DELETE 'https://stormy.ai/api/v1/jobs/5582fc8d-54ee-450a-9386-450010e92c4b' \
  -H "Authorization: Bearer $STORMY_API_KEY"
```

Works while `can_cancel` is `true` — `queued`, `scheduled`, `throttled` or `retrying`. A job already `running` will finish; cancel it and you'd still be billed for results the provider already returned.

## Debug with the event timeline

```python
job = get_job(job_id, include_events=True)
for event in job.get("events") or []:
    print(f"{event.get('created_at')}  {event.get('from_status')} → {event.get('to_status')}  {event.get('message') or ''}")
```

```
2026-07-26T09:14:02Z  None → queued        Queued
2026-07-26T09:14:07Z  queued → running     Started
2026-07-26T09:16:31Z  running → throttled  Provider pool cooling down
2026-07-26T09:19:04Z  throttled → running  Resumed after cooldown
2026-07-26T09:21:47Z  running → succeeded  Completed
```

This is how you prove to yourself that a slow job is upstream congestion, not your bug.

## TypeScript

```ts
const API = "https://stormy.ai/api/v1";
const auth = { Authorization: `Bearer ${process.env.STORMY_API_KEY}` };

type Job = {
  id: string;
  status: string;
  attempt: number;
  max_attempts: number;
  progress_current?: number;
  progress_total?: number | null;
  progress_message?: string | null;
  terminal: boolean;
  poll_after_seconds: number;
  next_action: "poll_after_delay" | "stop";
  can_cancel: boolean;
  result?: { results?: unknown[]; data?: unknown; usage?: { cost_usd: string } } | null;
  error?: { code?: string; message?: string } | null;
};

const sleep = (s: number) => new Promise((r) => setTimeout(r, s * 1000));

async function startJob(
  operation: "search_people" | "lookup_profile" | "find_emails",
  args: Record<string, unknown>,
  idempotencyKey: string,
  opts: { delaySeconds?: number; priority?: number; maxAttempts?: number } = {},
): Promise<Job> {
  const response = await fetch(`${API}/jobs`, {
    method: "POST",
    headers: { ...auth, "Content-Type": "application/json", "Idempotency-Key": idempotencyKey },
    body: JSON.stringify({
      operation,
      arguments: args,
      delay_seconds: opts.delaySeconds ?? 0,
      priority: opts.priority ?? 0,
      max_attempts: opts.maxAttempts ?? 5,
    }),
  });
  if (!response.ok) throw new Error(`${response.status} ${await response.text()}`);
  return (await response.json()).job;
}

async function awaitJob(jobId: string, budgetSeconds = 3600): Promise<Job> {
  const deadline = Date.now() + budgetSeconds * 1000;
  for (;;) {
    const response = await fetch(`${API}/jobs/${jobId}`, { headers: auth });
    if (!response.ok) throw new Error(`${response.status} ${await response.text()}`);
    const job: Job = (await response.json()).job;

    console.log(job.status, job.attempt, `${job.progress_current}/${job.progress_total ?? "?"}`);

    if (job.terminal) {
      if (job.status !== "succeeded") throw new Error(`${job.status}: ${job.error?.message}`);
      return job;
    }
    if (Date.now() > deadline) throw new Error(`timeout, still ${job.status}`);

    await sleep(Math.max(1, job.poll_after_seconds || 5));
  }
}

const job = await startJob(
  "search_people",
  { platform: "youtube", query: "roofing creators in Ohio", limit: 100, fresh: true },
  "ohio-roofers-2026-07",
);
const done = await awaitJob(job.id);
console.log(done.result?.results?.length, "results, $", done.result?.usage?.cost_usd);
```

## From an MCP agent

Same queue, different surface:

```
start_social_job(operation, arguments, idempotency_key, delay_seconds, priority, max_attempts)
get_social_job(job_id)
list_social_jobs(status, limit)
cancel_social_job(job_id)
```

A job started over REST is visible to `list_social_jobs`, and vice versa. See [recipe 09](09-agent-workflows-with-mcp.md).

## Gotchas

| Mistake | What happens |
| --- | --- |
| Fixed `sleep(2)` polling loop | You burn requests and earn a `429`. Use `poll_after_seconds` |
| Treating `throttled` / `retrying` as failure | You resubmit and pay twice for the same work |
| One idempotency key for all email batches | Every batch returns batch 0's result |
| `limit` > 100 | `400 invalid_request` |
| More than 25 email targets in one job | `400 invalid_request` — the cap applies inside jobs too |
| Not persisting `job.id` | You cannot recover after a crash. `GET /jobs` is your fallback |
| Assuming `result` exists on a failed job | Read `error.code` and `error.message` instead |

## Next

→ [09 · Use Stormy from an MCP agent](09-agent-workflows-with-mcp.md) · [10 · Errors, rate limits and billing](10-errors-rate-limits-and-billing.md)
