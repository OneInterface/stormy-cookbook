# Enrich a CRM from handles (social profile lookup API)

**Networks:** all six — `instagram` · `youtube` · `tiktok` · `x` · `linkedin` · `reddit`
**Endpoints:** `POST /api/v1/profile`
**Cost:** **$0.01** per cached row · **$0.05** per fresh row
**Difficulty:** 🟢 Beginner

---

## The problem

Your CRM has a `social_url` column full of `https://instagram.com/…`, `@handles`, LinkedIn URLs and YouTube channel IDs. You want follower counts, bios and engagement next to each one — without writing six parsers.

## The one thing to know

`POST /profile` takes a `target` and figures out the rest. `platform` is **optional** when the target is a URL from a recognised domain:

| Target you pass | Platform inferred |
| --- | --- |
| `https://tiktok.com/@homebarista` | `tiktok` |
| `https://www.youtube.com/@buildwithalex` | `youtube` |
| `https://youtu.be/…` | `youtube` |
| `https://instagram.com/nasa` | `instagram` |
| `https://x.com/…` or `https://twitter.com/…` | `x` |
| `https://linkedin.com/in/…` | `linkedin` |
| `https://reddit.com/…` | `reddit` |
| `@homebarista` (bare handle) | **you must pass `platform`** |

The response body key is **`data`**, not `profile`:

```json
{
  "ok": true,
  "data": { "handle": "@homebarista", "follower_count": 184000, "...": "..." },
  "usage": { "operation": "cached_result", "billed_results": 1, "cost_usd": "0.01", "...": "..." }
}
```

## Python: enrich a CSV in place

```python
import csv
import os
import time

import requests

API = "https://stormy.ai/api/v1"
HEADERS = {"Authorization": f"Bearer {os.environ['STORMY_API_KEY']}"}

# One normalized shape out of six different field vocabularies.
FOLLOWER_KEYS = ("follower_count", "followers", "subscribers")
NAME_KEYS = ("name", "full_name", "nickname", "author")
HANDLE_KEYS = ("handle", "username", "author", "channel_id", "id")
BIO_KEYS = ("biography", "description", "signature", "headline")


def first(row: dict, keys: tuple[str, ...]):
    for key in keys:
        value = row.get(key)
        if value not in (None, ""):
            return value
    return None


def lookup(target: str, *, platform: str | None = None, fresh: bool = False, include_posts: bool = False) -> dict | None:
    body = {"target": target, "platform": platform, "fresh": fresh, "include_posts": include_posts}
    response = requests.post(
        f"{API}/profile",
        headers={**HEADERS, "Idempotency-Key": f"crm:{target}:{fresh}"},
        json=body,
        timeout=90,
    )

    if response.status_code == 429:
        time.sleep(int(response.headers.get("Retry-After", "30")))
        return lookup(target, platform=platform, fresh=fresh, include_posts=include_posts)
    if response.status_code == 400:
        print(f"skip {target}: {response.text[:120]}")
        return None
    response.raise_for_status()

    payload = response.json()
    return {"data": payload.get("data"), "cost": float(payload["usage"]["cost_usd"])}


def normalize(data: dict) -> dict:
    return {
        "platform": data.get("platform"),
        "handle": first(data, HANDLE_KEYS),
        "name": first(data, NAME_KEYS),
        "url": data.get("url") or data.get("linkedin_url") or data.get("author_url") or data.get("post_url"),
        "followers": first(data, FOLLOWER_KEYS),
        "bio": first(data, BIO_KEYS),
        "verified": data.get("verified", data.get("is_verified")),
        "country": data.get("country"),
        "engagement_rate": data.get("avg_engagement_rate") or data.get("engagement_rate"),
    }


spent = 0.0
enriched = []

with open("crm.csv") as handle:
    for row in csv.DictReader(handle):
        result = lookup(row["social_url"], fresh=False)   # $0.01 each
        if not result or not result["data"]:
            enriched.append({**row, "status": "not_found"})
            continue
        spent += result["cost"]
        enriched.append({**row, **normalize(result["data"]), "status": "ok"})

print(f"enriched {len(enriched)} rows for ${spent:.2f}")

with open("crm_enriched.csv", "w", newline="") as handle:
    writer = csv.DictWriter(handle, fieldnames=list(enriched[0]))
    writer.writeheader()
    writer.writerows(enriched)
```

