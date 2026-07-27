# Handle errors, rate limits and billing

**Networks:** n/a
**Endpoints:** `GET /api/v1/pricing` · `GET /api/v1/account` · `POST /api/v1/account/top-up`
**Cost:** free — all three endpoints on this page cost nothing
**Difficulty:** 🟡 Intermediate

---

## The problem

Everything above works on the happy path. This is the file you actually need in production: the full error table, a retry policy that doesn't make things worse, and a headless way to recover from an empty balance without sending anyone to a dashboard.

## The complete error table

| HTTP | `error.code` | Meaning | Correct response |
| --- | --- | --- | --- |
| `400` | `invalid_request` | Malformed body, unsupported platform, empty query, `limit` outside 1–100, >25 email targets, unknown job `operation` | Fix the request. **Do not retry** |
| `401` | `invalid_token` | Key missing, expired, revoked or wrong | Re-auth. **Do not retry** |
| `402` | `upgrade_required` | Paid capability on a free plan (fresh data, emails, non-TikTok search) | Return `upgrade_url` to the user |
| `402` | `insufficient_balance` | Available usage below the **maximum** cost of the request | Top up (below), then retry |
| `403` | — | Entitlement denied for this key's scopes | Do not retry |
| `404` | `job_not_found` | Job missing, or owned by another account | Do not retry |
| `429` | `rate_limit` | Your account hit its request window | Sleep `Retry-After`, then retry |
| `429` | provider cooldown | The **shared upstream pool** is cooling down | Sleep `Retry-After`, or switch to a durable job |
| `503` | `provider_not_configured` | Our deployment problem, not your request | Retry with backoff, alert if it persists |

Errors are JSON, in `detail`:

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

A provider cooldown adds the pool it came from:

```json
{
  "ok": false,
  "error": {
    "code": "provider_cooldown",
    "message": "The shared upstream provider is cooling down. Retry later or use a durable job.",
    "provider_pool": "tiktok",
    "retry_after_seconds": 47
  }
}
```

## A retry policy that doesn't make it worse

The rule that matters: **retry only what is transient, and honour `Retry-After` exactly.**

```python
import os
import random
import time

import requests

API = "https://stormy.ai/api/v1"
HEADERS = {"Authorization": f"Bearer {os.environ['STORMY_API_KEY']}"}

RETRYABLE = {429, 500, 502, 503, 504}
FATAL = {400, 401, 403, 404}


class StormyError(Exception):
    def __init__(self, status: int, payload: dict):
        self.status = status
        self.payload = payload
        detail = payload.get("detail", payload)
        error = detail.get("error", {}) if isinstance(detail, dict) else {}
        self.code = error.get("code")
        self.recommended_topup_usd = error.get("recommended_topup_usd")
        super().__init__(f"{status} {self.code}: {error.get('message')}")


def call(method: str, path: str, *, body: dict | None = None, params: dict | None = None,
         idempotency_key: str | None = None, max_retries: int = 5, timeout: int = 120) -> dict:
    headers = dict(HEADERS)
    if idempotency_key:
        headers["Idempotency-Key"] = idempotency_key      # same key on every retry

    for attempt in range(max_retries + 1):
        response = requests.request(method, f"{API}{path}", headers=headers, json=body, params=params, timeout=timeout)

        if response.ok:
            return response.json()

        try:
            payload = response.json()
        except ValueError:
            payload = {"detail": {"error": {"message": response.text[:400]}}}

        if response.status_code in FATAL:
            raise StormyError(response.status_code, payload)

        if response.status_code == 402:
            raise StormyError(response.status_code, payload)   # money, not time — handled separately

        if response.status_code not in RETRYABLE or attempt == max_retries:
            raise StormyError(response.status_code, payload)

        # Server-supplied wait wins. Only invent a delay when it didn't give one.
        retry_after = response.headers.get("Retry-After")
        if retry_after:
            wait = float(retry_after)
        else:
            wait = min(60.0, (2 ** attempt) + random.uniform(0, 1))   # jitter avoids thundering herds

        print(f"  {response.status_code} → retry {attempt + 1}/{max_retries} in {wait:.1f}s")
        time.sleep(wait)

    raise RuntimeError("unreachable")
```

