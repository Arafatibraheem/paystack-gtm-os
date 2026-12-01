# Campaign strategy: Paystack

Built with `/campaign-strategy` on 2026-12-01. Inputs: [CLAUDE.md](../../CLAUDE.md), [icp.md](../../context/icp/icp.md), [personas.md](../../context/icp/personas.md), [signal-matrix.md](../../context/icp/signal-matrix.md), [context/positioning/](../../context/positioning/), [messaging.md](../../context/messaging/messaging.md), [case-studies.md](../../context/docs/case-studies.md), [research/](../../context/docs/research/), [workflow-anatomy.md](../../knowledge-base/playbooks/workflow-anatomy.md). No meeting notes exist yet.

No new web research was run: paystack.com blocks automated fetch, and the research files already hold everything the site could be read for. **INFERRED** = a judgement, not in research. Volumes are bands, not counts: no idea has been run in Clay yet, so every volume is INFERRED unless it cites a figure from the context files. Replace with real counts after one Clay search per idea.

**Target audience (given):** businesses collecting money in Nigeria, Ghana, Kenya, South Africa and Côte d'Ivoire, led by Nigerian fintechs and Nigerian enterprises (icp.md).
**Core value proposition:** get paid by anyone, easily, with pricing that "only makes money when you do" (messaging.md).
**Key differentiators:** capped local fees in Nigeria, developer speed, Shopify / WooCommerce / Xero integrations, Stripe ownership, licences in five markets (positioning.md). The combination as a differentiator is INFERRED.

---

## Customer discovery analysis

| Company | Industry | Size | Key metric | Problem solved |
|---|---|---|---|---|
| PiggyVest | Savings fintech, NG | "Over 2 Million Nigerians" (title) | Not found | Card cost on deposits |
| Renmoney | Lending fintech, NG | Not found | "significant rise in loan collections" (paraphrase) | Collections, onboarding |
| MTN | Telecoms, NG | Enterprise | Not found | Payment failures, few options (paraphrase) |
| Reliance HMO | Health insurance, NG | Not found | Not found | Selling subscriptions (paraphrase) |
| Mouka | Manufacturing, NG (INFERRED) | Not found | Not found | Time on payments (title) |
| Chowdeck | Food delivery, 5 countries | Not found | "1b in sales across 5 countries" (title) | Not found |
| Moove | Mobility financing | Not found | Not found | Not found |
| Granadilla Swim | E-commerce, ZA | Small (INFERRED) | Not found | Selling globally (title) |
| Shutabug | Creator | Individual | Not found | Selling art online (title) |

Source for all rows: [case-studies.md](../../context/docs/case-studies.md).

**Patterns:**
- Industries: fintech (savings, lending) and Nigerian consumer-facing enterprises dominate; e-commerce and creators appear at the small end.
- Sizes: from one creator to MTN. No size threshold in research.
- Roles that bought: CTO, IT Manager, Chief Risk Officer, co-founder, Chief Transformation Officer.
- Problems: collecting money at scale (deposits, repayments, subscriptions), payment failures, cost per transaction.

**Targeting challenge:** the named customers have one thing in common: they collect money from many consumers repeatedly (deposits, repayments, premiums, orders). That cuts across industries. Recurring collection at scale is a sharper filter than industry alone (INFERRED). Ideas 9 and 16 test it.

**Best lookalike seeds:** PiggyVest, Renmoney (fintech); MTN, Reliance HMO, Mouka (enterprise). Copy may only name them once they are in `context/messaging/facts.md` (not created yet).

---

## Ranking method

Each idea is scored 1 (weak) to 3 (strong) on the two factors you asked for:
- **Signal strength:** how strongly the signal says "needs payments now".
- **Data ease:** how reliably and cheaply Clay can detect it with no manual research.

Ranked by the total score (highest first), then by Tier. Where the idea maps to a signal in signal-matrix.md, its scores come from there. All other scores are INFERRED.

**Volume bands (definitions):** Low = under 20 companies a month; Medium = 20 to 100; High = over 100. Which band an idea falls in is INFERRED unless a source is given.

**Difficulty:** Easy = one Clay source and standard enrichments; Medium = a custom scrape or AI classification; Hard = several stacked sources, manual checks or no clean source.

---

## Ranked ideas

