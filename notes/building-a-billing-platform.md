I host websites for a handful of small businesses on my own VPS, and chasing monthly payments by hand was turning into a part-time job. So I built **billing-api**: it bills each client on the 28th by SMS and email, takes Mobile Money or card payments through Paystack, sends reminders, and alerts me when someone falls two months behind. Real clients pay real cedis through it.

Most of the decisions that mattered came down to **not trusting things**: the network, the webhook, the payment provider's numbers, and my own assumptions.

> **Code:** [github.com/kev-69/billing-api](https://github.com/kev-69/billing-api) · **Threat model:** [SECURITY.md](https://github.com/kev-69/billing-api/blob/main/SECURITY.md)

## Exactly once

A payment can arrive twice: from Paystack's webhook and from the client's browser returning after checkout, in either order, sometimes more than once. So applying a payment is a transition that can only succeed once:

```sql
UPDATE payment_intents
   SET status = 'paid', paid_at = now()
 WHERE reference = $1 AND status = 'pending'
```

It runs under a row lock on the client. If it changes zero rows, the payment was already applied. A test fires three confirmations in parallel and checks that exactly one wins. Messages use the outbox pattern with a unique key per message, so re-running the billing job never texts a client twice. Money is stored as integers (pesewas), never floats.

## Trust nothing from the webhook

Anyone on the internet can POST to the webhook, and a successful request marks invoices as paid. So it checks an HMAC-SHA512 signature over the raw body, and even then it doesn't trust the amount: it asks Paystack's verify API directly and compares the result with the price the server stored when checkout started.

## The bug real money found

My first live test payment, a GHS 5 bill, was rejected as an **amount mismatch**. My account passes Paystack's fee to the customer, so I paid GHS 5.10, and the strict check (`500 !== 510`) refused it. That was the right way to fail, since a payment check should fail closed, but it was still a bug. The fix compares Paystack's `requested_amount` (the price before the fee) instead. No test or sandbox showed me this. A real account setting did.

## Testing the threat model against production

Writing a threat model made me test claims I had only assumed, like "failed logins are throttled per IP." Behind Cloudflare and Traefik, the app was seeing **Cloudflare's edge IPs**, not visitors'. Everyone on the same edge shared one bucket, so an attacker nearby could lock me out of my own dashboard.

The fix trusts exactly one proxy hop, and reads `CF-Connecting-IP` only when the connection really comes from Cloudflare's published IP ranges. Otherwise anyone could set that header to get fresh attempts. Tests now cover both cases, and a deliberately wrong login on production confirmed that the logs show my real IP.

The same review added a hash-based Content-Security-Policy and removed npm from the production image. That cleared 22 high-severity CVEs. Tests, secret scanning, image scanning and CodeQL now run on every push.

## Takeaways

- **Fail closed on money.** The fee bug was annoying, but it was annoying safely.
- **Idempotency is a design property, not a retry setting.** Unique constraints, conditional updates and row locks did the work.
- **Test the threat model against the real system.** "Per IP" looked right in code review. Only a probe against production showed it meant "per Cloudflare edge".

*Built with an AI pair programmer. The decisions, the production debugging and the threat model are things I can walk through line by line.*
