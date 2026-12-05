# W1: Recently funded Nigerian fintechs

**Status:** COPY-APPROVED 2026-12-02 · CLAY-READY 2026-12-05 (Clay fixes approved by owner)

Built with `/build-workflow-spec`. Inputs: [signal-matrix.md](../../../context/icp/signal-matrix.md) (signal U1, tracker row W1), [icp.md](../../../context/icp/icp.md) (segment 1), [personas.md](../../../context/icp/personas.md), [gtm-system.md](../../../context/docs/gtm-system.md), [research/](../../../context/docs/research/). Clay sources checked against [clay/expert.md](../../../knowledge-base/playbooks/clay/expert.md), [clay/iron-laws.md](../../../knowledge-base/playbooks/clay/iron-laws.md) and [tools/rex/action-registry.md](../../../tools/rex/action-registry.md).

Every specific Paystack fact below names its research file. Copy uses only facts approved in [facts.md](../../../context/messaging/facts.md) (F1 to F6). Copy is in the `## Copy` section at the end.

**Owner decisions 2026-12-05:** trigger source = Clay Find Companies + Crunchbase enrichment; suppression window = 90 days; company size = 11+ employees; no minimum round amount.

---

## 1. Mother Intent (trigger) [ENGINE]

**A Nigerian fintech announced a funding round in the last 90 days.**

Catalog match: "Companies fundraising" ([workflow-anatomy.md](../../../knowledge-base/playbooks/workflow-anatomy.md)). The catalog limits this intent to VC-backed tech startups. Nigerian fintechs fit: Nigeria is one of the four largest funding markets in Africa in H1 2026 ([market.md](../../../context/docs/research/market.md)).

## 2. Inclusion / Exclusion [ICP]

### Include

| Filter | Value | Source |
|---|---|---|
| HQ country | Nigeria. Clay Find Companies location filter, headquarters only | icp.md segment 1 |
| Industry (search filter) | Clay Find Companies `industry` = `Financial Services`. Confirm the exact label in the Clay UI on the first run; add more labels only if the first run shows fintechs filed elsewhere | icp.md segment 1 |
| Business model | Lending, savings or investment app that collects money from consumers. Decided by signal 2, not by the search filter | icp.md segment 1 |
| Company size | 11+ employees: Clay `company_size` buckets `11-50`, `51-200`, `201-500`, `501-1,000`, `1,001-5,000`, `5,001-10,000`, `10,001+` | Owner decision 2026-12-05 (icp.md sets no threshold; this is W1 only). Buckets: action-registry.md |
| Trigger | Last funding round announced 0 to 90 days before the run date (Crunchbase) | signal-matrix.md U1 |
| Round type / amount | Any round type. No minimum amount; undisclosed amounts pass | Owner decision 2026-12-05 |
| Recipient (primary) | Economic buyer: founder or co-founder | personas.md; signal-matrix.md W1 |
| Recipient (fallback) | Champion: CTO or IT Manager, only if no founder is found | personas.md; gtm-system.md step 6 |

### Exclude

| Who | How it's read | Why |
|---|---|---|
| Existing Paystack users | HubSpot lists the domain as a customer (primary guard). BuiltWith shows Paystack on the site (secondary: BuiltWith cannot see payments inside mobile apps, so a blank does not clear a company) | Already customers. Removes PiggyVest and Renmoney ([customers.md](../../../context/docs/research/customers.md)) |
| Open deals | HubSpot deal with a stage that is not closed | Already in talks with sales |
| Competing payment providers | Company name matches a row in the `W1 · CBN PSP list` lookup table (CSV copied by hand from cbn.gov.ng/PaymentSystem/PSPs.asp, refreshed monthly). The list has names, not domains: match on a normalised name (lowercase, no "Ltd", "Limited", "Plc"), and review matches by hand for the first two runs | Likely competitors (signal-matrix.md N2) |
| Model outside segment 1 | `fintech_model` = `other` | Not a lending, savings or investment app |
| Contacted recently | HubSpot last-contacted date 90 days or less before the run date | gtm-system.md step 1. Window: 90 days (owner decision 2026-12-05) |
| Unsubscribed | Global suppression list | Permanent |

## 3. Sources [ENGINE]