| Rank | Campaign | Level | Mother intent | Segment / persona | Signal and data source | Angle | Volume / month | Difficulty | Signal | Data | Total | Tier |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Recently funded NG fintechs (W1) | Focused | Companies fundraising | 1. NG fintechs / Founder, CTO fallback | Round announced in last 90 days: Crunchbase via Clay "Find Organization"; Big Deal and Condia trackers | Repayments, deposits or two-way money flows as the new money goes to work, routed by business model | Low: 110 deals over $100k across NG, EG, KE, ZA in H1 2026, all sectors (market.md); NG lending / savings / investment share unknown | Easy | 3 | 3 | 6 | 1: spec already drafted, cheap data |
| 2 | New African Shopify / Woo stores (W2) | Focused | Companies using specific software | 4. Shopify / Woo merchants / Founder | Shopify or WooCommerce first detected recently on a .ng, .com.gh, .co.ke, .co.za or .ci domain: BuiltWith via Clay. Paystack-on-site used only to suppress | Free Shopify app and Woo preferred partner; pay only per transaction | High (INFERRED: highest volume of all ideas; not counted) | Easy | 2 | 3 | 5 | 1: highest volume, one source |
| 3 | Global brands hiring for an African launch (W3) | Niche | Hiring specific roles | 6. International entrants / Economic buyer | Non-African HQ posting a country manager, GM or launch role in NG, GH, KE, ZA or CI: LinkedIn Jobs via Clay "Find Jobs"; Stripe on site via BuiltWith as context | One integration across five live markets, local licences, Stripe-owned | Low (INFERRED) | Medium | 3 | 2 | 5 | 1: strongest story, Paystack has a page for this buyer |
| 4 | Funded startups beyond fintech | Focused | Companies fundraising | 4 and 6. Marketplaces, SaaS, e-commerce in the five live markets / Founder | Same as idea 1 with the industry filter removed and countries widened | Get paid from day one in your market; Chowdeck's multi-country story (title only) | Low to Medium (INFERRED; same 110-deal base, wider filter) | Easy | 2 | 3 | 5 | 2: same build as W1, weaker product fit |
| 5 | New Lagos betting licensees (W4) | Niche | Niche-specific play (licensing event) | 3. NG betting / CTO | Newly listed on lslga.org licensed operators register (70+ entities as of Sep 2025, signal-matrix.md): Clay HTTP, monthly diff | Bulk payouts through the Transfers API for a newly licensed operator | Low: a few a month at most (INFERRED from a 70+ register) | Easy | 2 | 2 | 4 | 2: clear event, but no named betting customer |
| 6 | Fintech lookalikes (Lookalike) | Focused | Lookalike of customers | 1. NG fintechs / Founder | Companies like PiggyVest and Renmoney: Clay lookalike or "Find Companies" by industry + Nigeria | What capped fees and Direct Debit did for fintechs like them | Medium as a one-off base list, then low refresh (INFERRED) | Easy | 1 | 3 | 4 | 2: data easy, no timing |
| 7 | Creative ideas: three payment use cases | Broad | Niche-specific play | 1, 2, 4 base list / Founder or CTO | No trigger. Claygent reads the prospect's site and picks which Paystack products fit (Direct Debit, Subscriptions, Transfers, Terminal, Split Payments) | "I had an idea for {{company_name}}": three specific Paystack use cases from their own site | High (base list, INFERRED) | Medium | 1 | 3 | 4 | 2: no signal, but fast and works on any list |
| 8 | Enterprise lookalikes | Focused | Lookalike of customers | 2. NG enterprises / Chief Transformation Officer, CTO | Companies like MTN, Reliance HMO, Mouka: Clay "Find Companies", Nigeria, consumer-facing, by industry | Fewer payment failures and more options, as MTN credited (paraphrase) | Medium one-off (INFERRED) | Easy | 1 | 3 | 4 | 2: fills segment 2's missing timing signal |
| 9 | Subscription launches | Focused | New product launches | 1, 2, 4 / CTO | Pricing page newly shows plans ("per month", "subscribe"): Claygent scrape, monthly re-check | Subscriptions and recurring charges, as Reliance HMO used for health plans (paraphrase) | Low (INFERRED) | Medium | 2 | 2 | 4 | 2: real need, scrape needs testing |
| 10 | Payments engineering hires | Focused | Hiring specific roles | 1, 2, 3 / CTO | Job posts for "payments", "payment integration", "fintech backend": Clay "Find Jobs"; local boards via Apify | A ready payments API so the new hire builds the product, not the plumbing | Low to Medium (INFERRED; NG job coverage unconfirmed) | Medium | 2 | 2 | 4 | 2: Nigerian job data coverage unknown |
| 11 | New technical leader at a fintech (New Hire) | Focused | New leadership (past 90/180 days) | 1. NG fintechs / new CTO, Head of Engineering, Head of Payments | Started role in last 90 days: Clay "Find People", title + start date | A quick win in the first 90 days: integration speed ("Start accepting payments in just 30 minutes", unverified) | Low (INFERRED) | Easy | 2 | 2 | 4 | 2: data easy; signal-matrix.md parked this (X1) pending sales check |
| 12 | Paystack alumni founders | Niche | Alumni network (new intent, flagged: closest catalog fit is Champion/user migration) | 1, 4, 6 / Founder | Founder or CTO whose past company is Paystack: Clay "Find People", past company filter | Built by people who know Paystack; Chowdeck was founded by an ex-Paystack engineer (customers.md) | Low (INFERRED) | Easy | 2 | 2 | 4 | 2: warm angle, small list, sensitive after Nov 2025 leadership news |
| 13 | Golden ICP: funded fintech hiring payments engineers | Niche | Companies fundraising + Hiring specific roles | 1. NG fintechs / CTO | Idea 1 AND idea 10 both true | They raised and are building payments in-house now: a ready API instead | Very low (INFERRED: a few a quarter) | Medium | 3 | 1 | 4 | 3: strongest fit, too little volume alone; run as a W1 v2 router |
| 14 | Shopify / Woo agencies (Creative non-ICP) | Focused | Niche-specific play (partner channel) | Non-ICP: web agencies and developers building stores in the five markets / Agency founder | Agencies listing Shopify or WooCommerce services: Shopify Partner directory, Google Maps "web design" + country, agency sites via Claygent | Refer or install Paystack for every client store; one partner reaches many merchants | Medium as a one-off list (INFERRED) | Medium | 1 | 2 | 3 | 2: untouched audience; Paystack partner terms not in research |
| 15 | New physical locations (test) | Focused | Niche-specific play (physical world) | 2, 5 / Economic buyer | Location count up in last 90 days: Google Places API via Clay HTTP | Virtual Terminal takes in-person payments with no hardware, in five markets | Low to Medium (INFERRED) | Medium | 2 | 1 | 3 | 3: fit INFERRED; test on 20 accounts first |
| 16 | Payout-heavy platforms | Focused | Website content mentions | 1, 3, 4: marketplaces, gig, delivery, lenders / CTO | Site or app copy mentions "withdraw", "payout", "earnings", "riders", "vendors": Claygent scrape | Single and bulk payouts through the Transfers API | Medium base list (INFERRED) | Medium | 2 | 1 | 3 | 3: keyword scrape noisy; payout pricing Not found |
| 17 | Flutterwave users expanding | Niche | Competitor customers | 1, 4, 6 / Founder | Flutterwave or Rave on site (about 1,275 live sites, signal-matrix.md) AND funding or market-entry signal | Paystack for the markets where they grow; never argue price | Low (INFERRED after the second signal) | Medium | 1 | 2 | 3 | 3: price story conflicts; compound only |
| 18 | Accountants and Xero partners (Creative non-ICP) | Focused | Niche-specific play (partner channel) | Non-ICP: accounting firms serving SMBs in NG, KE, ZA / Partner | Firms listed as Xero partners or advisors: Xero advisor directory via Claygent; Google Maps "accountants" | Paystack's Xero integration for reconciliation ahead of e-invoicing (NG) and eTIMS (KE); link INFERRED | Medium one-off (INFERRED) | Medium | 1 | 2 | 3 | 3: partner model and Xero directory access unconfirmed |
| 19 | NG medium taxpayers before e-invoicing | Focused | Regulatory changes | 2. NG enterprises / Chief Risk Officer, finance | Employee-count proxy for ₦1bn to ₦5bn turnover: Clay "Enrich Company" | Reporting "for accounting, reconciliation, and audits" before Jan to Mar 2027 enforcement | Medium one-off (INFERRED) | Hard | 1 | 1 | 2 | 3: no taxpayer list, link INFERRED, window ends Mar 2027 |

