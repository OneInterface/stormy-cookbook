# Monitor a creator over time (scheduled social profile snapshots)

**Networks:** all six
**Endpoints:** `POST /api/v1/jobs` (`lookup_profile`) → `GET /api/v1/jobs/{job_id}`
**Cost:** **$0.05** per fresh snapshot ($1.50/month daily, per creator)
**Difficulty:** 🟡 Intermediate

---

## The problem

"Did that creator grow after we sponsored them?" needs a time series, and a time series needs a snapshot taken on a schedule that survives your laptop closing.

## Two ways to schedule

| Approach | Use when |
| --- | --- |
| Your cron → `POST /profile` with `fresh=true` | You already have a scheduler and want the row synchronously |
| `POST /jobs` with `delay_seconds` | You want Stormy to hold the work, retry it, and survive your process dying |

`delay_seconds` accepts **0 to 604800** (seven days), so a durable job can schedule itself up to a week ahead — including chaining tomorrow's snapshot at the end of today's.

## Snapshot as a durable job

```bash
curl -X POST 'https://stormy.ai/api/v1/jobs' \
  -H "Authorization: Bearer $STORMY_API_KEY" \
  -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: snapshot:homebarista:2026-07-26' \
  -d '{
    "operation": "lookup_profile",
    "arguments": {
      "target": "https://tiktok.com/@homebarista",
      "platform": "tiktok",
      "fresh": true,
      "include_posts": true
    },
    "delay_seconds": 0,
    "priority": 0,
    "max_attempts": 5
  }'
```

```json
{
  "ok": true,
  "job": {
    "id": "5582fc8d-54ee-450a-9386-450010e92c4b",
    "status": "queued",
    "attempt": 0,
    "max_attempts": 5,
    "terminal": false,
    "delayed": false,
    "poll_after_seconds": 5,
    "next_action": "poll_after_delay",
    "can_cancel": true
  }
}
```

The idempotency key contains the **date**, so re-running your cron twice on the same day is free and returns the same job.

## Python: a complete daily tracker

```python
import json
import os
import sqlite3
import time
from datetime import date, datetime, timezone

import requests

API = "https://stormy.ai/api/v1"
HEADERS = {"Authorization": f"Bearer {os.environ['STORMY_API_KEY']}"}
TERMINAL = {"succeeded", "failed", "cancelled"}

WATCHLIST = [
    ("tiktok", "https://tiktok.com/@homebarista"),
    ("youtube", "https://youtube.com/@buildwithalex"),
    ("instagram", "https://instagram.com/nasa"),
]

db = sqlite3.connect("snapshots.db")
db.execute(
    """CREATE TABLE IF NOT EXISTS snapshots (
         taken_on TEXT, platform TEXT, target TEXT,
         audience INTEGER, content_count INTEGER, raw TEXT,
         PRIMARY KEY (taken_on, target))"""
)


def start_snapshot(platform: str, target: str, day: str) -> str:
    response = requests.post(
        f"{API}/jobs",
        headers={**HEADERS, "Idempotency-Key": f"snapshot:{target}:{day}"},
        json={
            "operation": "lookup_profile",
            "arguments": {"target": target, "platform": platform, "fresh": True},
            "max_attempts": 5,
        },
        timeout=30,
    )
    response.raise_for_status()
    return response.json()["job"]["id"]


def await_job(job_id: str, *, budget_seconds: int = 900) -> dict:
    """Poll on the server's schedule. throttled and retrying are WAITING, not failure."""
    deadline = time.monotonic() + budget_seconds
    while time.monotonic() < deadline:
        response = requests.get(f"{API}/jobs/{job_id}", headers=HEADERS, timeout=30)
        response.raise_for_status()
        job = response.json()["job"]

        if job.get("terminal"):
            return job

        wait = max(1, int(job.get("poll_after_seconds") or 5))
        print(f"  {job['status']} (attempt {job.get('attempt')}) → sleeping {wait}s")
        time.sleep(wait)

    raise TimeoutError(f"job {job_id} still {job.get('status')} after {budget_seconds}s")


def audience_of(data: dict) -> int | None:
    for key in ("follower_count", "followers", "subscribers", "karma"):
        if isinstance(data.get(key), int):
            return data[key]
    return None


def content_count_of(data: dict) -> int | None:
    for key in ("video_count", "videos_count", "posts_count", "total_posts"):
        if isinstance(data.get(key), int):
            return data[key]
    return None


day = date.today().isoformat()
jobs = {target: start_snapshot(platform, target, day) for platform, target in WATCHLIST}

for target, job_id in jobs.items():
    print(f"{target} → {job_id}")
    job = await_job(job_id)

    if job["status"] != "succeeded":
        print(f"  !! {job['status']}: {job.get('error')}")
        continue

    # A succeeded lookup_profile job carries the same payload the sync endpoint returns.
    result = job.get("result") or {}
    data = result.get("data") or {}
    db.execute(
        "INSERT OR REPLACE INTO snapshots VALUES (?,?,?,?,?,?)",
        (
            day,
            data.get("platform"),
            target,
            audience_of(data),
            content_count_of(data),
            json.dumps(data),
        ),
    )
    db.commit()
    print(f"  ok · audience {audience_of(data)}")
```

