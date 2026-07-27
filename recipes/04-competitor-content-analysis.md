# Competitor content analysis (TikTok, YouTube and Instagram post data)

**Networks:** `tiktok` · `youtube` · `instagram` (also `x`, `linkedin`, `reddit`)
**Endpoints:** `POST /api/v1/profile` with `include_posts: true`
**Cost:** **$0.05** per competitor (fresh) — posts are included, not billed separately
**Difficulty:** 🟡 Intermediate

---

## The problem

You want to know which of a competitor's posts actually worked, what they have in common, and how their engagement compares to their follower base — before you plan a quarter of content.

## The shape of the call

```bash
curl -X POST 'https://stormy.ai/api/v1/profile' \
  -H "Authorization: Bearer $STORMY_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{
    "target": "https://tiktok.com/@homebarista",
    "fresh": true,
    "include_posts": true
  }'
```

`include_posts` is free. You pay $0.05 for the fresh profile and the posts ride along.

## What "a post" looks like on each network

| Network | Engagement fields you get |
| --- | --- |
| TikTok | `views` `likes` `comments` `shares` `saves` `duration` `music` `hashtags` `is_pinned` |
| YouTube | `views` `likes` `comments` `duration` `published_at` `transcript` `caption_url` |
| Instagram | `like_count` `comment_count` `caption` `taken_at` `location` `comments` |
| X | `likes` `replies` `reposts` `quotes` `views` `bookmarks` `conversation_id` |
| LinkedIn | `total_interactions` `num_likes` `num_comments` `num_reposts` `num_reactions_breakdown` |
| Reddit | `score` `upvote_ratio` `comments_count` `subreddit` |

## Python: rank a competitor's posts by engagement rate

```python
import os
import statistics

import requests

API = "https://stormy.ai/api/v1"
HEADERS = {"Authorization": f"Bearer {os.environ['STORMY_API_KEY']}"}

# Per-network accessors, because "engagement" is spelled differently everywhere.
ENGAGEMENT = {
    "tiktok": lambda p: sum(p.get(k) or 0 for k in ("likes", "comments", "shares", "saves")),
    "youtube": lambda p: sum(p.get(k) or 0 for k in ("likes", "comments")),
    "instagram": lambda p: sum(p.get(k) or 0 for k in ("like_count", "comment_count")),
    "x": lambda p: sum(p.get(k) or 0 for k in ("likes", "replies", "reposts", "quotes")),
    "linkedin": lambda p: p.get("total_interactions") or 0,
    "reddit": lambda p: (p.get("score") or 0) + (p.get("comments_count") or 0),
}
TITLE = {
    "tiktok": lambda p: p.get("description"),
    "youtube": lambda p: p.get("title"),
    "instagram": lambda p: p.get("caption"),
    "x": lambda p: p.get("text"),
    "linkedin": lambda p: p.get("text"),
    "reddit": lambda p: p.get("title"),
}
AUDIENCE = ("follower_count", "followers", "subscribers")


def profile_with_posts(target: str, platform: str | None = None) -> dict:
    response = requests.post(
        f"{API}/profile",
        headers={**HEADERS, "Idempotency-Key": f"competitor:{target}"},
        json={"target": target, "platform": platform, "fresh": True, "include_posts": True},
        timeout=120,
    )
    response.raise_for_status()
    return response.json()


def analyse(target: str, platform: str) -> None:
    payload = profile_with_posts(target, platform)
    data = payload.get("data") or {}
    posts = data.get("posts") or []

    audience = next((data[k] for k in AUDIENCE if isinstance(data.get(k), int)), 0)
    if not posts:
        print(f"{target}: no public posts returned")
        return

    scored = []
    for post in posts:
        engagement = ENGAGEMENT[platform](post)
        scored.append(
            {
                "text": (TITLE[platform](post) or "")[:70],
                "url": post.get("url") or post.get("post_url") or post.get("permalink"),
                "engagement": engagement,
                "rate": engagement / audience if audience else 0.0,
                "views": post.get("views"),
                "hashtags": post.get("hashtags"),
            }
        )

    scored.sort(key=lambda p: p["engagement"], reverse=True)
    median = statistics.median(p["engagement"] for p in scored)

    print(f"\n{target}  ·  {audience:,} audience  ·  {len(scored)} posts  ·  median {median:,.0f} engagements")
    print(f"cost ${payload['usage']['cost_usd']}\n")

    for post in scored[:5]:
        multiple = post["engagement"] / median if median else 0
        print(f"  {post['engagement']:>8,}  {multiple:>4.1f}x median  {post['rate']:.2%}  {post['text']}")

    # What do the winners have in common?
    winners = [p for p in scored if median and p["engagement"] > median * 2]
    tags: dict[str, int] = {}
    for post in winners:
        for tag in post.get("hashtags") or []:
            key = tag if isinstance(tag, str) else str(tag.get("name", tag))
            tags[key] = tags.get(key, 0) + 1
    if tags:
        top = sorted(tags.items(), key=lambda kv: kv[1], reverse=True)[:8]
        print("\n  hashtags in >2x-median posts:", ", ".join(f"{t} ({n})" for t, n in top))


for target in ["https://tiktok.com/@homebarista", "https://tiktok.com/@dialitin"]:
    analyse(target, "tiktok")
```

