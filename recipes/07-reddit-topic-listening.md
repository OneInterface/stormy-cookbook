# Reddit topic listening (Reddit API for social listening, plus X)

**Networks:** `reddit` · `x`
**Endpoints:** `POST /api/v1/search`
**Cost:** 50 cached threads = **$0.50** · 50 fresh = **$4.00**
**Difficulty:** 🟢 Beginner

---

## The problem

You want to know what people are actually saying about a product category — complaints, comparisons, "what should I buy" threads — and Reddit is where they say it plainly.

## Reddit is different: results are threads, not people

Every other network returns creators. Reddit returns **posts**, and the author fields are thin by design.

| Reddit post fields | Reddit author fields |
| --- | --- |
| `id` `url` `permalink` `subreddit` `author` `title` `text` `created_at` `score` `upvote_ratio` `comments_count` `is_self` `over_18` | `author` `author_url` `karma` `account_created_at` |

There is no follower count, and **no `/emails` support**. Plan your pipeline accordingly.

## The call

```bash
curl -X POST 'https://stormy.ai/api/v1/search' \
  -H "Authorization: Bearer $STORMY_API_KEY" \
  -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: reddit-espresso-2026-07' \
  -d '{
    "platform": "reddit",
    "query": "which home espresso machine should I buy under $1000",
    "limit": 50,
    "fresh": false
  }'
```

Write the query the way a person would *ask* it. Reddit content is questions and answers; matching that register gets better threads than keyword soup.

## Python: rank threads by what actually signals demand

```python
import os
from collections import Counter
from datetime import datetime, timezone

import requests

API = "https://stormy.ai/api/v1"
HEADERS = {"Authorization": f"Bearer {os.environ['STORMY_API_KEY']}"}


def search_reddit(query: str, limit: int = 50, fresh: bool = False) -> dict:
    response = requests.post(
        f"{API}/search",
        headers={**HEADERS, "Idempotency-Key": f"reddit:{query}:{limit}:{fresh}"},
        json={"platform": "reddit", "query": query, "limit": limit, "fresh": fresh},
        timeout=120,
    )
    response.raise_for_status()
    return response.json()


def age_days(post: dict) -> float | None:
    stamp = post.get("created_at")
    if not stamp:
        return None
    try:
        created = datetime.fromisoformat(str(stamp).replace("Z", "+00:00"))
    except ValueError:
        return None
    return (datetime.now(timezone.utc) - created).total_seconds() / 86_400


def heat(post: dict) -> float:
    """Comments matter more than upvotes for listening — a comment is a person typing."""
    score = post.get("score") or 0
    comments = post.get("comments_count") or 0
    ratio = post.get("upvote_ratio") or 0.5
    days = age_days(post) or 30
    return ((comments * 3) + score) * ratio / max(days, 1) ** 0.4


payload = search_reddit("which home espresso machine should I buy under $1000", limit=50)
threads = sorted(payload["results"], key=heat, reverse=True)

print(f"{len(threads)} threads · ${payload['usage']['cost_usd']}\n")
for post in threads[:10]:
    print(
        f"  r/{str(post.get('subreddit') or '?'):<22}"
        f"{post.get('score') or 0:>6}↑ "
        f"{post.get('comments_count') or 0:>4}💬 "
        f"{(post.get('upvote_ratio') or 0):.0%}  "
        f"{(post.get('title') or '')[:64]}"
    )
    print(f"    {post.get('permalink') or post.get('url')}")
```

```
50 threads · $0.50

  r/espresso                 412↑  188💬  94%  Gaggia Classic Pro vs Breville Bambino Plus — help me decide
    https://reddit.com/r/espresso/comments/…
  r/Coffee                   287↑  143💬  91%  Is a $1000 machine actually better than a $400 one?
    https://reddit.com/r/espresso/comments/…
```

## Which subreddits own the topic?

```python
subreddits = Counter(post.get("subreddit") for post in threads if post.get("subreddit"))
attention = {}
for post in threads:
    sub = post.get("subreddit")
    if sub:
        attention[sub] = attention.get(sub, 0) + (post.get("comments_count") or 0)

print(f"\n{'subreddit':<26}{'threads':>9}{'comments':>10}")
for sub, count in subreddits.most_common(10):
    print(f"r/{sub:<24}{count:>9}{attention.get(sub, 0):>10}")
```

That table is your monitoring list. Re-run it weekly against the same subreddits and you have a trend line for free.

## Mine the language people actually use

