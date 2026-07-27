# Stormy Cookbook — recipe index

Every recipe is self-contained: copy the file, export `STORMY_API_KEY`, run it.

Cost columns are worked from the [public rate card](https://stormy.ai/api/v1/pricing) — cached result `$0.01`, fresh profile `$0.05`, fresh discovery `$0.08`/result, verified email `$0.15` (charged only when found).

| # | Recipe | Networks | Endpoints used | Typical cost | Difficulty |
| --- | --- | --- | --- | --- | --- |
| 01 | [Find influencers by niche](01-find-influencers-by-niche.md) | TikTok · YouTube · Instagram | `POST /search` | $0.25 cached / $2.00 fresh for 25 | 🟢 Beginner |
| 02 | [Build an outreach list with verified emails](02-build-an-outreach-list-with-verified-emails.md) | TikTok · YouTube · Instagram | `POST /search`, `POST /emails` | $4.00 for 50 fresh + ~$4.50 for ~30 emails | 🟢 Beginner |
| 03 | [Enrich a CRM from handles](03-enrich-a-crm-from-handles.md) | All six | `POST /profile` | $0.01/row cached · $0.05/row fresh | 🟢 Beginner |
| 04 | [Competitor content analysis](04-competitor-content-analysis.md) | TikTok · YouTube · Instagram | `POST /profile` (`include_posts`) | $0.05 per competitor, fresh | 🟡 Intermediate |
| 05 | [Monitor a creator over time](05-monitor-a-creator-over-time.md) | Any | `POST /jobs` (`lookup_profile`), `GET /jobs/{id}` | $0.05 per snapshot | 🟡 Intermediate |
| 06 | [Cross-platform audience research](06-cross-platform-audience-research.md) | All six | `POST /search` × 6 | $0.60 cached / $4.80 fresh for 10 × 6 | 🟡 Intermediate |
| 07 | [Reddit topic listening](07-reddit-topic-listening.md) | Reddit · X | `POST /search` | $0.50 cached for 50 | 🟢 Beginner |
| 08 | [Durable jobs for large collections](08-durable-jobs-for-large-collections.md) | All six | `POST /jobs`, `GET /jobs`, `DELETE /jobs/{id}` | $8.00 per 100 fresh results | 🔴 Advanced |
| 09 | [Use Stormy from an MCP agent](09-agent-workflows-with-mcp.md) | All six | All MCP tools | Free to wire up | 🟢 Beginner |
| 10 | [Handle errors, rate limits and billing](10-errors-rate-limits-and-billing.md) | — | `GET /pricing`, `GET /account`, `POST /account/top-up` | Free | 🟡 Intermediate |

## Before you start

```bash
export STORMY_API_KEY="stm_live_..."      # from https://stormy.ai/account
```

Python recipes use `requests`; TypeScript recipes use built-in `fetch` (Node 18+).

```bash
pip install requests
```

## House rules used by every recipe

1. **Cache first.** `fresh=false` is the default and costs `$0.01` a result. Only set `fresh=true` when the user needs data as of *now*.
2. **Estimate before you spend.** `GET /pricing?quantity=N&include_email=true` is free and authoritative.
3. **Idempotency keys everywhere.** Derive one stable string from the user's intent and reuse it on retry.
4. **Jobs for anything big.** 25+ paid results, any email batch, or anything that may outlive an HTTP connection.
5. **Emails are opt-in.** Only call `/emails` when the user explicitly asked for contact data.
6. **Assume nullable.** Any platform-specific field can be absent. `row.get("followers")`, not `row["followers"]`.

## Contract cheat sheet

| | |
| --- | --- |
| REST base | `https://stormy.ai/api/v1` (also `https://api.stormy.ai/api/v1`) |
| MCP endpoint | `https://stormy.ai/mcp` (Streamable HTTP) |
| Auth | `Authorization: Bearer $STORMY_API_KEY` or `X-API-Key: $STORMY_API_KEY` |
| Platforms | `instagram` `youtube` `tiktok` `x` `linkedin` `reddit` |
| Email platforms | `instagram` `tiktok` `youtube` only |
| Job operations | `search_people` `lookup_profile` `find_emails` |
| Job statuses | `queued` `scheduled` `running` `throttled` `retrying` `succeeded` `failed` `cancelled` |
| Search response | `{ ok, platform, query, fresh, results[], usage }` |
| Profile response | `{ ok, data, usage }` ← **`data`**, not `profile` |
| Emails response | `{ ok, results[{platform, target, email, found}], usage, note }` |
| Usage receipt | `operation` `metered_results` `billed_results` `cost_usd` `credits` `plan` `remaining_usage_usd` |

## Contributing a recipe

See [../CONTRIBUTING.md](../CONTRIBUTING.md). New recipes should follow the same shape: **Problem → What you'll build → Cost → Code → Response → Variations → Gotchas.**