```
https://tiktok.com/@homebarista  ·  184,000 audience  ·  30 posts  ·  median 4,120 engagements
cost $0.05

    61,400   14.9x median  33.37%  I bought the cheapest espresso machine on Amazon
    22,850    5.5x median  12.42%  Why your shots taste sour (it is not the beans)
    11,300    2.7x median   6.14%  $200 vs $2000 grinder blind test
     8,940    2.2x median   4.86%  Reading a portafilter like a barista
     6,110    1.5x median   3.32%  Three things I stopped doing

  hashtags in >2x-median posts: #espresso (4), #coffeetok (4), #barista (3), #cheapcoffee (2)
```

## Compare several competitors side by side

```python
import csv

COMPETITORS = [
    ("tiktok", "https://tiktok.com/@homebarista"),
    ("tiktok", "https://tiktok.com/@dialitin"),
    ("youtube", "https://youtube.com/@buildwithalex"),
    ("instagram", "https://instagram.com/nasa"),
]

rows, spend = [], 0.0
for platform, target in COMPETITORS:
    payload = profile_with_posts(target, platform)
    spend += float(payload["usage"]["cost_usd"])
    data = payload.get("data") or {}
    posts = data.get("posts") or []
    audience = next((data[k] for k in AUDIENCE if isinstance(data.get(k), int)), 0)
    engagements = [ENGAGEMENT[platform](p) for p in posts]

    rows.append(
        {
            "platform": platform,
            "target": target,
            "audience": audience,
            "posts_sampled": len(posts),
            "median_engagement": statistics.median(engagements) if engagements else 0,
            "best_engagement": max(engagements, default=0),
            "median_rate": (statistics.median(engagements) / audience) if engagements and audience else 0,
        }
    )

rows.sort(key=lambda r: r["median_rate"], reverse=True)
print(f"${spend:.2f} for {len(rows)} competitors")

with open("competitors.csv", "w", newline="") as handle:
    writer = csv.DictWriter(handle, fieldnames=list(rows[0]))
    writer.writeheader()
    writer.writerows(rows)
```

Four competitors, full post history sampled, **$0.20**.

## YouTube: read the transcript, not just the metrics

YouTube posts can carry `transcript` and `caption_url` when the channel published captions. That is the cheapest content-strategy signal there is:

```python
payload = profile_with_posts("https://youtube.com/@buildwithalex", "youtube")
videos = sorted(
    (payload["data"].get("posts") or []),
    key=lambda v: v.get("views") or 0,
    reverse=True,
)

for video in videos[:3]:
    transcript = video.get("transcript")
    print("—", video.get("title"), f"({video.get('views'):,} views)")
    if transcript:
        print("   hook:", str(transcript)[:220].replace("\n", " "), "…")
```

Feed those hooks to an LLM and ask what the top performers share. That is a $0.05 content audit.

## TypeScript

```ts
const API = "https://stormy.ai/api/v1";

type Post = Record<string, unknown>;

const engagement: Record<string, (p: Post) => number> = {
  tiktok: (p) => ["likes", "comments", "shares", "saves"].reduce((s, k) => s + (Number(p[k]) || 0), 0),
  youtube: (p) => ["likes", "comments"].reduce((s, k) => s + (Number(p[k]) || 0), 0),
  instagram: (p) => ["like_count", "comment_count"].reduce((s, k) => s + (Number(p[k]) || 0), 0),
  x: (p) => ["likes", "replies", "reposts", "quotes"].reduce((s, k) => s + (Number(p[k]) || 0), 0),
  linkedin: (p) => Number(p.total_interactions) || 0,
  reddit: (p) => (Number(p.score) || 0) + (Number(p.comments_count) || 0),
};

async function analyse(target: string, platform: keyof typeof engagement) {
  const response = await fetch(`${API}/profile`, {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.STORMY_API_KEY}`,
      "Content-Type": "application/json",
      "Idempotency-Key": `competitor:${target}`,
    },
    body: JSON.stringify({ target, platform, fresh: true, include_posts: true }),
  });
  if (!response.ok) throw new Error(`${response.status} ${await response.text()}`);

  const { data, usage } = await response.json();
  const posts: Post[] = (data?.posts as Post[]) ?? [];
  const ranked = posts
    .map((p) => ({ post: p, score: engagement[platform](p) }))
    .sort((a, b) => b.score - a.score);

  console.log(target, `$${usage.cost_usd}`, ranked.slice(0, 5).map((r) => r.score));
  return ranked;
}
```

## Gotchas

- `posts` is **nullable and variable in length**. How many posts a source returns is not something you control — there is no `posts_limit` parameter.
- `include_posts` is honoured "when supported". Some sources return a profile with no posts. Handle the empty case.
- Engagement rate against follower count is a heuristic, not truth. View-based platforms (TikTok, YouTube, X) can show rates above 100% because reach isn't capped by followers.
- `hashtags` may be a list of strings or a list of objects depending on source — the code above handles both.
- Don't loop this over 200 competitors synchronously. Use [durable jobs](08-durable-jobs-for-large-collections.md).

## Next

→ [05 · Monitor a creator over time](05-monitor-a-creator-over-time.md)
