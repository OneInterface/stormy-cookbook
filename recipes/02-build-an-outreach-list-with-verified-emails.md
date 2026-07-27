# Build an outreach list with verified emails (influencer email finder)

**Networks:** `instagram` · `tiktok` · `youtube` (the only three that support `/emails`)
**Endpoints:** `POST /api/v1/search` → `POST /api/v1/emails`
**Cost:** 50 fresh discovery results = **$4.00**, plus **$0.15 per email actually found** (misses are free)
**Difficulty:** 🟢 Beginner

---

## The problem

You have a niche and a budget. You want a CSV of creators with a real, verified email address in the last column — and you don't want to pay for the ones that come back empty.

## The rules you have to respect

1. `/search` and `/profile` **never** return contact fields. `email`, `business_email`, `contact_email`, `phone` and `phone_number` are recursively stripped server-side. `/emails` is the only path.
2. `/emails` supports **Instagram, TikTok and YouTube only**.
3. `targets` is **1–25 per call**. Longer lists must be chunked, each chunk with its own stable idempotency key.
4. You are billed **$0.15 per email found**, `$0.00` for a miss. `usage.billed_results` tells you exactly how many hit.
5. Only call it when a user explicitly asked for contact data.

## Full Python pipeline

```python
import csv
import os
import time
from itertools import islice

import requests

API = "https://stormy.ai/api/v1"
HEADERS = {"Authorization": f"Bearer {os.environ['STORMY_API_KEY']}"}
EMAIL_PLATFORMS = {"instagram", "tiktok", "youtube"}
MAX_TARGETS = 25


def post(path: str, body: dict, idempotency_key: str, timeout: int = 120) -> dict:
    response = requests.post(
        f"{API}{path}",
        headers={**HEADERS, "Idempotency-Key": idempotency_key},
        json=body,
        timeout=timeout,
    )
    if response.status_code == 429:
        wait = int(response.headers.get("Retry-After", "30"))
        time.sleep(wait)
        return post(path, body, idempotency_key, timeout)
    response.raise_for_status()
    return response.json()


def chunked(items: list, size: int):
    iterator = iter(items)
    while batch := list(islice(iterator, size)):
        yield batch


def handle_of(row: dict) -> str | None:
    """The identifier /emails accepts, per platform."""
    return row.get("handle") or row.get("username") or row.get("channel_id") or row.get("url")


def followers_of(row: dict) -> int:
    for key in ("follower_count", "followers", "subscribers"):
        if isinstance(row.get(key), int):
            return row[key]
    return 0


def build_outreach_list(platform: str, query: str, *, want: int = 50, campaign: str) -> list[dict]:
    assert platform in EMAIL_PLATFORMS, f"/emails supports {sorted(EMAIL_PLATFORMS)}"

    # 1. Discover. fresh=true because outreach on stale follower counts is embarrassing.
    found = post(
        "/search",
        {"platform": platform, "query": query, "limit": want, "fresh": True},
        idempotency_key=f"{campaign}:search",
    )
    creators = found["results"]
    print(f"{len(creators)} creators · ${found['usage']['cost_usd']}")

    # 2. Filter BEFORE spending on emails — this is where the money is saved.
    creators = [c for c in creators if 5_000 <= followers_of(c) <= 1_000_000]
    creators = [c for c in creators if handle_of(c)]
    by_handle = {handle_of(c): c for c in creators}
    print(f"{len(by_handle)} pass the filter")

    # 3. Enrich in batches of at most 25, each with its own stable key.
    rows, email_spend = [], 0.0
    for index, batch in enumerate(chunked(list(by_handle), MAX_TARGETS)):
        result = post(
            "/emails",
            {"platform": platform, "targets": batch},
            idempotency_key=f"{campaign}:emails:{index}",
        )
        email_spend += float(result["usage"]["cost_usd"])
        for hit in result["results"]:
            creator = by_handle[hit["target"]]
            rows.append(
                {
                    "platform": hit["platform"],
                    "handle": hit["target"],
                    "name": creator.get("nickname") or creator.get("full_name") or creator.get("name"),
                    "followers": followers_of(creator),
                    "url": creator.get("url"),
                    "email": hit.get("email") or "",
                    "found": hit["found"],
                }
            )
        print(f"batch {index}: {result['usage']['billed_results']} emails · ${result['usage']['cost_usd']}")

    print(f"email spend ${email_spend:.2f}")
    return rows


rows = build_outreach_list(
    "tiktok",
    "home espresso and coffee gear creators",
    want=50,
    campaign="espresso-q3-2026",
)

with open("outreach.csv", "w", newline="") as handle:
    writer = csv.DictWriter(handle, fieldnames=["platform", "handle", "name", "followers", "url", "email", "found"])
    writer.writeheader()
    writer.writerows(sorted(rows, key=lambda r: r["followers"], reverse=True))

hits = sum(1 for r in rows if r["found"])
print(f"{hits}/{len(rows)} emails → outreach.csv")
```

