# OpenMal × GCC E-Invoice — Combination Strategy

**Product:** OpenMal (+ GCC e-invoice stack, e.g. ZATCA / UAE e-invoicing rails)  
**Date:** 30 November 2026  
**Status:** Working baseline  
**Related:** `OpenMal_Go_To_Market.md`, `OpenMal_Brand.md`, zero-zatca / GCC e-invoice initiative

---

## 1. Decision

**Combine them as one GCC B2B wedge: “Invoice truth + bank truth.”**  
Do **not** merge into a single undifferentiated mega-app. Keep two regulated rails with a shared commercial story and a shared OpenMal-style platform core.

| Rail | What it proves | Typical GCC anchor |
|---|---|---|
| **E-invoice** | Fiscal / commercial document truth (VAT, invoice lifecycle, buyer–seller) | KSA ZATCA Fatoora; UAE FTA e-invoicing; other GCC mandates as they land |
| **Open finance (OpenMal)** | Money / account truth (balances, transactions, pay, CoP) | UAE Open Finance Hub; later CA/US FDX adapters |

**Combined job:** Underwrite, collect, reconcile, and finance SMEs using **cleared invoices + consented bank data + (optional) account-to-account pay**.

---

## 2. Why they fit together

| Pain today | E-invoice alone | Open finance alone | Together |
|---|---|---|---|
| SME lending / BNPL | Revenue signals from invoices | Cash/balance/txn signals | Stronger affordability + fraud checks |
| AR collection | Know what is owed | Can move money / verify payee | **Pay this invoice** from linked account |
| Reconciliation | Invoice status | Bank txn history | Auto-match invoice ↔ settlement |
| Onboarding merchants | Tax registration / e-invoice readiness | Account ownership (Verify) | Faster compliant merchant activation |
| Working capital | Invoice finance eligibility | Real-time liquidity | Invoice + bank dual underwriting |

GCC governments are digitizing **tax documents** and **bank data access** on parallel tracks. OpenMal + e-invoice is the private-layer glue SMEs and lenders actually buy.

---

## 3. Combined product shape (recommended)

### Keep two engines, one GTM story

```
                 ┌─────────────────────────┐
                 │   OpenMal GCC Platform  │
                 │  identity · consent ·   │
                 │  canonical data · obs.  │
                 └───────────┬─────────────┘
              ┌──────────────┼──────────────┐
              ▼                             ▼
     Open Finance adapter              E-invoice adapter
     (UAE Hub / Standards)           (ZATCA · UAE e-inv · …)
              │                             │
              └──────────────┬──────────────┘
                             ▼
              Wedge apps (GTM) — not the core brand dilution
         Verify+ · Collect · Reconcile · Invoice Finance pack
```

- **OpenMal** = consent-first bank connectivity (+ later multi-market)  
- **E-invoice initiative** = clearance / compliance / invoice lifecycle (your ZATCA-class stack)  
- **Wedge apps** = what you sell first (same rule as OpenMal GTM: outcome first, pipes second)

### Naming options
- Keep brands separate in docs: **OpenMal** + **{E-invoice product name}**, umbrella “GCC Digital Trade Rails”  
- Or package SKUs: **OpenMal Verify+**, **OpenMal Collect**, **OpenMal Reconcile** that explicitly require both rails  

---

## 4. Combined wedge SKUs (GTM)

Align with OpenMal’s “wedge first” rule — pick **one** hero for GCC B2B:

### SKU-1 — **Verify+** (best cold start with lenders) ⭐ recommended join wedge
**Buyer:** Lenders, invoice financiers, BNPL, trade finance.  
**Flow:** Applicant consents bank AIS **and** connects / shares e-invoice history (or seller VAT + cleared invoices).  
**Output:** Account verified + revenue/invoice metrics + risk pack via API/webhook.  
**Why first:** Same buyer as OpenMal Verify; e-invoice is an additive data moat Plaid-like bank-only players don’t have in GCC.

### SKU-2 — **Collect** (pay the invoice)
**Buyer:** SMEs, billers, ERPs, PSPs.  
**Flow:** E-invoice due → CoP on creditor → Open Finance payment initiation / pay link → reconcile.  
**Deps:** UAE PIS + CoP licensing path; e-invoice status webhooks.  
**Timing:** After Verify+; payments are heavier regulated.

### SKU-3 — **Reconcile**
**Buyer:** SME finance teams, accountants, ERPs.  
**Flow:** Match cleared invoices to bank transactions; exception queue.  
**Why:** Sticky workflow SaaS; feeds Collect and Finance.