## The field map, per network

`/profile` returns the source's own vocabulary. This is the mapping the `normalize()` above encodes:

| Concept | Instagram | YouTube | TikTok | X | LinkedIn | Reddit |
| --- | --- | --- | --- | --- | --- | --- |
| handle | `username` | `handle` | `handle` | `handle` | `linkedin_url` | `author` |
| display name | `full_name` | `name` | `nickname` | `name` | `name` | `author` |
| audience size | `follower_count` | `subscribers` | `follower_count` | `followers` | `followers` | `karma` |
| bio | `biography` | `description` | `signature` | `description` | `headline` | — |
| verified | `is_verified` | — | `verified` | `verified` | — | — |
| content count | `posts_count` | `videos_count` | `video_count` | `posts_count` | `total_posts` | — |

Full lists: `GET /api/v1/capabilities` → `fields_by_platform`.

## TypeScript

```ts
const API = "https://stormy.ai/api/v1";

type ProfileResponse = {
  ok: boolean;
  data: Record<string, unknown> | null;
  usage: { operation: string; billed_results: number; cost_usd: string; remaining_usage_usd: string | null };
};

async function lookupProfile(
  target: string,
  opts: { platform?: string; fresh?: boolean; includePosts?: boolean } = {},
): Promise<ProfileResponse> {
  const response = await fetch(`${API}/profile`, {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.STORMY_API_KEY}`,
      "Content-Type": "application/json",
      "Idempotency-Key": `crm:${target}:${opts.fresh ?? false}`,
    },
    body: JSON.stringify({
      target,
      platform: opts.platform ?? null,
      fresh: opts.fresh ?? false,
      include_posts: opts.includePosts ?? false,
    }),
  });
  if (!response.ok) throw new Error(`${response.status} ${await response.text()}`);
  return response.json();
}

const rows = ["https://tiktok.com/@homebarista", "https://linkedin.com/in/example"];
for (const target of rows) {
  const { data, usage } = await lookupProfile(target);
  console.log(target, "→", data?.followers ?? data?.follower_count ?? data?.subscribers, `$${usage.cost_usd}`);
}
```

## Cached or fresh?

| Situation | `fresh` | Why |
| --- | --- | --- |
| Backfilling 10,000 CRM rows | `false` | $100 vs $500, and last week's follower count is fine |
| A row a salesperson is about to open | `true` | $0.05 to not quote a stale number |
| Nightly refresh of your top 200 accounts | `true`, via a [durable job](05-monitor-a-creator-over-time.md) | $10/night, survives restarts |

## Add posts

```python
result = lookup("https://youtube.com/@buildwithalex", fresh=True, include_posts=True)
for video in (result["data"].get("posts") or [])[:5]:
    print(video.get("published_at"), video.get("views"), video.get("title"))
```

`include_posts` does not change the price of the call — you pay per profile, not per post. Post analysis lives in [recipe 04](04-competitor-content-analysis.md).

## Gotchas

- Response key is **`data`**. `payload["profile"]` will `KeyError`.
- A bare `@handle` with no `platform` returns `400 invalid_request`. Always pass `platform` when the target isn't a URL.
- Anonymous (no key) callers cannot use `/profile` at all — it requires an API key even for cached rows.
- `data` can be `null` (or falsy) when nothing matched. Check before you index.
- Contact fields are stripped here. For emails see [recipe 02](02-build-an-outreach-list-with-verified-emails.md).
- Reddit "profiles" are authors: `author`, `author_url`, `karma`, `account_created_at`. There is no follower concept.

## Next

→ [04 · Competitor content analysis](04-competitor-content-analysis.md)