Because the idempotency key is identical across retries, a retry after a timeout **cannot** duplicate work or charges.

## Headless recovery from `insufficient_balance`

No dashboard, no human clicking around. Read the recommended amount, mint a Stripe link, hand it over, poll until the money lands, retry.

```python
def balance_usd() -> float:
    account = call("GET", "/account")
    return float((account.get("usage_balance") or {}).get("available_usd") or 0)


def mint_topup(amount_usd: float, note: str | None = None) -> str:
    result = call("POST", "/account/top-up", body={"amount_usd": round(amount_usd, 2), "note": note})
    return result["checkout_url"]


def call_with_topup(method: str, path: str, *, body: dict | None = None,
                    idempotency_key: str | None = None, wait_minutes: int = 15) -> dict:
    try:
        return call(method, path, body=body, idempotency_key=idempotency_key)
    except StormyError as exc:
        if exc.code != "insufficient_balance":
            raise

        amount = exc.recommended_topup_usd or 25.0
        url = mint_topup(amount, note="Top up to continue Stormy Social Data")

        print(f"\n  Balance too low. Add ${amount:.2f}:\n  {url}\n")

        deadline = time.monotonic() + wait_minutes * 60
        while time.monotonic() < deadline:
            time.sleep(10)
            if balance_usd() >= amount:
                print("  payment received, retrying")
                # Same idempotency key: this is a continuation, not a new request.
                return call(method, path, body=body, idempotency_key=idempotency_key)

        raise TimeoutError("top-up not completed in time")


payload = call_with_topup(
    "POST",
    "/search",
    body={"platform": "tiktok", "query": "home espresso creators", "limit": 100, "fresh": True},
    idempotency_key="espresso-fresh-2026-07",
)
```

`POST /account/top-up` only **mints a link**. It never charges anyone.

```json
{
  "ok": true,
  "checkout_url": "https://checkout.stripe.com/...",
  "amount_usd": 12.5,
  "currency": "usd",
  "kind": "topup",
  "verify": "Poll GET /api/v1/account; retry once usage_balance.available_usd covers the call."
}
```

## Know the cost before you spend it

`GET /pricing` is free and authoritative — never hard-code the rate card.

```python
estimate = call("GET", "/pricing", params={"quantity": 250, "include_email": True})

print(estimate["estimate"]["total_usd"])           # "57.50"
for rate in estimate["pricing"]["rates"]:
    print(f"  {rate['operation']:<18} ${rate['usd_per_result']}  ({rate['credits_per_result']} credits)")
```

```
57.50
  cached_result      $0.01  (1 credits)
  fresh_profile      $0.05  (5 credits)
  fresh_discovery    $0.08  (8 credits)
  email_found        $0.15  (15 credits)
```

The estimate is a **ceiling**. It assumes every email lookup succeeds; misses cost `$0.00`, so real spend is usually lower.

### A budget guard

```python
BUDGET_USD = 20.0


def within_budget(quantity: int, include_email: bool = False) -> bool:
    estimate = call("GET", "/pricing", params={"quantity": quantity, "include_email": include_email})
    ceiling = float(estimate["estimate"]["total_usd"])
    available = balance_usd()
    print(f"  ceiling ${ceiling:.2f} · budget ${BUDGET_USD:.2f} · balance ${available:.2f}")
    return ceiling <= BUDGET_USD and ceiling <= available


if within_budget(250, include_email=True):
    ...
```

## Reconcile from the receipts

Every successful response carries the exact charge. Don't infer spend — record it.

```python
def record(payload: dict, label: str) -> float:
    usage = payload.get("usage") or {}
    cost = float(usage.get("cost_usd") or 0)
    print(
        f"{label:<28} {usage.get('operation'):<18}"
        f" metered={usage.get('metered_results')} billed={usage.get('billed_results')}"
        f" ${cost:.2f} left=${usage.get('remaining_usage_usd')}"
    )
    return cost
```