## The growth report

```python
rows = db.execute(
    """SELECT target, taken_on, audience FROM snapshots
       WHERE audience IS NOT NULL ORDER BY target, taken_on"""
).fetchall()

series: dict[str, list[tuple[str, int]]] = {}
for target, taken_on, audience in rows:
    series.setdefault(target, []).append((taken_on, audience))

for target, points in series.items():
    if len(points) < 2:
        continue
    (first_day, first_value), (last_day, last_value) = points[0], points[-1]
    delta = last_value - first_value
    pct = delta / first_value if first_value else 0
    days = (datetime.fromisoformat(last_day) - datetime.fromisoformat(first_day)).days or 1
    print(f"{target:<45} {first_value:>9,} → {last_value:>9,}  {delta:+,}  ({pct:+.2%} over {days}d, {delta/days:+,.0f}/day)")
```

```
https://tiktok.com/@homebarista               181,200 →   184,000   +2,800  (+1.55% over 30d, +93/day)
https://youtube.com/@buildwithalex             98,400 →    97,900     -500  (-0.51% over 30d, -17/day)
```

## Schedule the next run from inside the current one

No external cron needed — chain the jobs:

```python
TOMORROW = 24 * 60 * 60

requests.post(
    f"{API}/jobs",
    headers={**HEADERS, "Idempotency-Key": f"snapshot:{target}:{tomorrow_iso}"},
    json={
        "operation": "lookup_profile",
        "arguments": {"target": target, "platform": platform, "fresh": True},
        "delay_seconds": TOMORROW,   # max 604800 = 7 days
        "priority": -2,              # background work yields to interactive calls
        "max_attempts": 5,
    },
    timeout=30,
)
```

`priority` runs from **−10 to 10**; higher is claimed first. Give monitoring a negative priority so a user waiting on a live search always jumps the queue.

## Watch the timeline when something looks stuck

```bash
curl "https://stormy.ai/api/v1/jobs/5582fc8d-54ee-450a-9386-450010e92c4b?include_events=true" \
  -H "Authorization: Bearer $STORMY_API_KEY"
```

The `events` array is the complete status history — `queued` → `running` → `throttled` → `running` → `succeeded` — with timestamps. Use it to tell "the provider is busy" apart from "my job is broken".

## List what's already running before you queue more

```bash
curl "https://stormy.ai/api/v1/jobs?status=running&limit=20" \
  -H "Authorization: Bearer $STORMY_API_KEY"
```

## Gotchas

- Poll **only** after `poll_after_seconds`. It reflects the real provider cooldown, so ignoring it wastes requests and gets you rate-limited.
- `throttled` and `retrying` are **non-terminal waiting states**, not failures. Never resubmit while `terminal` is `false`.
- A throttled job does **not** consume an attempt. Your `max_attempts` budget is for real errors.
- Store the raw `data` blob. Fields you don't care about today are the ones you'll want next quarter, and you cannot backfill history.
- `fresh=true` is the whole point here. A cached snapshot at $0.01 may be identical to yesterday's and your time series will be flat and wrong.

## Next

→ [08 · Durable jobs for large collections](08-durable-jobs-for-large-collections.md)
