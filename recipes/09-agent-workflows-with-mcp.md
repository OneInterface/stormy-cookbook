# Use Stormy from an MCP agent (Claude Code, Cursor, Codex, ChatGPT)

**Networks:** all six
**Surface:** the Stormy MCP server at `https://stormy.ai/mcp` (Streamable HTTP)
**Cost:** wiring it up is free. Tool calls bill at the normal rate card.
**Difficulty:** 🟢 Beginner

---

## The problem

You want an agent that can answer "find me 30 TikTok creators in this niche and get their emails" without you writing the HTTP layer, the pagination, the retry logic or the cost accounting.

## Install

```bash
export STORMY_API_KEY="stm_live_..."     # from https://stormy.ai/account
```

### Claude Code

```bash
claude mcp add --transport http stormy https://stormy.ai/mcp \
  --header "Authorization: Bearer $STORMY_API_KEY"
```

### Codex CLI — `~/.codex/config.toml`

```toml
[mcp_servers.stormy]
url = "https://stormy.ai/mcp"
bearer_token_env_var = "STORMY_API_KEY"
```

### Cursor / Windsurf / any `mcp.json`

```json
{
  "mcpServers": {
    "stormy": {
      "url": "https://stormy.ai/mcp",
      "headers": {
        "Authorization": "Bearer ${STORMY_API_KEY}"
      }
    }
  }
}
```

### ChatGPT custom connector

```text
Name: Stormy Social Data
MCP URL: https://stormy.ai/mcp
Authentication: OAuth
```

The key is an **HTTP bearer token**. Never pass it as a tool argument, and never paste it into a prompt.

## The ten tools

| Tool | Signature | Bills |
| --- | --- | --- |
| `search_people` | `(platform, query, limit=10, fresh=false)` | $0.01 cached / $0.08 fresh per result |
| `lookup_profile` | `(target, platform=null, fresh=false, include_posts=false)` | $0.01 cached / $0.05 fresh |
| `find_emails` | `(platform, targets)` | $0.15 per email **found** |
| `estimate_price` | `(quantity=100, include_email=false)` | free |
| `account_status` | `()` | free |
| `describe_social_data` | `()` | free |
| `start_social_job` | `(operation, arguments, idempotency_key=null, delay_seconds=0, priority=0, max_attempts=5)` | at completion |
| `get_social_job` | `(job_id)` | free |
| `list_social_jobs` | `(status=null, limit=20)` | free |
| `cancel_social_job` | `(job_id)` | free |

Every tool is annotated `readOnlyHint: true` except `cancel_social_job`, which is `destructiveHint: true` — so a well-behaved client will ask before cancelling.

## The operating policy the server ships with

The MCP server sends this contract in its `instructions`. Your agent already has it; understanding it makes your prompts land better.

1. **Cache first.** Use a direct cached search or profile lookup for a small ordinary request. Set `fresh=true` only when the user needs current data.
2. **Jobs for fresh, bulk or email work.** Estimate first when the user asks about cost or requests 25+ paid results.
3. **Stable idempotency keys** derived from the user's intent. Reuse on retry. Never start a replacement for a non-terminal job.
4. **Poll only after `poll_after_seconds`.** `queued`, `scheduled`, `running`, `throttled`, `retrying` are non-terminal. Stop only when `terminal=true`.
5. **Emails are explicit and opt-in.** Search and profile tools never return contact data. Max 25 targets per call or job; split larger lists into separately keyed batches.
6. **Six platforms only.** For anything else, return the supported list and ask the user to choose — don't improvise.
7. **Never put keys in tool arguments.** On `upgrade_required` / `insufficient_balance`, return the supplied `upgrade_url`. On `rate_limit`, wait `retry_after_seconds`.
8. **Return source URLs and the usage receipt.** Treat unavailable fields as `null`, not as facts to infer.

## Prompts that work

### Discovery

> Use Stormy. Find 25 TikTok creators posting about home espresso, with between 10k and 500k followers. Show handle, follower count and URL, sorted by followers. Use cached results and tell me exactly what it cost.

### Discovery → contact, with a cost gate

