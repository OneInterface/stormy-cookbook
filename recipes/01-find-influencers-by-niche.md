# Find influencers by niche (TikTok, YouTube, Instagram creator search API)

**Networks:** `tiktok` · `youtube` · `instagram` (works on `x`, `linkedin`, `reddit` too)
**Endpoints:** `POST /api/v1/search`
**Cost:** 25 cached results = **$0.25** · 25 fresh results = **$2.00**
**Difficulty:** 🟢 Beginner

---

## The problem

You need a shortlist of creators in a niche — "home espresso", "roofing contractors in Ohio", "indie game devs" — with real follower counts, not a Google search.

## What you'll build

A single call that turns a plain-English description into a ranked list of creators, then a small filter that keeps the ones worth contacting.

## The one call

```bash
curl -X POST 'https://stormy.ai/api/v1/search' \
  -H "Authorization: Bearer $STORMY_API_KEY" \
  -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: espresso-tiktok-2026-07' \
  -d '{
    "platform": "tiktok",
    "query": "home espresso and coffee gear creators",
    "limit": 25,
    "fresh": false
  }'
```

| Parameter | Type | Default | Notes |
| --- | --- | --- | --- |
| `platform` | string | — | `instagram`, `youtube`, `tiktok`, `x`, `linkedin`, `reddit` |
| `query` | string | — | Plain language. Describe the people, don't write boolean syntax |
| `limit` | integer | `10` | 1–100 |
| `fresh` | boolean | `false` | `false` reads the cache at $0.01/result; `true` calls a live provider at $0.08/result |

## Python: search, filter, rank

```python
import os

import requests

API = "https://stormy.ai/api/v1"
HEADERS = {"Authorization": f"Bearer {os.environ['STORMY_API_KEY']}"}


def search(platform: str, query: str, limit: int = 25, fresh: bool = False) -> dict:
    response = requests.post(
        f"{API}/search",
        headers={**HEADERS, "Idempotency-Key": f"{platform}:{query}:{limit}:{fresh}"},
        json={"platform": platform, "query": query, "limit": limit, "fresh": fresh},
        timeout=90,
    )
    response.raise_for_status()
    return response.json()


def followers(row: dict) -> int:
    """Follower count lives under a different key on every network."""
    for key in ("follower_count", "followers", "subscribers"):
        value = row.get(key)
        if isinstance(value, int):
            return value
    return 0


payload = search("tiktok", "home espresso and coffee gear creators", limit=25)

shortlist = [row for row in payload["results"] if 10_000 <= followers(row) <= 500_000]
shortlist.sort(key=followers, reverse=True)

for row in shortlist:
    print(f"{followers(row):>9,}  {row.get('handle'):<22} {row.get('url')}")

usage = payload["usage"]
print(f"\n{usage['billed_results']} billed · ${usage['cost_usd']} · {usage['remaining_usage_usd']} left")
```

```
  184,000  @homebarista           https://tiktok.com/@homebarista
   96,400  @dialitin              https://tiktok.com/@dialitin
   41,900  @cheapespresso         https://tiktok.com/@cheapespresso

25 billed · $0.25 · 24.75 left
```

## TypeScript

```ts
const API = "https://stormy.ai/api/v1";

type SearchResponse = {
  ok: boolean;
  platform: string;
  query: string;
  fresh: boolean;
  results: Record<string, unknown>[];
  usage: {
    operation: string;
    metered_results: number;
    billed_results: number;
    cost_usd: string;
    credits: number;
    plan: string;
    remaining_usage_usd: string | null;
  };
};

async function search(
  platform: string,
  query: string,
  limit = 25,
  fresh = false,
): Promise<SearchResponse> {
  const response = await fetch(`${API}/search`, {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.STORMY_API_KEY}`,
      "Content-Type": "application/json",
      "Idempotency-Key": `${platform}:${query}:${limit}:${fresh}`,
    },
    body: JSON.stringify({ platform, query, limit, fresh }),
  });
  if (!response.ok) throw new Error(`${response.status} ${await response.text()}`);
  return response.json();
}

const followers = (row: Record<string, unknown>): number =>
  (["follower_count", "followers", "subscribers"]
    .map((k) => row[k])
    .find((v) => typeof v === "number") as number) ?? 0;

const { results, usage } = await search("tiktok", "home espresso and coffee gear creators");

results
  .filter((r) => followers(r) >= 10_000 && followers(r) <= 500_000)
  .sort((a, b) => followers(b) - followers(a))
  .forEach((r) => console.log(followers(r), r.handle, r.url));

console.log(`$${usage.cost_usd} spent, ${usage.remaining_usage_usd} left`);
```

## Same query, other networks

```python
QUERIES = {
    "tiktok": "home espresso and coffee gear creators",
    "youtube": "espresso machine review channels",
    "instagram": "specialty coffee and home barista accounts",
}

for platform, query in QUERIES.items():
    payload = search(platform, query, limit=15)
    print(platform, len(payload["results"]), "results", "$" + payload["usage"]["cost_usd"])
```

The per-network follower field differs — that is why `followers()` above tries three keys:

| Network | Follower field | Handle field |
| --- | --- | --- |
| TikTok | `follower_count` | `handle` |
| Instagram | `follower_count` | `username` |
| YouTube | `subscribers` | `handle` |
| X | `followers` | `handle` |
| LinkedIn | `followers` | `linkedin_url` |
| Reddit | *(n/a — authors carry `karma`)* | `author` |

## When to set `fresh=true`

| You need | `fresh` | Price |
| --- | --- | --- |
| "Who is in this niche?" | `false` | $0.01/result |
| A shortlist you'll act on today | `false`, then a fresh `/profile` on the top 10 | $0.01 + $0.05 each |
| Follower counts accurate as of right now | `true` | $0.08/result |

Cheapest correct pattern for a 100-name longlist you'll narrow to 10:

```python
longlist = search("tiktok", "home espresso creators", limit=100)          # $1.00
top10 = sorted(longlist["results"], key=followers, reverse=True)[:10]

for row in top10:                                                          # $0.50
    fresh = requests.post(
        f"{API}/profile",
        headers=HEADERS,
        json={"target": row["url"], "fresh": True},
        timeout=90,
    ).json()["data"]
    print(fresh.get("handle"), fresh.get("follower_count"))
```

**$1.50 total** instead of `$8.00` for a fully fresh search.

## Gotchas

- `limit` is hard-capped at **100**. For more, run several narrower queries or use a [durable job](08-durable-jobs-for-large-collections.md).
- `/search` **never** returns emails. That is a server-side strip, not an omission. Use [`/emails`](02-build-an-outreach-list-with-verified-emails.md).
- Reddit search returns *threads*, not creators. See [recipe 07](07-reddit-topic-listening.md).
- Every platform-specific field is nullable. Use `.get()`.
- The free preview (no key) exposes cached **TikTok** results only, capped at 50 results per rolling 30 days.

## Next

→ [02 · Build an outreach list with verified emails](02-build-an-outreach-list-with-verified-emails.md)