### SKU-4 — **Invoice Finance pack** (platform for financiers)
**Buyer:** Banks / fintech lenders.  
**Flow:** Eligible invoices + debtor checks + seller bank health → decision support (not full credit replacement).  
**Why:** Highest willingness to pay; needs Verify+ credibility first.

**Canada note:** Keep Canada on Assure / read-only open banking; use GCC for the e-invoice × payments story. Don’t force ZATCA into Canadian GTM.

---

## 5. Architecture join points

| Concern | How to combine cleanly |
|---|---|
| **Identity** | One merchant/SME organization object; separate credentials for Hub TPP vs e-invoice CSP/ERP roles |
| **Consent** | Bank consent ≠ tax authority authorization — dual status machines, dual revoke |
| **Canonical data** | `Party`, `Invoice`, `InvoiceLine`, `Account`, `Balance`, `Transaction`, `Payment`, `Match` |
| **Matching** | Deterministic rules: amount + VAT ID + date window + reference; ML later |
| **Security** | No mixing ZATCA secrets with Hub mTLS material; tenant isolation per rail |
| **Observe** | One evidence story: “invoice cleared + bank paid + consent valid” for audits |
| **Codegen** | Keep zero-zatca (or GCC e-invoice) domains separate from OpenMal Hub adapters; share only canonical/events |

**Non-goal:** One OpenAPI that pretends Hub Standards and ZATCA are the same protocol.

---

## 6. Go-to-market combination

### Narrative
> “GCC SMEs already must e-invoice. Lenders and platforms still can’t see money movement cleanly. OpenMal joins **invoice rails** and **bank rails** so you can verify, collect, and finance with evidence.”

### Sequencing (GCC)

| Phase | Focus |
|---|---|
| **1** | Ship **Verify+** for one lender design partner (AIS + e-invoice history) |
| **2** | Add **Reconcile** for the same cohort (sticky ops) |
| **3** | **Collect** where PIS/CoP live (UAE first) |
| **4** | Open **OpenMal API** + e-invoice APIs as platform SKUs to ERPs/fintechs |
| **Parallel** | Canada stays Assure-first (no e-invoice dependency) |

### ICP (combined)
- Invoice financiers / digital lenders active in KSA or UAE  
- ERPs / SME platforms needing “connect bank + stay e-invoice compliant”  
- PSPs wanting invoice-linked A2A  
- Not: pure consumer budgeting apps  

### Competitive angle
- Bank aggregators: weak on fiscal invoice truth  
- E-invoice CSPs / ERPs: weak on consented bank connectivity + pay  
- **OpenMal × e-invoice:** only credible if both rails are real — your ZATCA-class build + Open Finance Hub adapters

---

## 7. What to reuse from existing OpenMal docs

| OpenMal decision | Applies to combo how |
|---|---|
| Wedge first, Plaid API second | Verify+ is the combined wedge |
| Architecture = platform | Shared core; separate adapters |
| UAE Verify / CA Assure split | GCC combo lives under UAE/KSA motion; CA unchanged |
| Consent fail-closed | Bank revoke must not be confused with e-invoice credential expiry |
| No scrape | Same — Hub + official e-invoice APIs only |

---

## 8. Risks & gates

| Risk | Mitigation |
|---|---|
| Scope explosion (tax + open finance + payments + ERP) | One SKU (Verify+) until paid reference |
| Licensing spaghetti (TPP + e-invoice CSP + payment) | Legal map per country before production claims |
| KSA vs UAE mandate timing mismatch | Country adapters; feature-flag Collect per market |
| Selling “compliance” only | Always attach a money outcome (verify / collect / finance) |
| Brand muddle | OpenMal = bank connectivity; e-invoice product named; combo SKUs explicit |

**Go gate for combo GTM:** one design partner who buys Verify+ with both data sources in the acceptance test.

---

## 9. Recommendation (summary)

1. **Combine commercially** around SME / lender outcomes: Verify+ → Reconcile → Collect → Finance.  
2. **Separate technically** Open Finance adapters vs e-invoice engines; join at canonical data + org identity + evidence.  
3. **Lead GCC GTM with Verify+** (invoice + bank), not a horizontal dual API launch.  
4. **Keep Canada Assure** independent of e-invoice.  
5. Use your **ZATCA / e-invoice initiative** as the fiscal rail OpenMal competitors in the region lack.

---

## 10. Changelog

| Version | Date | Notes |
|---|---|---|
| 1.0 | 2026-11-30 | Initial combo strategy: OpenMal × GCC e-invoice wedges and architecture join. |