```
50 creators · $4.00
41 pass the filter
batch 0: 16 emails · $2.40
batch 1: 11 emails · $1.65
email spend $4.05
27/41 emails → outreach.csv
```

**$8.05 for 27 verified emails**, ~$0.30 each. The 14 misses cost nothing.

## The `/emails` request and response

```bash
curl -X POST 'https://stormy.ai/api/v1/emails' \
  -H "Authorization: Bearer $STORMY_API_KEY" \
  -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: espresso-q3-2026:emails:0' \
  -d '{
    "platform": "youtube",
    "targets": ["@buildwithalex", "@roofinginsights"]
  }'
```

```json
{
  "ok": true,
  "results": [
    { "platform": "youtube", "target": "@buildwithalex", "email": "alex@buildwithalex.com", "found": true },
    { "platform": "youtube", "target": "@roofinginsights", "email": null, "found": false }
  ],
  "usage": {
    "operation": "email_found",
    "metered_results": 1,
    "billed_results": 1,
    "cost_usd": "0.15",
    "credits": 15,
    "plan": "paid",
    "remaining_usage_usd": "20.80"
  },
  "note": "Only successful verified email finds are charged."
}
```

Note `metered_results: 1` for two targets — the miss is not metered.

## TypeScript

```ts
const API = "https://stormy.ai/api/v1";
const MAX_TARGETS = 25;

type EmailHit = { platform: string; target: string; email: string | null; found: boolean };

async function findEmails(
  platform: "instagram" | "tiktok" | "youtube",
  targets: string[],
  campaign: string,
): Promise<EmailHit[]> {
  const out: EmailHit[] = [];

  for (let i = 0; i < targets.length; i += MAX_TARGETS) {
    const batch = targets.slice(i, i + MAX_TARGETS);
    const response = await fetch(`${API}/emails`, {
      method: "POST",
      headers: {
        Authorization: `Bearer ${process.env.STORMY_API_KEY}`,
        "Content-Type": "application/json",
        "Idempotency-Key": `${campaign}:emails:${i / MAX_TARGETS}`,
      },
      body: JSON.stringify({ platform, targets: batch }),
    });

    if (response.status === 429) {
      const wait = Number(response.headers.get("Retry-After") ?? 30);
      await new Promise((r) => setTimeout(r, wait * 1000));
      i -= MAX_TARGETS; // retry this batch
      continue;
    }
    if (!response.ok) throw new Error(`${response.status} ${await response.text()}`);

    const { results, usage } = await response.json();
    console.log(`batch: ${usage.billed_results} found, $${usage.cost_usd}`);
    out.push(...results);
  }

  return out;
}
```

## Do it as a durable job instead

For anything over ~50 targets, queue it. A job survives your process dying, retries transient failures, and never double-charges.

```bash
curl -X POST 'https://stormy.ai/api/v1/jobs' \
  -H "Authorization: Bearer $STORMY_API_KEY" \
  -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: espresso-q3-2026:emails:0' \
  -d '{
    "operation": "find_emails",
    "arguments": {
      "platform": "tiktok",
      "targets": ["@homebarista", "@dialitin"]
    },
    "max_attempts": 5
  }'
```

Same 25-target ceiling applies inside a job. Full polling loop in [recipe 08](08-durable-jobs-for-large-collections.md).

## Cost control checklist

| Lever | Saving |
| --- | --- |
| Filter by follower band **before** `/emails` | Skips the long tail that rarely has a public email |
| Deduplicate handles across searches | Idempotency keys stop double-charging, but only for identical calls |
| Run discovery with `fresh=false` first | $0.01 vs $0.08 per result while you're still exploring |
| Call `GET /pricing?quantity=N&include_email=true` first | Free upper-bound estimate before you commit |

```bash
curl 'https://stormy.ai/api/v1/pricing?quantity=50&include_email=true'
# → {"estimate":{"quantity":50,"fresh_discovery_usd":"4.00","email_lookup_usd":"7.50","total_usd":"11.50", ...}}
```

That estimate is a **maximum** — it assumes every target yields an email. Real hit rates are lower, and you only pay for hits.

## Gotchas

- LinkedIn, X and Reddit have **no** `/emails`. A request with `"platform": "linkedin"` returns `400 invalid_request`.
- More than 25 targets in one call returns `400`, it does not silently truncate.
- Reusing an idempotency key returns the **original** result and the original charge — great for retries, wrong for "run it again to see if the email exists now".
- `email` is `null` when `found` is `false`. Don't `str()` it into your CSV without a guard.
- The `target` echoed back is exactly the string you sent, so key your join on that, not on a re-derived handle.

## Next

→ [03 · Enrich a CRM from handles](03-enrich-a-crm-from-handles.md) · [08 · Durable jobs](08-durable-jobs-for-large-collections.md)
