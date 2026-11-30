# OpenMal — Go-to-Market

**Product:** OpenMal  
**Date:** 30 November 2026  
**Status:** Working baseline  
**Related:** `OpenMal_Brand.md`, `OpenMal_GCC_EInvoice_Combination.md`, `UAE_Open_Finance_Product_Strategy_and_Specs.md`, `UAE_Open_Finance_Application_Architecture.docx`, Canadian Open Finance executive / architecture briefs

---

## 1. Decision

**Do not pure-copy Plaid’s go-to-market as day one.**

| Layer | What we copy / build |
|---|---|
| **Architecture** | Plaid-like: consent spine, Hub adapters, canonical data, Link UX, developer API |
| **Go-to-market** | Wedge application **or** bank Assure — not “sell pipes to every fintech” first |
| **Expansion** | Productize the same core as **OpenMal API + Link** once the wedge has proof |

**Rule:** GTM = application or Assure wedge · Architecture = platform · Monetize the wedge first, pipes second (unless a bank pays for Assure/Connect up front).

---

## 2. Why not Plaid-first

Plaid’s horizontal model needs dense fintech demand, years of institution coverage, and long developer sales cycles. In UAE Open Finance (and early Canada CDB):

- Buyer density for a generic “link bank” API is still forming  
- Institution coverage is Hub-/FDX-mediated — not a scrape graph you can brute-force  
- TPP licensing, directory, and Hub access add fixed cost before API revenue  
- Selling infrastructure without a reference journey is slow and abstract  

**Conclusion:** Copy Plaid’s *platform shape*, not its *land-with-API* motion — until a wedge creates pull.

---

## 3. GTM thesis

**OpenMal enters through a sharp paid problem, ships on a shared open-finance core, then opens the platform.**

```
  Wedge revenue + proof          Shared OpenMal core           Platform SKU
  (app or Assure)     ──builds──► (consent, Hub/FDX, data) ──exposes──► API + Link + SDKs
```

Two valid entry doors (pick **one** primary per market):

| Door | Buyer | OpenMal offer | Best when… |
|---|---|---|---|
| **A — Fintech / lender wedge app** | Lenders, onboarding, SME finance teams | **OpenMal Verify** (and thin vertical UX) | UAE TPP path is clear; lenders feel KYC/income friction |
| **B — Bank / LFI Assure** | CIO/CISO/compliance / open-finance program | Readiness + conformance + consent/Connect enablement | Canada CDB timing; or UAE LFI Hub obligations create budget |

Secondary door can follow after the primary lands reference customers.

---

## 4. Primary wedge definitions

### 4.1 Door A — OpenMal Verify (recommended UAE app wedge)

**Job to be done:** Prove account ownership, balances, and cash-flow / income signals without documents and screen scraping.

**Buyer:** Digital lenders, BNPL, neobanks, large onboarding teams, B2B finance platforms.  
**User:** Consumer or SME authorizing bank sharing via regulated consent.  
**Must-win journey:** Consent → authorize at LFI → accounts/balances/transactions → verified result → revoke/deny works.

**Packaging (v1):**
- Hosted Verify flow (OpenMal-branded or white-label)  
- Result API / webhook to the lender’s LOS  
- Sandbox + evidence pack for credit/risk review  

**Not in v1:** Full Plaid-style infinite institution UX catalog; multi-vertical consumer super-app; unauthorized payment initiation.

**Success metrics (design partner):**
- Time-to-verified account / income vs manual docs  
- Consent completion rate (separate UX abandon from technical fail)  
- Revocation correctly blocks subsequent access  
- Sales cycle and willingness to pay for Verify (not “platform access”)

### 4.2 Door B — OpenMal Assure (recommended Canada / bank wedge)

**Job to be done:** Prove the institution can complete consent → data → revocation with evidence against the governing profile.

**Buyer:** Mid-tier banks / credit unions as design partners; major banks for independent conformance.  
**Offer:** Paid readiness assessment → pilot → Assure subscription; expand Trust / Consent / Connect.  
**Alignment:** Matches Canadian executive strategy (Assure → Trust/Consent → Connect; read-only first).

**Success metrics:**
- Control catalog coverage vs applicable rules/profile  
- Journey tests green (positive + revoke-deny)  
- Design-partner pilot signed with acceptance criteria  
- Path to recurring Assure / enablement revenue  

---

## 5. What we deliberately do *not* lead with

- Pure horizontal “OpenMal API for all developers” with no hero use case  
- Consumer budgeting / money super-app as the company identity  
- Screen scraping or password vaulting  
- Canada payment initiation in year-one economics  
- Claiming to replace Nebras Hub, AlTareq, Symcor, or FDX  

---

## 6. Market sequencing

| Phase | UAE | Canada |
|---|---|---|
| **Land** | Door A: Verify on Hub Standards (AIS) | Door B: Assure + readiness |
| **Expand** | CoP + selective PIS where licensed buyers need pay | Trust / Consent modules; Connect where asked |
| **Platformize** | OpenMal Link + public API for other fintechs | Recipient/sandbox tooling; avoid unapproved regulated services |
| **Multi-market** | Same canonical core; UAE Hub adapter | FDX + CDB adapter |

Keep **one hero narrative per geography** so sales and product don’t fork into “we’re Plaid and a bank vendor and five apps.”

---

## 7. Ideal customer profile (ICP)