| Purpose | Source | Clay action |
|---|---|---|
| Base list (table source) | Clay Find Companies | Search: HQ Nigeria, industry and size filters from section 2. Returns name, domain, size, industry, description, LinkedIn URL. It has no round date (only a total funding range), so it cannot trigger on its own (action-registry.md) |
| Trigger data | Crunchbase | Per-row Crunchbase company enrichment on the domain: last funding date, last round type, last round amount in USD. Exact output field names confirmed on the first row |
| Business model | Company homepage + Find Companies description | Claygent with a fixed-enum output (signal 2) |
| Paystack already in use | BuiltWith | "Find Technology Stack" |
| Competitor screen | `W1 · CBN PSP list` (manual CSV, see section 2) | Lookup by normalised company name. Not an HTTP call: the Clay HTTP API calls JSON APIs and cannot scrape web pages (clay/expert.md) |
| Pipeline and suppression | HubSpot | Native HubSpot lookup by domain: customer status, open deals, last-contacted date |

**Not used in v1:** Africa: The Big Deal and The Condia funding tracker. They are web pages, not APIs, so Clay's HTTP API cannot read them. v2 option: Apify or the Clay Chrome extension into a separate source table, consolidated by domain (iron law 4: one table, one data source).
| People | Clay "Find People" | Titles from section 2 |
| Emails | Prospeo → Icypeas → LeadMagic → Findymail, then Bounceban | gtm-system.md step 7 |

## 4. Signals table [ENGINE]

| # | Signal | Role | How it's read | Output |
|---|---|---|---|---|
| 1 | Funded recently | **trigger** | Formula on the Crunchbase last funding date: `days_since_round` = run date minus last funding date, in days. `funded_recently` = true when `days_since_round` is 0 to 90. Empty date = false | `days_since_round`, `funded_recently` = true / false |
| 2 | Business model | **router** | Claygent on the homepage plus the Find Companies description. Output is exactly one of four values, no free text: `lending` (loans to consumers or businesses), `savings` (customers deposit money to save), `investment` (customers deposit money to invest), `other`. Tie-break when a company does more than one: the model named in the homepage headline wins; if unclear, order is `lending` > `savings` > `investment`. Prompt written with `/prompt-builder` before the build; tested on 10 rows (iron law 7) | `fintech_model` |
| 3 | Round type | **context-clause** | Formula on the Crunchbase last round type: contains "Pre-Seed" → `pre_seed`; "Seed" → `seed`; "Series A" → `series_a`; "Series B" → `series_b`; "Series C" or any later letter → `series_c_plus`; "Debt" → `debt`; "Grant" → `grant`; anything else (angel, convertible note, corporate round, undisclosed) or empty → `unknown`. Check the pre-seed rule runs before the seed rule. Confirm the label spellings on the first row | `round_type` |
| 4 | Amount disclosed | **context-clause** | Formula on the Crunchbase last round amount in USD: `amount_disclosed` = true when it is a number above 0, else false. `round_amount_usd` = that number written in full with a dollar sign and thousands separators (2500000 → "$2,500,000"). Never rounded, abbreviated or estimated | `amount_disclosed`, `round_amount_usd` |
| 5 | Days since round | **context-clause** | Formula on `days_since_round` (signal 1): 0 to 30 = `this_month`; 31 to 90 = `recent` | `round_recency` |

**One router only: business model.** It is the only read that changes which Paystack product fits. Funding (signals 3 to 5) adds one line of context in copy and never routes.

**Considered and not used:**
- **Competitor gateway detected (Flutterwave or Rave):** these fintechs mostly take payments inside their mobile apps, and BuiltWith only scans the marketing website. A blank result would not mean "no gateway", so it cannot route reliably.
- **Hiring payments engineers (U5):** adds Clay cost, and Nigerian job data coverage is unconfirmed. v2 candidate.

**Volume:** research gives 110 deals over $100k across Nigeria, Egypt, Kenya and South Africa in H1 2026, all sectors ([market.md](../../../context/docs/research/market.md)). Nigerian lending, savings and investment fintechs are an unknown fraction of that. Expect single-digit to low-double-digit companies a month (INFERRED). Confirm with the first Clay run.

## 5. Routing matrix with angles [ENGINE]

**Axis:** `fintech_model`. 4 values: 3 send cells + 1 exclusion cell. No second axis.