Required types: Creative Ideas = 7; New Hire = 11; Lookalike = 6 and 8; Creative (non-ICP) = 14 and 18. Creative stretch: 12, 13, 16.

---

## Campaign overviews (for copy handoff)

No copy here. Angles become copy only through `/build-workflow-spec` then `/campaign-copy`. Product facts come from company.md; customer names may appear only after they are added to `facts.md`.

1. **Recently funded NG fintechs.** Hook: the round as an observation. Routed by business model (lending, savings, investment). Full structure in [W1/workflow-spec.md](W1/workflow-spec.md). CTA: one question about how they collect today.
2. **New African Shopify / Woo stores.** Hook: their new store and its country. Personalisation: platform, country, product category from the site. Proof: Granadilla Swim (title only). CTA: install the free app. Differs from 7: one product, one trigger. Note: "no Paystack detected" is a suppression, not a signal, because absence of a tool is not reliably detectable.
3. **Global brands hiring for an African launch.** Hook: the job post and the country. Personalisation: role title, country, whether Stripe is on their site (context only). CTA: ask who owns payments for the launch.
4. **Funded startups beyond fintech.** Same build as 1 with wider filters. Personalisation: what they sell (Claygent) to pick Checkout, Subscriptions or Split Payments.
5. **New Lagos betting licensees.** Hook: the new licence. Angle: payouts at scale through Transfers. Do not mention the 5% withholding tax as Paystack's job (not in research). Validate with sales first: no betting customer in research.
6. **Fintech lookalikes.** Hook: the peer ("teams like PiggyVest's", once in facts.md). Angle by model, same as W1 cells. No timing claim.
7. **Creative ideas.** Claygent output: three use cases, each tied to one named Paystack product and a page on their site. Hard rule: only products in company.md. CTA: "would any of these be useful?"
8. **Enterprise lookalikes.** Hook: the peer brand. Angle: fewer failures, more payment options (MTN, paraphrase until verified). Persona: transformation or technology lead.
9. **Subscription launches.** Hook: their new plans. Angle: recurring charges and Direct Debit. Variable: plan names from their pricing page.
10. **Payments engineering hires.** Hook: the open role. Angle: the hire's time goes on product. Variable: job title and posting date.
11. **New technical leader.** Hook: congratulations plus their previous company. Angle: a fast first win. Do not imply a problem they inherited.
12. **Paystack alumni founders.** Hook: their Paystack background. Keep it factual and avoid any reference to the 2025 leadership change.
13. **Golden ICP.** What a rep would send after 10 minutes: the round, the open payments role, and one sentence on the product that fits their model.
14. **Shopify / Woo agencies.** Hook: their client list or portfolio stores in target countries. Ask: would their clients benefit from Paystack at checkout. Needs a Paystack partner or referral offer (Not found in research; ask Paystack).
15. **New physical locations.** Hook: the new branch. Angle: Virtual Terminal, no hardware. Test on 20 accounts before scaling.
16. **Payout-heavy platforms.** Hook: the payout language on their site. Angle: Transfers API. Do not quote payout fees (Not found).
17. **Flutterwave users expanding.** Hook: the expansion signal, never the competitor. Angle: Paystack in the markets they are entering.
18. **Accountants and Xero partners.** Hook: their SMB clients. Angle: Xero integration for reconciliation. Regulation link INFERRED: do not promise compliance.
19. **NG medium taxpayers.** Hook: e-invoicing enforcement dates (verify against NRS first; dates come from press). Angle: audit-ready reporting.