### UAE — Verify
- Licensed or license-path lenders / finance platforms with digital onboarding  
- High manual document cost or fraud on account proof  
- Can integrate a webhook/API into existing LOS within a pilot  
- Willing to be a **named design partner** (case study + sandbox data rules)

### Canada — Assure
- Mid-market bank or credit union with an open-banking program owner  
- Or major bank needing **vendor-neutral** conformance evidence beside an incumbent exchange  
- Procurement can buy software / assessment without requiring OpenMal to be the national network  

### Explicit non-ICP (early)
- “We want Plaid tomorrow for 200 apps” with no budget owner  
- Speculative consumer social/finance apps with no compliance path  
- Institutions seeking a full Hub replacement  

---

## 8. Offer ladder & packaging

| Stage | Offer | Commercial shape (illustrative) |
|---|---|---|
| 0 | Discovery workshop | Paid or heavily scoped free → SOW |
| 1 | Wedge pilot (Verify **or** Assure) | Fixed pilot fee + success criteria |
| 2 | Production wedge | Annual + usage (Verify) or subscription (Assure) |
| 3 | OpenMal Platform | API/Link seats, sandbox, SLA, support |
| 4 | Modules | Consent ops, Observe, LFI Connect adapters, CoP/Pay (where authorized) |

**Pricing principle:** Price the **outcome** (verified applicant / readiness evidence), not mandated consumer data access. Per-call or consent fees in regulated regimes need counsel review before launch.

Illustrative economics belong in Canadian architecture commercial section; treat any AED/CAD numbers as hypotheses until design-partner validated.

---

## 9. Sales motion

1. **Hypothesis interviews** — 10–15 qualified buyers (lenders **or** bank program leads).  
2. **Design partners** — 2–3 signed pilot intentions with acceptance tests.  
3. **Pilot** — 4–8 weeks; Assure assessment or Verify integrated journey.  
4. **Case study + security pack** — unlock wider pipeline.  
5. **Platform SKU** — only after one wedge is live and repeatable.  

**Channels:** Direct founder/enterprise sales first; later core-banking SIs, Hub/ecosystem partners — partner *with* exchanges/Hubs, don’t position every deal as displacement.

**Buyers to land:**
- Verify: Head of Credit / Digital Onboarding / Fraud  
- Assure: CIO/CTO, CISO, Compliance, Open Banking program lead  

---

## 10. Product ↔ GTM dependency (build order)

Must exist for **either** door:

1. Pinned Nebras (UAE) / FDX profile (CA) contracts  
2. Consent lifecycle + fail-closed resource checks  
3. Canonical Account / Balance / Transaction (+ provenance)  
4. Observe: funnel, latency, revoke propagation (no raw payloads in logs)  
5. Assure: journey tests + evidence export  

**UAE Verify adds:** Standards client, PAR/token, Link/consent UX, Verify result API.  
**CA Assure adds:** Control catalog, sandbox bank/fintech, registry adapter mock → real pilot systems.

Do **not** staff five vertical apps before the core is stable.

---

## 11. Positioning & messaging

**Category:** Open finance connectivity platform — entered through Verify / Assure.  

**One-liners:**
- *OpenMal — Consent-first bank connectivity.*  
- *Verify applicants on open-finance rails — or prove your bank is ready for them.*  

**Competitive frame:**
- vs **Plaid/Tink/TrueLayer-style:** Same endgame API; we land with a paid journey and Hub/FDX-native architecture, not scrape legacy.  
- vs **Symcor / Hub vendors:** Complementary Assure and bank-controlled modules; not “rip out the network.”  
- vs **Vertical fintech only:** We keep a platform core so we don’t trap value in one app forever.  

---

## 12. 90-day GTM plan

| Days | Focus |
|---|---|
| **1–30** | Lock primary door per market; ICP list; legal role clarity (TPP vs software vs managed); competitor demos; pin specs |
| **31–60** | Design-partner outreach; wedge MVP scope frozen; sandbox journey; security one-pager |
| **61–90** | Run pilot demo (Verify **or** Assure) with positive + revoke-deny evidence; pilot commercial terms; decide Platform SKU timing |

**Exit criteria for “Platform GTM unlocked”:**
- ≥1 paying or firmly contracted design partner on the wedge  
- Repeatable deploy/runbook  
- Evidence pack sales teams can reuse  
- No dependency on unauthorized payments or scrape  

---

## 13. Risks & gates

| Risk | Gate / mitigation |
|---|---|
| Falling back into Plaid-first vanity API | No public Platform launch until wedge proof |
| Becoming “just an app” | Architecture reviews enforce shared OpenMal core + API roadmap date |
| Licensing delay (TPP) | Prefer Assure/software posture where needed; counsel gate before production TPP claims |
| Canada payments distraction | Keep CA year-one read-only / Assure |
| Hub coverage gaps | Sell only live institutions; no scrape fallback |
| Over-claiming certification | Assure ≠ official accreditation; legal review of claims |

---

## 14. Recommendation (summary)

1. **UAE:** Lead with **OpenMal Verify** (app/outcome GTM on Hub AIS).  
2. **Canada:** Lead with **OpenMal Assure** (bank readiness GTM).  
3. **Everywhere:** Build **one OpenMal platform core**; expose **API + Link** as expansion, not the cold start.  
4. **Do not** staff a consumer super-app or pure horizontal developer platform as the opening move.

---

## 15. Changelog

| Version | Date | Notes |
|---|---|---|
| 1.0 | 2026-11-30 | Initial GTM: wedge-first vs Plaid-first; UAE Verify / CA Assure sequencing. |