| Receipt field | Meaning |
| --- | --- |
| `operation` | `cached_result` · `fresh_profile` · `fresh_discovery` · `email_found` |
| `metered_results` | Results that qualified for billing |
| `billed_results` | Results actually charged — the number you audit against |
| `cost_usd` | Charge for this call, as a string |
| `credits` | The same charge in credits (1 credit = $0.01) |
| `plan` | `free` or `paid` |
| `remaining_usage_usd` | Balance after this call |

`billed_results < metered_results` is normal on `/emails` — misses aren't billed.

## Free plan limits, precisely

| | Free (no key) | Free (key, unpaid) | Paid |
| --- | --- | --- | --- |
| Cached results | 50 per rolling 30 days | 50 per rolling 30 days | unlimited (metered) |
| `search` platforms | **TikTok only** | TikTok only | all six |
| `profile` | ❌ requires a key | ✅ cached | ✅ cached + fresh |
| `fresh=true` | ❌ | ❌ `upgrade_required` | ✅ |
| `/emails` | ❌ | ❌ `upgrade_required` | ✅ |

Paid is $50/month including $25 (2,500 credits) of usage.

```python
account = call("GET", "/account")
print(account["plan"], account.get("usage_balance"), account.get("scopes"))
```

## TypeScript

```ts
const API = "https://stormy.ai/api/v1";
const RETRYABLE = new Set([429, 500, 502, 503, 504]);
const FATAL = new Set([400, 401, 403, 404]);

export class StormyError extends Error {
  constructor(
    readonly status: number,
    readonly code: string | undefined,
    readonly recommendedTopupUsd: number | undefined,
    message: string,
  ) {
    super(`${status} ${code ?? ""}: ${message}`);
  }
}

const sleep = (s: number) => new Promise((r) => setTimeout(r, s * 1000));

export async function call(
  method: string,
  path: string,
  opts: { body?: unknown; idempotencyKey?: string; maxRetries?: number } = {},
): Promise<any> {
  const maxRetries = opts.maxRetries ?? 5;

  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    const response = await fetch(`${API}${path}`, {
      method,
      headers: {
        Authorization: `Bearer ${process.env.STORMY_API_KEY}`,
        "Content-Type": "application/json",
        ...(opts.idempotencyKey ? { "Idempotency-Key": opts.idempotencyKey } : {}),
      },
      body: opts.body ? JSON.stringify(opts.body) : undefined,
    });

    if (response.ok) return response.json();

    const payload = await response.json().catch(() => ({}));
    const error = payload?.detail?.error ?? payload?.error ?? {};

    if (FATAL.has(response.status) || response.status === 402 || !RETRYABLE.has(response.status) || attempt === maxRetries) {
      throw new StormyError(response.status, error.code, error.recommended_topup_usd, error.message ?? "");
    }

    const header = response.headers.get("Retry-After");
    const wait = header ? Number(header) : Math.min(60, 2 ** attempt + Math.random());
    console.warn(`${response.status} → retry ${attempt + 1}/${maxRetries} in ${wait.toFixed(1)}s`);
    await sleep(wait);
  }

  throw new Error("unreachable");
}
```

## Durable jobs absorb rate limits for you

Everything above is for **synchronous** calls. A durable job handles all of it internally:

- Provider cooldown → status `throttled`, **no attempt consumed**, resumes automatically.
- Transient error → status `retrying`, bounded exponential backoff, one attempt consumed.
- `poll_after_seconds` already reflects the real wait.

If you find yourself writing an elaborate 429 handler around a big fresh search, you probably wanted [a job](08-durable-jobs-for-large-collections.md).

## Checklist

- [ ] Never hard-code the rate card — read `GET /pricing`.
- [ ] Send a stable `Idempotency-Key` on every paid call, and reuse it on retry.
- [ ] Honour `Retry-After` exactly. Add jitter only when the server didn't specify a wait.
- [ ] Never retry `400`, `401`, `403`, `404`.
- [ ] Branch on `error.code`, not on the HTTP status alone — `402` means two different things.
- [ ] Persist `usage` from every response for reconciliation.
- [ ] Set a budget ceiling and check it against `GET /account` before large runs.
- [ ] Use durable jobs for anything over ~25 paid results.
- [ ] Never log an API key, and never put one in a URL, body, prompt or tool argument.

## Next

→ back to the [recipe index](README.md)
