# Cross-platform audience research (one query, six social networks)

**Networks:** `instagram` · `youtube` · `tiktok` · `x` · `linkedin` · `reddit`
**Endpoints:** `POST /api/v1/search` (six times, concurrently)
**Cost:** 10 results × 6 networks = **$0.60** cached · **$4.80** fresh
**Difficulty:** 🟡 Intermediate

---

## The problem

"Who talks about X, and where?" is a six-API question everywhere else. Here it's one function with a loop, because `platform` is just a parameter and the response envelope is identical.

## The fan-out

```python
import asyncio
import os
from collections import defaultdict

import requests

API = "https://stormy.ai/api/v1"
HEADERS = {"Authorization": f"Bearer {os.environ['STORMY_API_KEY']}"}
PLATFORMS = ("instagram", "youtube", "tiktok", "x", "linkedin", "reddit")

# One topic, phrased for each network's idiom. Same topic, different vernacular.
QUERIES = {
    "instagram": "home espresso and specialty coffee accounts",
    "youtube": "espresso machine review and coffee gear channels",
    "tiktok": "home espresso creators and coffee gear reviews",
    "x": "people posting about espresso machines and coffee gear",
    "linkedin": "specialty coffee roasters and equipment distributors",
    "reddit": "home espresso setup advice and machine recommendations",
}


def search(platform: str, query: str, limit: int = 10, fresh: bool = False) -> dict:
    response = requests.post(
        f"{API}/search",
        headers={**HEADERS, "Idempotency-Key": f"xplat:espresso:{platform}:{limit}:{fresh}"},
        json={"platform": platform, "query": query, "limit": limit, "fresh": fresh},
        timeout=120,
    )
    response.raise_for_status()
    return response.json()


async def fan_out(limit: int = 10, fresh: bool = False) -> dict[str, dict]:
    """Six independent calls — run them concurrently, not in a for-loop."""
    loop = asyncio.get_running_loop()
    tasks = {
        platform: loop.run_in_executor(None, search, platform, QUERIES[platform], limit, fresh)
        for platform in PLATFORMS
    }
    out = {}
    for platform, task in tasks.items():
        try:
            out[platform] = await task
        except Exception as exc:      # one network failing must not kill the report
            print(f"{platform}: {type(exc).__name__} {exc}")
    return out


responses = asyncio.run(fan_out(limit=10, fresh=False))
```

## Normalise six vocabularies into one row shape

```python
AUDIENCE_KEYS = ("follower_count", "followers", "subscribers", "karma", "score")
NAME_KEYS = ("nickname", "full_name", "name", "title", "author")
HANDLE_KEYS = ("handle", "username", "author", "channel_id", "linkedin_url", "id")
LINK_KEYS = ("url", "linkedin_url", "permalink", "post_url", "author_url")
TEXT_KEYS = ("signature", "biography", "description", "headline", "text", "ai_summary")


def first(row: dict, keys: tuple[str, ...]):
    for key in keys:
        value = row.get(key)
        if value not in (None, "", []):
            return value
    return None


def normalise(platform: str, row: dict) -> dict:
    return {
        "platform": platform,
        "handle": first(row, HANDLE_KEYS),
        "name": first(row, NAME_KEYS),
        "url": first(row, LINK_KEYS),
        "audience": first(row, AUDIENCE_KEYS),
        "blurb": (str(first(row, TEXT_KEYS) or ""))[:120],
        "subreddit": row.get("subreddit"),
    }


rows, spend = [], 0.0
for platform, payload in responses.items():
    spend += float(payload["usage"]["cost_usd"])
    rows.extend(normalise(platform, row) for row in payload["results"])

print(f"{len(rows)} rows across {len(responses)} networks · ${spend:.2f}")
```

```
58 rows across 6 networks · $0.58
```

## Where is the conversation actually happening?

```python
from collections import defaultdict

by_platform = defaultdict(list)
for row in rows:
    by_platform[row["platform"]].append(row)

print(f"{'network':<12}{'results':>9}{'with audience':>15}{'median audience':>18}")
for platform in PLATFORMS:
    bucket = by_platform.get(platform, [])
    sized = sorted(r["audience"] for r in bucket if isinstance(r["audience"], int))
    median = sized[len(sized) // 2] if sized else 0
    print(f"{platform:<12}{len(bucket):>9}{len(sized):>15}{median:>18,}")
```

```
network       results  with audience   median audience
instagram          10             10            34,200
youtube            10             10           128,000
tiktok             10             10            96,400
x                  10             10            18,700
linkedin            8              8             4,910
reddit             10              0                 0
```