> Use Stormy. First call `estimate_price` for 50 results with emails and show me the number. If it is under $15, run a fresh YouTube search for roofing channels in Ohio, then find verified emails for the ones over 20k subscribers — in batches of 25, as durable jobs. Report the per-batch hit rate and total spend.

### Competitive research

> Use Stormy. Pull `@homebarista` and `@dialitin` on TikTok with `include_posts`, rank each account's posts by likes + comments + shares + saves, and tell me what the top three of each have in common. Do not spend more than $0.50.

### Cross-platform

> Use Stormy. Search for "home espresso" on all six networks, 10 results each, cached. Give me one table: network, result count, median audience size. Then say where you'd spend a $5,000 sponsorship budget and why.

### Recovery

> Use Stormy. Call `list_social_jobs` with no status filter. For anything non-terminal, tell me the id, status and `poll_after_seconds`. Don't start anything new.

## Wire it into your own agent (Python)

If you're building rather than chatting, point any MCP client at the same endpoint:

```python
import os

from mcp import ClientSession
from mcp.client.streamable_http import streamablehttp_client


async def main() -> None:
    headers = {"Authorization": f"Bearer {os.environ['STORMY_API_KEY']}"}

    async with streamablehttp_client("https://stormy.ai/mcp", headers=headers) as (read, write, _):
        async with ClientSession(read, write) as session:
            await session.initialize()

            tools = await session.list_tools()
            print([tool.name for tool in tools.tools])

            # Free: what can this thing do?
            contract = await session.call_tool("describe_social_data", {})
            print(contract.structuredContent["platforms"])

            # Free: what will it cost?
            estimate = await session.call_tool("estimate_price", {"quantity": 25, "include_email": True})
            print(estimate.structuredContent["estimate"]["total_usd"])

            # Paid: the actual work.
            found = await session.call_tool(
                "search_people",
                {"platform": "tiktok", "query": "home espresso creators", "limit": 25, "fresh": False},
            )
            payload = found.structuredContent
            for row in payload["results"]:
                print(row.get("handle"), row.get("follower_count"))
            print("cost", payload["usage"]["cost_usd"])
```

```bash
pip install mcp
```

## Errors arrive as structured tool results, not exceptions

MCP tools return the error payload as data so the model can act on it:

```json
{
  "ok": false,
  "error": {
    "code": "insufficient_balance",
    "message": "Available usage is below the maximum cost of this request.",
    "retry_after_seconds": null,
    "recommended_topup_usd": 12.5
  },
  "upgrade_url": "https://stormy.ai/account",
  "topup_endpoint": "POST /api/v1/account/top-up"
}
```

Always branch on `ok`. A well-behaved agent turns `insufficient_balance` into a checkout link rather than a stack trace — see [recipe 10](10-errors-rate-limits-and-billing.md) for the fully headless top-up loop.

## Discover the contract at runtime

Instead of hard-coding what Stormy can do, ask it:

```python
contract = (await session.call_tool("describe_social_data", {})).structuredContent

print(contract["platforms"])                      # the six networks
print(contract["endpoints"].keys())               # search, profile, emails, start_job, ...
print(contract["fields_by_platform"]["tiktok"])   # exact field names, profile and post
print(contract["job_statuses"])                   # the eight statuses
print(contract["agent_workflow"])                 # the decision policy, in prose
print(contract["pricing"]["rates"])               # the authoritative rate card
```

The same document is at <https://stormy.ai/api/v1/capabilities>, and a prose version at <https://stormy.ai/llms.txt>.

## Gotchas

- **Never** let the model put the API key in a tool argument. It belongs in the transport header, which the client owns.
- MCP and REST share one service, one entitlement set, one rate card and one balance. A job started in either is visible in both.
- `find_emails` on MCP is `platform` + `targets` — the same 25-target cap, the same "only when explicitly asked" rule.
- Free tools (`estimate_price`, `account_status`, `describe_social_data`, `get_social_job`, `list_social_jobs`) cost nothing. Encourage the agent to use them liberally before spending.
- If a model invents a platform (`facebook`, `pinterest`, `threads`), the policy tells it to return the supported six and ask. Don't paper over that in your prompt.

## Next

→ [10 · Handle errors, rate limits and billing](10-errors-rate-limits-and-billing.md)