---

## No-AI campaigns

**Nigerian schools: education pricing**
- Why it works without AI: the offer is the message. Nigerian educational institutions get cards at 0.7% capped at N1,500 and a flat NGN 300 on other methods (company.md).
- List: Nigerian schools and universities from Google Maps by category and state. Persona: Not found in research (bursar or ICT lead, INFERRED).
- Structure: one line on the education rate, one question about how fees are collected now. Tier 3: no timing signal (X2 killed in signal-matrix.md).

**Shopify stores: free app, pay per transaction**
- Why it works: a tight list (idea 2) plus a plain offer needs no research. "Paystack only makes money when you do."
- Structure: store name, the app, one-line CTA.

---

## Front-end offer suggestions

All three need Paystack's sign-off: none is a confirmed Paystack offer in research.

1. **Fee check:** for a prospect who shares last month's volume, show what it would cost at Paystack's published capped rates (company.md). They see the number before any call. Best for ideas 1, 6, 8.
2. **Checkout payment-method audit:** list which methods their checkout accepts today (visible on their site) against what Paystack supports in their country (cards, transfer, Direct Debit, mobile money, M-PESA, EFT, Apple Pay). Best for ideas 2, 4, 8.
3. **Self-serve start:** sign up and test-integrate in a sandbox with no setup fee ("Start accepting payments in just 30 minutes", unverified). The quick win happens inside the trial. Best for ideas 2, 10, 11.

---

## Next step

Ideas 1 to 3 are Tier 1. Idea 1 (W1) already has a draft spec awaiting approval, so finish it first. Then run `/build-workflow-spec` on idea 2. Before any copy, create `context/messaging/facts.md`.