| Cell | Deterministic read | What it tells us (inferred situation) | The angle it earns |
|---|---|---|---|
| A. Lending | `funded_recently` = true AND `fintech_model` = `lending` | A lender that just raised is putting new money into loans. More loans out means more repayments to collect each month (INFERRED). | **Collecting repayments as the loan book grows.** Direct Debit charges the borrower's bank account directly, built with NIBSS ([company.md](../../../context/docs/research/company.md)). Peer proof: Renmoney credited Paystack with a rise in loan collections ([customers.md](../../../context/docs/research/customers.md), paraphrase, unverified until checked on the Wall of Love). |
| B. Savings | `funded_recently` = true AND `fintech_model` = `savings` | A savings app that just raised is pushing to grow users. More users means more deposits coming in, many of them recurring (INFERRED). | **Deposit costs that stay capped as deposits grow.** Dedicated Virtual Accounts are 1% capped at NGN 300; Direct Debit for scheduled saving (INFERRED: research says only that Direct Debit charges customers' bank accounts) ([company.md](../../../context/docs/research/company.md)). Peer proof: PiggyVest is a named Paystack customer ([customers.md](../../../context/docs/research/customers.md)). |
| C. Investment | `funded_recently` = true AND `fintech_model` = `investment` | An investment app that just raised is growing users who fund wallets and later withdraw. Money moves in both directions (INFERRED). | **Money in and money out on one API.** Dedicated Virtual Accounts for funding wallets, Transfers for single and bulk payouts ([company.md](../../../context/docs/research/company.md)). Transfer pricing is Not found in research: copy may not quote a payout fee. No named investment-app customer in research: no peer proof in this cell. |
| D. Other | `fintech_model` = `other` | Not a lending, savings or investment app. Outside segment 1. | **No send.** Row stops at the fit check and is counted in the weekly loop as an ICP gap (gtm-system.md step 4). |

**Context-clause combinations (do not route):** every send cell can carry one funding line. What each value allows:

| Read | Value | What copy may say |
|---|---|---|
| `round_recency` | `this_month` | Refer to the round as just announced |
| `round_recency` | `recent` | Refer to the round as announced in recent months, never "just" |
| `round_type` | any value except `unknown` | May name the round type |
| `round_type` | `unknown` | Must not name a round type |
| `amount_disclosed` | true | May state `round_amount_usd` exactly as written |
| `amount_disclosed` | false | Must not mention an amount |

**Branch coverage check:**
- All three send cells use only `fintech_model`, the funding reads and the company name, which every row that passes the fit check has.
- Cell C has no peer proof, so its angle does not depend on one.
- No cell depends on round type or amount, so a row with `unknown` / no amount still gets its full angle.

**Niche-native test:** each angle ties the funding event to the money flow of that specific model: repayments for lenders, deposits for savers, two-way flows for investment apps. A generic payments company could not send them unchanged without the named Paystack products and capped fees.

**Inference stops at what they are doing** (lending more, growing deposits, moving money both ways). Nothing here claims how they feel or what is broken for them. That step needs owner approval.

## 6. Variables contract [ENGINE]

| Variable | Source field | Exists in branches |
|---|---|---|
| `{{first_name}}` | Clay "Find People" first name | A, B, C |
| `{{company_name}}` | Clay "Enrich Company" name, cleaned (no "Ltd", "Limited", "Inc") | A, B, C |
| `{{round_recency}}` | Signal 5 | A, B, C |
| `{{round_type}}` | Signal 3 | A, B, C, only when not `unknown` |
| `{{round_amount_usd}}` | Signal 4, formatted "$2,500,000" | A, B, C, only when `amount_disclosed` = true |
| `{{round_type_display}}` | Formula on `round_type`: `pre_seed` = "pre-seed round", `seed` = "seed round", `series_a` = "Series A", `series_b` = "Series B", `debt` = "debt facility", `grant` = "grant"; `series_c_plus` and `unknown` = empty (copy uses the "no type" lines) | A, B, C. This is what copy prints wherever it shows `{{round_type}}` |
| `{{fintech_model}}` | Signal 2 | Routing only. Never printed in copy |
| `{{recipient_role}}` | `founder` or `technical` (fallback champion) from step 6 | A, B, C. Lets copy adjust for a CTO / IT Manager recipient |
| `{{e1l1}}` | Formula: picks one of the 8 funding lines in Copy > Email 1 from `round_recency`, whether `round_type_display` is empty, and `amount_disclosed` | A, B, C |
| `{{e1l2}}` | Formula: situation line by `fintech_model` (Copy > Email 1) | A, B, C |
| `{{e1l3}}` | Formula: value-prop line by `fintech_model` (Copy > Email 1) | A, B, C |
| `{{e1cta}}` | Formula: closing question by `fintech_model` (Copy > Email 1) | A, B, C |
| `{{dm1}}` | Formula: LinkedIn DM 1 by `fintech_model` (Copy > LinkedIn) | A, B, C |
| `{{sender_signature}}` | Set in the sequencer, not in Clay. PENDING in facts.md | A, B, C |

Emails 2 and 3 and DM 2 are static text with spintax and only use `{{first_name}}` and `{{company_name}}`.

**Paystack facts:** the copy writes approved facts F1 to F6 ([facts.md](../../../context/messaging/facts.md)) directly into the text, so Clay needs no fact columns. Peer proof (PiggyVest for cell B, Renmoney for cell A) stays out until facts.md approves those names. Transfer pricing: Not found, never quoted.

## 7. Cadence & channel [ENGINE]

| Item | Value | Source |
|---|---|---|
| Periodicity | Always-on. Every two weeks: re-run the Find Companies search (dedupe on domain), then re-check Crunchbase on rows that are not suppressed. Triggered by n8n | gtm-system.md step 1 (funding = bi-weekly) |
| Re-entry | A company re-enters only on a new funding round after the 90-day suppression window | gtm-system.md step 1; owner decision 2026-12-05 |
| Channel | Email + LinkedIn, staggered. Email only if no LinkedIn URL; LinkedIn only if no valid email | gtm-system.md step 8 |
| Email steps | Day 0, 3 to 4, 7 to 10, optional 14+ | copy-frameworks.md |
| LinkedIn | Empty connection request day 1 to 2; at most 2 DMs; 20 to 30 requests a day per account | linkedin-dm-frameworks.md |
| Before launch | `/campaign-qa` and `/inbox-placement-test` pass, then owner approves the send | gtm-system.md step 8; CLAUDE.md |

---

## Definition of done

- [x] Mother intent: one sentence, signal-led, matched to the catalog
- [x] Inclusion: ICP box + trigger definition + recipient, tagged [ICP]
- [x] Exclusion: who's out and why
- [x] Sources: trigger + every enrichment
- [x] Signals table: every read deterministic, every role declared
- [x] Count clusters declared (signal 5 is a context-clause; clusters declared anyway)
- [x] Routing matrix with the angle column complete
- [x] Branch coverage checked
- [x] Variables contract mapped to source fields
- [x] Engine/ICP markers on every section
- [x] Cadence & channel declared
- [x] Owner approval of the structure: signals table and angle matrix approved 2026-12-02, with the tie-break rule and the cell B INFERRED flag added
- [x] Every source checked against what Clay can reach (search, enrichment, lookup, AI column, formula), 2026-12-05
- [x] Clay build order with run conditions (section 8)
- [x] Owner review of the 2026-12-05 Clay fixes: approved 2026-12-05

## Open items for this workflow

1. Email sequencer and LinkedIn tool not chosen (gtm-system.md open decisions).
2. Confirm the Renmoney quote on paystack.com/wall-of-love before cell A uses it.
3. First run: confirm the Clay industry label, the Crunchbase output field names and round-type spellings, and the monthly volume.
4. Crunchbase credit cost per company: measure with `/calculate-costs` on the first 10 rows before running the full list.
5. Before launch: sender identity and primary CTA are PENDING in facts.md.

## 8. Clay build plan [ENGINE]

Workbook `W1 · Funded NG fintechs` (iron law 2: one workbook per workflow). Build with auto-run off and test each paid column on 10 rows first (iron laws 6 and 7).

**Tables**

| Table | Source | Purpose |
|---|---|---|
| `W1 · Companies` | Clay Find Companies (section 2 filters) | One row per company; all company signals and routing |
| `W1 · CBN PSP list` | CSV copied by hand from cbn.gov.ng, refreshed monthly | Lookup only, for the competitor screen |
| `W1 · People` | Clay Find People, fed from Companies rows with `ready_for_people` = true | Contacts, emails, copy variables |

**`W1 · Companies` columns, in run order.** Free checks run before paid ones (iron law 12: run conditions, not filters).

| # | Column | Type | Runs when |
|---|---|---|---|
| 1 | `domain_clean` | Formula: lowercase, no www, no path | Always |
| 2 | `hubspot_status` | HubSpot lookup by domain: customer, open deal, last-contacted date | `domain_clean` not empty |
| 3 | `cbn_match` | Lookup into `W1 · CBN PSP list` on the normalised name | Always |
| 4 | `excluded_pre` | Formula: true if HubSpot customer, open deal, last contact 90 days or less ago, or `cbn_match` found | Always |
| 5 | Crunchbase enrichment | Enrichment (paid) | `excluded_pre` = false |
| 6 | `days_since_round`, `funded_recently` | Formula (signal 1) | Crunchbase returned |
| 7 | `round_type`, `round_type_display` | Formula (signal 3) | `funded_recently` = true |
| 8 | `amount_disclosed`, `round_amount_usd` | Formula (signal 4) | `funded_recently` = true |
| 9 | `round_recency` | Formula (signal 5) | `funded_recently` = true |
| 10 | BuiltWith tech stack | Enrichment (paid) | `funded_recently` = true |
| 11 | `fintech_model` | Claygent (paid, signal 2) | `funded_recently` = true AND BuiltWith shows no Paystack |
| 12 | `ready_for_people` | Formula: `funded_recently` = true AND `fintech_model` is `lending`, `savings` or `investment` AND not excluded | Always |

**`W1 · People` columns, in run order.**

| # | Column | Type | Runs when |
|---|---|---|---|
| 1 | Find People: founder or co-founder | Search | Company row `ready_for_people` = true |
| 2 | Find People: CTO or IT Manager | Search | No founder found |
| 3 | `recipient_role` | Formula: `founder` or `technical` | Person found |
| 4 | One person per company | Dedupe on company domain, keep the most senior (iron laws 13 and 14) | Always |
| 5 | Email waterfall: Prospeo → Icypeas → LeadMagic → Findymail | Enrichment (paid) | One kept person per company |
| 6 | Bounceban | Validation (paid) | Email found |
| 7 | Copy variables: `e1l1`, `e1l2`, `e1l3`, `e1cta`, `dm1` | Formulas from the company row (section 6) | Bounceban valid, or LinkedIn URL present |

Export to the sequencer and LinkedIn tool only after `/campaign-qa`, `/inbox-placement-test` and owner approval (section 7).

---

## Copy

Written with `/campaign-copy`. Facts: [facts.md](../../../context/messaging/facts.md) F1 to F6 only (approved 2026-12-02). No customer names (PiggyVest and Renmoney pending). Sender resolved by the sequencer as `{{sender_signature}}`. Closing questions proposed by Claude, approved with Email 1.

### Email 1 (day 0, new thread) · APPROVED 2026-12-02

**Subject:** `{{{company_name}} + payments|payments at {{company_name}}|{{company_name}} payments question}`

```
{{first_name}},

{{e1l1}}

{{e1l2}}

{{e1l3}}

{{e1cta}}

{{sender_signature}}
```

**e1l1: funding line** (exhaustive, no fallback)

| Condition | Line |
|---|---|
| `this_month` + type + amount | {{company_name}} announced a {{round_amount_usd}} {{round_type}} this month. |
| `this_month` + type, no amount | {{company_name}} announced its {{round_type}} this month. |
| `this_month`, no type + amount | {{company_name}} announced {{round_amount_usd}} in new funding this month. |
| `this_month`, no type, no amount | {{company_name}} announced a new funding round this month. |
| `recent` + type + amount | {{company_name}} announced a {{round_amount_usd}} {{round_type}} in recent months. |
| `recent` + type, no amount | {{company_name}}'s {{round_type}} came out in recent months. |
| `recent`, no type + amount | {{company_name}} announced {{round_amount_usd}} in funding in recent months. |
| `recent`, no type, no amount | {{company_name}} announced a funding round in recent months. |

`round_type` display: `pre_seed` = "pre-seed round", `seed` = "seed round", `series_a` = "Series A", `series_b` = "Series B", `debt` = "debt facility", `grant` = "grant". `series_c_plus` and `unknown` use the "no type" lines.

**e1l2: situation guess** (exhaustive over send cells)

| Cell | Line |
|---|---|
| A. Lending | My guess is a good part of it goes into new loans, which means more repayments to collect every month. |
| B. Savings | Probably the push now is more savers, and with them a lot more deposits coming in. |
| C. Investment | Could be off, but I'd expect more users funding wallets now and cashing out later. |

**e1l3: value prop**

| Cell | Line | Fact |
|---|---|---|
| A. Lending | Paystack's Direct Debit charges your borrowers' bank accounts directly. | F3 |
| B. Savings | On Paystack, Dedicated Virtual Accounts cost 1% per transaction, capped at NGN 300, so the fee stops growing as deposits get bigger. | F1 |
| C. Investment | Paystack covers both sides: Dedicated Virtual Accounts for money in, single and bulk payouts through the Transfers API for money out. | F1, F4 |

**e1cta: closing question**

| Cell | Line |
|---|---|
| A. Lending | How are you collecting repayments today? |
| B. Savings | How are deposits coming in today? |
| C. Investment | How are you handling deposits and withdrawals today? |

### Email 2 (day 3 to 4, same thread) · APPROVED 2026-12-02

Static for all cells (F2 applies to every local Nigerian payment). New value vs Email 1: F2 and F5.

**Subject:** `Re:` + Email 1 subject

```
{{first_name}},

{A quick note on cost|One more thing on cost|On cost}: all local transaction fees on Paystack are capped at NGN 2,000.

{Paystack only makes money when you do.|That's the model: Paystack only makes money when you do.}

{Worth comparing against what {{company_name}} pays now?|Would it help to compare that with your current fees?}

{{sender_signature}}
```

### Email 3 (day 7 to 10, same thread) · APPROVED 2026-12-02

Static for all cells. Close-out and referral ask. New value: F6.

**Subject:** `Re:` + Email 1 subject

```
{{first_name}},

{Last note from me on this.|This is my last note on this.}

{Paystack is owned by Stripe, if that's useful context for whoever handles payments.|For whoever handles payments there: Paystack is owned by Stripe.}

{Is that you, or someone else at {{company_name}}?|Should I be talking to someone else at {{company_name}}?}

{{sender_signature}}
```

### LinkedIn · APPROVED 2026-12-02

**Connection request:** empty, no note. Day 1 to 2 after Email 1.

**DM 1** (1 to 2 days after accept; dynamic by cell, no spintax)

| Cell | DM 1 |
|---|---|
| A. Lending | {{first_name}}, with the new round, any plans to grow the loan book in the next few months? |
| B. Savings | {{first_name}}, with the new round, is the focus more on new savers or on getting existing ones to save more? |
| C. Investment | {{first_name}}, with the new round, is the focus more on new users or new investment products? |

**DM 2** (3 to 5 days after DM 1; static, all cells)

```
Asking because that usually means more money moving in and out.

{All local transaction fees on Paystack are capped at NGN 2,000, and Paystack only makes money when you do.|All local transaction fees on Paystack are capped at NGN 2,000.}

{Happy to share how it would fit {{company_name}}, if useful.|Glad to walk through it for {{company_name}} if that helps.}
```

No DM 3. A reply on either channel pauses the other (gtm-system.md step 8).

### Sample: Email 1 as a prospect receives it

Cell B (savings), round announced this month, type known, amount not disclosed. Variables left as tags; the data tool fills them per lead.

> **Subject:** payments at {{company_name}}
>
> {{first_name}},
>
> {{company_name}} announced its {{round_type}} this month.
>
> Probably the push now is more savers, and with them a lot more deposits coming in.
>
> On Paystack, Dedicated Virtual Accounts cost 1% per transaction, capped at NGN 300, so the fee stops growing as deposits get bigger.
>
> How are deposits coming in today?
>
> {{sender_signature}}

### Before launch

- Fill sender identity in facts.md (`{{sender_signature}}`).
- Optional: approve PiggyVest and Renmoney in facts.md to add a matched social-proof line (cells B and A).
- Run `/campaign-qa` and `/inbox-placement-test`, then owner approves the send (CLAUDE.md: ask before sending).
- Final manual read against copy-iron-laws.md.

