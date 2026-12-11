I host websites for a handful of small businesses on my own VPS. Every month I had to work out who owed what, send each client a message, check Mobile Money notifications, and chase the ones who forgot. With three clients that was annoying. With the six I'm aiming for, it would become a part-time job.

So I built **billing-api**: a small service that bills each client on the 28th by SMS and email, takes payment through Paystack (Mobile Money or card), sends reminders, and alerts me when someone is more than two months behind. It runs in production, and real clients pay real cedis through it.

This post covers the decisions that mattered. Most of them turned out to be about **not trusting things**: not the network, not the webhook, not the payment provider's numbers, and not my own assumptions.

> **Code:** [github.com/kev-69/billing-api](https://github.com/kev-69/billing-api) · **Threat model:** [SECURITY.md](https://github.com/kev-69/billing-api/blob/main/SECURITY.md)

## Why not just use n8n?

My first instinct was a no-code workflow tool. It would have handled "send a message on the 28th". It falls apart on the rules that make billing billing:

- Clients can **prepay up to 3 months**, and a payment has to settle the **oldest unpaid month first**.
- Clients can skip up to **2 months in a row** before I'm alerted. Nobody approves a skip; they just don't pay.
- A payment must be applied **exactly once**, even if Paystack sends the webhook three times and the client refreshes the confirmation page.
- A message must be sent **exactly once**, even if the server crashes halfway through the send.

Those are state-machine and concurrency problems. I wanted them in code I could test, so the stack is **Node.js + TypeScript, Fastify, Postgres**, deployed as one Docker container on Coolify.

## The hard part: exactly once

Payments arrive from two directions that race each other: Paystack's server-to-server **webhook**, and the client's browser landing on the **callback page** after checkout. Either can arrive first, and either can arrive more than once.

The fix is to make "apply this payment" a transition that can only succeed once:

```sql
UPDATE payment_intents
   SET status = 'paid', paid_at = now()
 WHERE reference = $1 AND status = 'pending'
```

It runs inside a transaction that first takes a row lock on the client (`SELECT ... FOR UPDATE`), so two concurrent confirmations for the same client queue up instead of interleaving. If the `UPDATE` changes zero rows, someone else already applied the payment and we return `already_processed`. There's a test that fires three confirmations in parallel and checks that exactly one wins.

Messages use the **outbox pattern**. Generating a bill writes the message rows in the *same transaction* as the invoice. A worker then claims messages with `FOR UPDATE SKIP LOCKED` and a 5-minute lease, sends them, and retries failures with exponential backoff. Each message has a unique idempotency key (`bill:<invoice-id>:sms`), so re-running the billing job can never double-message a client. If SMS fails permanently, it falls back to email, and I only get an alert if *no* channel delivered.

Two smaller decisions that fintech interviewers like to ask about:

- **Money is stored as integers** (pesewas), never floats.
- **The billing job is idempotent by construction**: `UNIQUE(client_id, period)` on invoices. If the server is down on the 28th, the job catches up when it comes back, and running it twice does nothing the second time.

## Trust nothing from the webhook

The Paystack webhook is the most dangerous endpoint in the system: anyone on the internet can POST to it, and a successful request marks invoices as paid. It's defended in layers:

1. **Signature:** an HMAC-SHA512 over the *raw* request body, compared in constant time. I keep the raw bytes before JSON parsing, because re-serialising the JSON can change the bytes and break or weaken the check.
2. **Don't trust the body anyway.** Even a correctly signed event isn't used for amounts. The service calls Paystack's verify API itself and compares the status, currency and amount with the amount *it* stored when the checkout started. The browser never decides the price: it sends only "how many months", and the server recomputes the price.
3. **Ignore what you don't recognise.** Events for references we never created are logged and dropped.

## The bug real money found

The first live payment I made to myself (a GHS 5 test bill) came back as **"amount mismatch"**.

My Paystack account passes the processing fee on to the customer, so I was charged **GHS 5.10**. Paystack's `amount` field reports what the customer paid, *including* the fee. My strict equality check (`500 !== 510`) correctly refused to apply a payment it didn't understand, alerted me, and left the invoice unpaid.

That was the safe failure mode, and the right one. A payment check should fail closed. But it was still a bug. Paystack also returns `requested_amount`: what the merchant asked for, before the fee. The fix:

```ts
export function amountMatches(tx: PaystackTransaction, expected: number): boolean {
  if (tx.currency !== "GHS") return false;
  const requested = tx.requested_amount ?? tx.amount;
  return requested === expected && tx.amount >= expected;
}
```

I also added a **"Re-check with Paystack"** action for payments that were flagged. It re-verifies with the API and applies the payment if it now checks out, using the same exactly-once transition, so clicking it twice is harmless. Tests and a sandbox didn't show me this; a real merchant setting on a real account did.

## Threat-modelling my own production app

Once it worked, I wrote a proper threat model ([SECURITY.md](https://github.com/kev-69/billing-api/blob/main/SECURITY.md)): the assets (payment integrity, the Paystack key, admin credentials, client data), the trust boundaries, and STRIDE for every entry point, each mitigation linked to the code that implements it.

Writing it down forced me to *test* claims I had only assumed. The most interesting one:

### "Failed logins are throttled per IP"

The dashboard allowed 10 failed logins per IP per 15 minutes. But behind Cloudflare and Traefik, *which* IP does the app see? I sent two requests to production, one of them with a forged `X-Forwarded-For` header, and read the logs:

| Request | IP the app logged |
|---|---|
| normal | `172.69.x.x` |
| with forged `X-Forwarded-For: 203.0.113.77` | `172.70.x.x` |

The good news: the forged header was dropped, so the throttle couldn't be bypassed by spoofing. The bad news: **both were Cloudflare edge IPs**. Every visitor shared a bucket with everyone else on the same edge. An attacker near me could burn 10 attempts and **lock me out of my own dashboard**, while a distributed attacker got 10 guesses *per edge*.

The fix has two parts:

- Trust exactly **one** proxy hop (Traefik), so `req.ip` is always the address Traefik wrote, never something a client supplied.
- Use Cloudflare's `CF-Connecting-IP` header (the real visitor IP) **only if the connection actually came from a published Cloudflare IP range**. Otherwise anyone who connects to the server directly could set that header to get fresh attempts.

Integration tests now cover both directions: a second visitor on the same edge isn't locked out, and rotating spoofed headers without a Cloudflare hop buys nothing. After deploying, I made one deliberately wrong login against production and confirmed the log now shows my real IP.

### Other things the review turned up

- **No Content-Security-Policy.** All output was already escaped, but one escaping bug would have been one XSS away from a session on the admin dashboard. Each page has exactly one inline script, so the CSP allows that script *by SHA-256 hash*, and nothing else: `default-src 'none'`, no third-party origins, `frame-ancestors 'none'`. A test computes the hash of the script in the rendered page and checks that it matches the header, so the policy can't silently drift from the code.
- **22 high-severity CVEs in the container**, all in the copy of `npm` bundled with the Node base image. My app never runs npm in production; it starts with `node dist/index.js`. Removing npm, npx, corepack and yarn from the runtime stage cleared every finding and took tools away from anyone who ever gets a shell in the container.

## Security in CI, not just in a document

A threat model goes stale the moment the code changes, so the checks run on every push:

| Check | Catches |
|---|---|
| Typecheck + 40 tests against a **real Postgres** service container | Logic and concurrency regressions, including the security tests |
| `npm audit` + `npm audit signatures` | Known-vulnerable or tampered dependencies |
| **gitleaks** over the full git history | Secrets committed at any point, not just in the latest commit |
| **Trivy** on the built image | OS and runtime CVEs in what actually ships |
| **CodeQL** (`security-extended`) | Injection, XSS and insecure-crypto patterns |
| **Dependabot** | Stale npm packages, GitHub Actions and base images |

The workflow itself is treated as attack surface: third-party actions are pinned to **full commit SHAs** (a tag can be moved to malicious code; a SHA can't), the token is read-only by default, and checkout doesn't persist credentials.

## A debugging detour: why my deploys weren't deploying

For a while, redeploying from the Coolify dashboard silently shipped *old code*. Only deploys triggered by a git push picked up changes.

I traced it to a regular expression in Coolify's deployment job that resolves the commit to build:

```php
preg_match('/\b([0-9a-fA-F]{40})(?=\s*\t)/', $output, $matches)
```

It matches a **40-character** SHA-1. My repository had been created with git's newer **SHA-256** object format, whose hashes are 64 characters. The match failed, so Coolify fell back to the literal string `HEAD`, which became the Docker image tag, so every manual deploy reused whatever image was last tagged `HEAD`.

The fix was to convert the history to SHA-1 (`git fast-export | git fast-import` into a fresh repository, then verify every commit's tree and metadata matched) and recreate the GitHub repo, since GitHub can't convert a repository's hash format in place. It's a niche bug, but the method generalises: when a system behaves impossibly, read the code that makes the decision.

## What I'd do next

The [residual risks](https://github.com/kev-69/billing-api/blob/main/SECURITY.md#5-residual-risks-and-roadmap) section lists what I've accepted for a single-operator system, and the order I'd tackle it:

1. Put the admin API and dashboard behind an IP allowlist or Cloudflare Access.
2. Add TOTP as a second factor and server-side sessions that can be revoked.
3. Add an append-only audit log of admin actions (marking paid, waiving bills).
4. Add a nightly **reconciliation** job comparing Paystack's transactions with my records. The fee bug made the case for this.

## Takeaways

- **Fail closed on money.** The mismatch bug was annoying, but it was annoying *safely*: nothing was applied that the system didn't understand.
- **Idempotency is a design property, not a retry setting.** Unique constraints, conditional updates and row locks did more than any amount of careful retry logic.
- **Write the threat model, then test it against production.** The throttle looked right in code review. Only a probe against the real infrastructure showed that "per IP" meant "per Cloudflare edge".
- **Small systems deserve real engineering when real money is involved.** The whole service is a few thousand lines of TypeScript, and every one of these lessons still applied.

*I built this with an AI pair programmer. The decisions, the production debugging and the threat model are things I can walk through line by line, and that was the point of writing this up.*
