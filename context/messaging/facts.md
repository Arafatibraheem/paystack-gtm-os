# Paystack: authorized copy facts

The ONLY source of names, numbers and claims for prospect-facing copy (`/campaign-copy` FACTS GATE). Anything not listed here renders as `{{placeholder}}`. Built from [context/docs/research/](../docs/research/) (checked 2026-11-13) and [messaging.md](messaging.md).

**Status:** F1 to F6 APPROVED 2026-12-02. F7, social-proof names, sender identity and primary CTA still PENDING. Nothing marked PENDING may appear in copy.

**Last updated:** 2026-12-02 (F1 to F6 approved by owner)

---

## Sender identity

| Field | Value |
|---|---|
| Sender name(s) | PENDING: owner to supply |
| Title | PENDING |
| Signature format | PENDING |
| Sender persona notes | PENDING |

## What we do (locked value prop)

The lead-in is verbatim; the tail may adapt per route.

- **Variant A:** "Paystack helps businesses in Africa get paid by anyone, anywhere in the world." Source: https://apps.shopify.com/paystack (verified, voice.md)
- **Variant B:** "Paystack is a payment service provider that facilitates easy, fast and secure online and in-person payments" Source: https://support.paystack.com/en/articles/2130562 (verified, voice.md)

Product one-liner (context, not copy): payment service provider for online and in-person payments for African businesses, live in Nigeria, Ghana, Kenya, South Africa and Côte d'Ivoire (company.md).

## Approved claims and numbers (use these exact phrasings)

| ID | Claim | Approved phrasing | Source | Approved by / date |
|---|---|---|---|---|
| F1 | Virtual account pricing | "Dedicated Virtual Accounts: 1% per transaction, capped at NGN 300" | https://support.paystack.com/hc/en-us/articles/360009881920 (company.md) | APPROVED by owner, 2026-12-02 |
| F2 | Nigeria local fee cap | "All local transaction fees are capped at NGN 2,000" | Same | APPROVED by owner, 2026-12-02 |
| F3 | Direct Debit | "Direct Debit charges your customers' bank accounts directly" (built with NIBSS) | https://paystack.com/docs/payments/ [search index, not fetched] (company.md) | APPROVED by owner, 2026-12-02 |
| F4 | Transfers | "single and bulk payouts through the Transfers API" | Same [search index, not fetched] | APPROVED by owner, 2026-12-02 |
| F5 | Pricing model | "Paystack only makes money when you do." | https://apps.shopify.com/paystack (verified) | APPROVED by owner, 2026-12-02 |
| F6 | Ownership | "owned by Stripe" | https://techcrunch.com/2020/10/15/stripe-acquires-nigerias-paystack-for-200m-to-expand-into-the-african-continent (company.md) | APPROVED by owner, 2026-12-02 |
| F7 | Scale | "300,000 merchants" (Semafor, Jan 2026) | https://www.semafor.com/article/01/20/2026/paystack-eyes-growth-beyond-payments-with-restructuring | PENDING |

**Formatting rules:**
- Write "Paystack", "PiggyVest", "Renmoney" exactly. No domains in copy.
- Currency as "NGN 300", "NGN 2,000".
- Funding amounts from enrichment (`round_amount_usd`) pass through as written.

## Numbers to keep fuzzy (never quote as hard numbers)

- "200,000+" businesses (conflicts with F7; use F7 only).
- "over 50% of online transactions in Nigeria" (2020 figure; unverified 2026 page).
- "more than twelvefold" volume growth (no base figure).
- Transfer (payout) pricing: Not found. Never quote.
- Any competitor's fees (third-party sources conflict).

## Authorized social-proof names

| Name | What it proves | Matches | Caveat | Approved by / date |
|---|---|---|---|---|
| PiggyVest | A large Nigerian savings app runs on Paystack (story title: "How PiggyVest Powers Savings for Over 2 Million Nigerians With Paystack") | W1 cell B (savings) | Logo-drop only. Do not quote the co-founder's card-cost line (not verified verbatim) | PENDING |
| Renmoney | A Nigerian lender credits Paystack for "a significant rise in loan collections" | W1 cell A (lending) | Paraphrase from the search index. Logo-drop only until the quote is checked on paystack.com/wall-of-love | PENDING |

No other customer name may appear in copy. MTN, Reliance HMO, Mouka, Chowdeck, Moove, Granadilla Swim, Shutabug: not authorized (wrong segment for W1 or unverified).

## Proof caveats

- PiggyVest proves a savings app at scale uses Paystack. It does not prove a cost saving.
- Renmoney's collections result is a paraphrase. Until verified, use the name only, not the result.
- No investment-app customer exists in research: W1 cell C has no proof.

## Banned

### Banned angles
- "Cheapest" or any price comparison with competitors (third-party fees conflict, competitors.md).
- Claims that Paystack helps with CBN AML compliance or e-invoicing (link INFERRED, not in research).
- Credit, loans or banking offered to merchants (Paystack MFB products unknown).
- Availability in Egypt or Rwanda.
- Any reference to Paystack's 2025 leadership change.
- Anything that diagnoses the prospect as failing (iron law 14 + insult test).

### Banned words and phrasing (company-specific)
- "neobank"
- Global list: `knowledge-base/playbooks/copy-bans.yaml` (includes em dashes, "free", "curious").

### Never in copy
- Trustpilot complaints, held-funds issues, internal research notes.

## Voice notes

From [brand.md](../brand-kit/brand.md): plain, short, Africa-first, on the merchant's side. Words: "simple", "easy", "fast", "secure", "fair", "get paid".
- Hedges about the prospect: "my guess is", "could be off", "probably".
- Subjects: lowercase, 3 to 5 words, same subject across the thread.

## CTA ladder

- **Primary:** PENDING owner choice (a question, no calendar link).
- **Final email:** referral ask ("is someone else the right person for payments?").
- Never: "book a call", calendar links, "free".

## Internal only

- Volume estimates, signal scores, segment rankings, Clay costs.
