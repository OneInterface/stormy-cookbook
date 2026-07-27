# Contributing to the Stormy Cookbook

Thanks for helping. This repo exists so that nobody has to guess how the Stormy Social Data API behaves. That means **accuracy beats volume** — a recipe that is wrong is worse than a recipe that is missing.

## The three hard rules

1. **Never commit a key.** Use `STORMY_API_KEY` from the environment, and `stm_live_...` / `YOUR_STORMY_API_KEY` as placeholders. A PR containing anything key-shaped is closed, not fixed.
2. **Never invent an endpoint, parameter or field.** Everything must exist in <https://stormy.ai/api/v1/capabilities> or <https://stormy.ai/openapi.json>. If you want something that doesn't exist, open an issue instead.
3. **Every snippet must actually run.** Paste it into a fresh file, export a key, run it. If it needs a package, say which one.

## The API contract, in one block

Check your recipe against this before opening a PR.

```text
REST base       https://stormy.ai/api/v1     (also https://api.stormy.ai/api/v1)
MCP endpoint    https://stormy.ai/mcp        (Streamable HTTP)
Auth            Authorization: Bearer <key>   or   X-API-Key: <key>
Platforms       instagram youtube tiktok x linkedin reddit
Email platforms instagram tiktok youtube   (1-25 targets per call)

POST /search    {platform, query, limit=10 (1-100), fresh=false}   → {ok, platform, query, fresh, results[], usage}
POST /profile   {target, platform?, fresh=false, include_posts=false} → {ok, data, usage}
POST /emails    {platform, targets[1..25]}                          → {ok, results[{platform,target,email,found}], usage, note}
POST /jobs      {operation, arguments, delay_seconds=0 (0-604800),
                 priority=0 (-10..10), max_attempts=5 (1-10)}       → 202 {ok, job}
GET  /jobs/{id} ?include_events=true                                → {ok, job}
GET  /jobs      ?status=&limit=20                                   → {ok, jobs[]}
DELETE /jobs/{id}                                                   → {ok, job}

GET  /pricing   ?quantity=100&include_email=true                    free
GET  /capabilities                                                  free
GET  /account                                                       free
POST /account/top-up {amount_usd, note?}                            free (mints a link only)

Job operations  search_people | lookup_profile | find_emails
Job statuses    queued scheduled running throttled retrying succeeded failed cancelled
Usage receipt   operation metered_results billed_results cost_usd credits plan remaining_usage_usd

Rates           cached_result $0.01 · fresh_profile $0.05 · fresh_discovery $0.08 · email_found $0.15
                Charged on success only. Free preview: 50 cached results / 30 days.
```

Common mistakes we reject:

- `payload["profile"]` — the profile response key is **`data`**.
- `limit` above 100, or more than 25 email targets.
- `/emails` on `x`, `linkedin` or `reddit`. Those three are search/profile only.
- Treating `throttled` or `retrying` as a job failure.
- A fixed `sleep()` in a polling loop instead of `poll_after_seconds`.
- Hard-coded prices instead of `GET /pricing`.
- Indexing a platform field directly. Every platform-specific field is **nullable** — use `.get()`.

## Adding a recipe

1. Create `recipes/NN-kebab-case-title.md` using the next free number.
2. Follow the house structure:

   ```markdown
   # Title (with the search terms a reader would actually type)

   **Networks:** ...
   **Endpoints:** ...
   **Cost:** ...
   **Difficulty:** 🟢 Beginner | 🟡 Intermediate | 🔴 Advanced

   ## The problem
   ## What you'll build
   ## The call            ← curl first, it's the least ambiguous
   ## Python
   ## TypeScript          ← where it adds something
   ## Variations
   ## Gotchas             ← the most valuable section. Be specific.
   ## Next
   ```

3. Show **real output** under the code, formatted as a fenced block. Realistic sample values are fine; invented field names are not.
4. State the cost in dollars, worked from the rate card, with the arithmetic visible.
5. Add a row to the table in `recipes/README.md` **and** the table in the root `README.md`.
6. Add an entry to `registry.yaml`.

## Style

- Prose in second person, present tense. Short sentences. No filler.
- Python: 3.11+, `requests`, imports at the top of the file, type hints where they earn their place.
- TypeScript: Node 18+ built-in `fetch`, no dependencies.
- curl: `-X POST`, one header per line, `\` continuations.
- Prefer `.get()` / `??` over direct indexing on API data.
- Comments explain **why**, not what. Delete anything that just restates the line below it.
- No emoji in code or headings (the difficulty markers in tables are the one exception).

## Assets

`assets/` holds hand-authored SVG. If you add one:

- Inline presentation attributes only — no `<style>` blocks, no external fonts, no scripts. GitHub sanitises those.
- Font stack: `ui-sans-serif, system-ui, -apple-system, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif`.
- Must be legible on both GitHub light and dark themes — the existing assets solve this with their own dark background.
- Include a real `role="img"` and `aria-label`.
- Check it renders: `rsvg-convert -w 1280 assets/your.svg -o /tmp/check.png`.

## Before you open a PR

```bash
# 1. Every link resolves
docker run --rm -v "$PWD:/input" lycheeverse/lychee --no-progress --offline /input --include-fragments

# 2. Nothing key-shaped got committed
git diff --cached | grep -nE 'stm_live_[A-Za-z0-9_-]{8,}' && echo "REMOVE THE KEY" && exit 1

# 3. Your snippets run
export STORMY_API_KEY=...
python your_snippet.py
```

CI runs the link check on every PR.

## Commits and PRs

Conventional commits:

```
feat(recipes): add cross-platform sentiment recipe
fix(02): correct the 25-target batch boundary
docs(readme): clarify free-plan TikTok limitation
chore(assets): tighten hero spacing
```

In the PR description, say which snippets you ran and roughly what they cost. That is the review signal we care about most.

## Reporting an inaccuracy

Open an issue with the request you sent, the response you got, and what the cookbook claimed instead. Accuracy issues jump the queue.

## Security

Never open a public issue for a suspected vulnerability or a leaked credential. Email **founders@stormy.ai**.

## License

Contributions are licensed under [MIT](LICENSE), same as the rest of the repo.