Read it as a routing decision: YouTube and TikTok carry the reach, LinkedIn carries the B2B buyers, Reddit carries the intent (and has no follower concept at all — see [recipe 07](07-reddit-topic-listening.md)).

## Find the same person on more than one network

Handles rarely match exactly across networks, but bio links do. Instagram exposes `biolinks`, YouTube exposes `links`, X and LinkedIn expose `website`.

```python
import re
from urllib.parse import urlparse

HANDLE_RE = re.compile(r"(?:instagram|tiktok|youtube|twitter|x|linkedin)\.com/@?([A-Za-z0-9._-]+)")


def cross_links(row: dict) -> set[str]:
    """Other-network handles a profile advertises about itself."""
    blob = " ".join(
        str(value)
        for key in ("biolinks", "links", "website", "biography", "description", "signature")
        for value in (row.get(key) if isinstance(row.get(key), list) else [row.get(key)])
        if value
    )
    return {match.group(1).lower() for match in HANDLE_RE.finditer(blob)}


identity: dict[str, set[str]] = {}
for platform, payload in responses.items():
    for row in payload["results"]:
        handle = str(first(row, HANDLE_KEYS) or "").lstrip("@").lower()
        if not handle:
            continue
        identity.setdefault(handle, set()).add(platform)
        for other in cross_links(row):
            identity.setdefault(other, set()).add(platform)

multi = {h: p for h, p in identity.items() if len(p) > 1}
for handle, platforms in sorted(multi.items(), key=lambda kv: -len(kv[1]))[:10]:
    print(f"{handle:<24} {', '.join(sorted(platforms))}")
```

Then confirm each candidate with a cheap `POST /profile` (`$0.01` cached) before you treat it as the same person.

## TypeScript, with `Promise.allSettled`

```ts
const API = "https://stormy.ai/api/v1";
const PLATFORMS = ["instagram", "youtube", "tiktok", "x", "linkedin", "reddit"] as const;

const QUERIES: Record<(typeof PLATFORMS)[number], string> = {
  instagram: "home espresso and specialty coffee accounts",
  youtube: "espresso machine review and coffee gear channels",
  tiktok: "home espresso creators and coffee gear reviews",
  x: "people posting about espresso machines and coffee gear",
  linkedin: "specialty coffee roasters and equipment distributors",
  reddit: "home espresso setup advice and machine recommendations",
};

async function search(platform: string, query: string, limit = 10, fresh = false) {
  const response = await fetch(`${API}/search`, {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.STORMY_API_KEY}`,
      "Content-Type": "application/json",
      "Idempotency-Key": `xplat:espresso:${platform}:${limit}:${fresh}`,
    },
    body: JSON.stringify({ platform, query, limit, fresh }),
  });
  if (!response.ok) throw new Error(`${platform} ${response.status}: ${await response.text()}`);
  return response.json();
}

const settled = await Promise.allSettled(
  PLATFORMS.map((p) => search(p, QUERIES[p])),
);

let spend = 0;
settled.forEach((outcome, i) => {
  if (outcome.status === "rejected") {
    console.warn(PLATFORMS[i], "failed:", outcome.reason);
    return;
  }
  spend += Number(outcome.value.usage.cost_usd);
  console.log(PLATFORMS[i], outcome.value.results.length, "results");
});
console.log(`$${spend.toFixed(2)}`);
```

`allSettled`, not `all` — one network being unavailable should degrade the report, not delete it.

## Budget shape

| Depth | Cached | Fresh |
| --- | --- | --- |
| 10 per network × 6 | $0.60 | $4.80 |
| 25 per network × 6 | $1.50 | $12.00 |
| 100 per network × 6 | $6.00 | $48.00 |

The sane pattern: **explore cached, confirm fresh.** Fan out at `fresh=false`, pick the 20 names that matter, then re-resolve those with `POST /profile` `fresh=true` for `$1.00`.

## Gotchas

- Don't send the same literal string to all six networks. LinkedIn wants job-title language, Reddit wants question language, TikTok wants topic language. The dictionary above is the whole trick.
- Each network is billed separately. Six calls at `limit=100` fresh is `$48`, not `$8`.
- Reddit results are threads. `audience` will be empty; use `score` and `comments_count`.
- LinkedIn often returns fewer rows than `limit`. You are billed for what came back (`usage.billed_results`), not what you asked for.
- Run the calls concurrently but keep the fan-out modest — a burst of large fresh searches can hit `429` and a shared provider cooldown. See [recipe 10](10-errors-rate-limits-and-billing.md).

## Next

→ [07 · Reddit topic listening](07-reddit-topic-listening.md)