```python
import re

STOP = {
    "the", "and", "for", "with", "that", "this", "you", "your", "have", "has", "are", "was",
    "but", "not", "can", "get", "got", "just", "any", "all", "one", "would", "should", "about",
    "from", "what", "when", "how", "why", "its", "it's", "than", "then", "them", "they", "there",
}

corpus = " ".join(f"{p.get('title') or ''} {p.get('text') or ''}" for p in threads).lower()
words = [w for w in re.findall(r"[a-z][a-z'-]{2,}", corpus) if w not in STOP]

bigrams = Counter(zip(words, words[1:]))
print("\nphrases people use:")
for (a, b), count in bigrams.most_common(15):
    print(f"  {count:>3}  {a} {b}")
```

Feed the top phrases straight back into your ad copy, landing page and — usefully — into the next `/search` query on TikTok and YouTube.

## Cross-check against X

Reddit tells you what people deliberate. X tells you what they react to. Same envelope, different platform value:

```python
def search_x(query: str, limit: int = 50, fresh: bool = False) -> dict:
    response = requests.post(
        f"{API}/search",
        headers={**HEADERS, "Idempotency-Key": f"x:{query}:{limit}:{fresh}"},
        json={"platform": "x", "query": query, "limit": limit, "fresh": fresh},
        timeout=120,
    )
    response.raise_for_status()
    return response.json()


x_payload = search_x("espresso machine recommendations and complaints", limit=50)
for post in sorted(x_payload["results"], key=lambda p: (p.get("views") or 0), reverse=True)[:10]:
    print(
        f"  {post.get('views') or 0:>9,} views  "
        f"{post.get('likes') or 0:>6}♥  "
        f"{post.get('replies') or 0:>4}↩  "
        f"{(post.get('text') or '')[:70]}"
    )
```

X posts carry `views`, `bookmarks` and `conversation_id`. `bookmarks` is the most underrated intent signal on the platform — people bookmark what they intend to act on.

## TypeScript

```ts
const API = "https://stormy.ai/api/v1";

type RedditPost = {
  subreddit?: string;
  title?: string;
  text?: string;
  score?: number;
  upvote_ratio?: number;
  comments_count?: number;
  permalink?: string;
  url?: string;
  created_at?: string;
};

async function listen(query: string, limit = 50, fresh = false) {
  const response = await fetch(`${API}/search`, {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.STORMY_API_KEY}`,
      "Content-Type": "application/json",
      "Idempotency-Key": `reddit:${query}:${limit}:${fresh}`,
    },
    body: JSON.stringify({ platform: "reddit", query, limit, fresh }),
  });
  if (!response.ok) throw new Error(`${response.status} ${await response.text()}`);

  const { results, usage } = (await response.json()) as { results: RedditPost[]; usage: { cost_usd: string } };

  const ageDays = (p: RedditPost) =>
    p.created_at ? (Date.now() - Date.parse(p.created_at)) / 86_400_000 : 30;
  const heat = (p: RedditPost) =>
    (((p.comments_count ?? 0) * 3 + (p.score ?? 0)) * (p.upvote_ratio ?? 0.5)) /
    Math.max(ageDays(p), 1) ** 0.4;

  console.log(`${results.length} threads · $${usage.cost_usd}`);
  return results.sort((a, b) => heat(b) - heat(a));
}

for (const post of (await listen("which home espresso machine should I buy under $1000")).slice(0, 10)) {
  console.log(`r/${post.subreddit}`, post.score, post.comments_count, post.title);
}
```

## Run it on a schedule

Weekly listening is a durable job with a date-stamped idempotency key:

```bash
curl -X POST 'https://stormy.ai/api/v1/jobs' \
  -H "Authorization: Bearer $STORMY_API_KEY" \
  -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: listening:espresso:2026-W30' \
  -d '{
    "operation": "search_people",
    "arguments": {
      "platform": "reddit",
      "query": "which home espresso machine should I buy under $1000",
      "limit": 100,
      "fresh": true
    },
    "priority": -3,
    "max_attempts": 5
  }'
```

Polling loop: [recipe 08](08-durable-jobs-for-large-collections.md).

## Gotchas

- Reddit has **no `/emails`**. `{"platform": "reddit"}` on `/emails` returns `400 invalid_request`.
- `over_18` is present — filter it before anything reaches a report a client will read.
- `upvote_ratio` is a float 0–1, not a percentage. `0.94`, not `94`.
- `is_self` distinguishes text posts from link posts. Link posts have thin `text`.
- `permalink` is the canonical thread link; `url` may point at an external article for link posts.
- Query in the register of the platform. "espresso machine" returns noise; "which espresso machine should I buy under $1000" returns buyers.

## Next

→ [08 · Durable jobs for large collections](08-durable-jobs-for-large-collections.md)
