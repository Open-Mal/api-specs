# OpenMal — App Boundaries (What We Are / Are Not Building)

**Date:** 30 November 2026  
**Status:** Clarification baseline  
**Related:** `OpenMal_ICP_and_Journeys.md`, `OpenMal_Go_To_Market.md`

---

## 1. Direct answer

**There is no “OpenMal consumer finance app” in the current plan.**

What exists instead:

| Surface | What it is | Who opens it | v1? |
|---|---|---|---|
| **nrahal.com** | Advisory website / offer ladder | Bank / LFI buyers | Yes (cash) |
| **OpenMal Verify** | **Embedded** link + consent + result — not a consumer destination app | Applicant, inside a **lender’s** flow | Yes (product wedge) |
| **OpenMal Assure** | Bank readiness / evidence workbench | Bank program teams | Later product; advice first |
| **OpenMal API / Link** | Developer platform | Fintech engineers | After wedge proof |
| **Consumer super-app** (budget, spend, multi-bank dashboard for end users) | Consumer finance product | Consumers as primary customers | **No — out of scope** |

If you were looking for Mint / YNAB / “Plaid + consumer UX” as the company: **that is not OpenMal v1.** That absence is intentional (platform + B2B wedge), but it must be stated as a hard boundary so planning stops feeling fuzzy.

---

## 2. Product map (boundaries)

```
┌─────────────────────────────────────────────────────────────┐
│  CONSUMERS (end users)                                      │
│  Do NOT get an OpenMal-branded finance home app in v1       │
│  They only see: brief Link/consent screens during Verify    │
└────────────────────────────▲────────────────────────────────┘
                             │ consent UX only (minutes)
┌────────────────────────────┴────────────────────────────────┐
│  OPENMAL PRODUCT                                            │
│  ┌──────────────────┐  ┌──────────────────┐  ┌────────────┐│
│  │ Verify (B2B)     │  │ Assure (B2B)     │  │ API/Link   ││
│  │ Buyer = lender   │  │ Buyer = bank     │  │ Buyer=dev  ││
│  │ Edge = embed     │  │ Edge = workbench │  │ later      ││
│  └──────────────────┘  └──────────────────┘  └────────────┘│
│           shared core: consent · connectors · canonical data │
└─────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────┐
│  NRAHAL.COM (separate)                                      │
│  Advice only — Snapshots/Sprints — no OpenMal software sell │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. What “Verify” is (the only consumer-touching product)

**OpenMal Verify is not a consumer app. It is a lender feature.**

| Dimension | Boundary |
|---|---|
| **Customer who pays** | Lender / BNPL / finance platform (**ICP-L**) |
| **User who clicks** | Loan applicant (consumer or SME owner) |
| **Where it lives** | Iframe / redirect / SDK **inside lender onboarding** |
| **Session length** | Minutes (link bank → authorize → done) |
| **What OpenMal stores long-term** | Consent metadata + verified result for lender — not a consumer money dashboard |
| **What applicant does *not* get** | OpenMal login, budgets, insights, bill pay, “my banks” home |

**Screens (v1):**
1. Lender: “Verify with OpenMal”  
2. Institution picker (Hub-/profile-supported list)  
3. Redirect / App-to-App authorize at bank  
4. Success/fail return to lender  
5. Optional: manage/revoke link (thin page or lender-hosted)

That is the **entire** consumer surface area for v1.

---

## 4. What we are explicitly **not** building (v1)

- Consumer banking dashboard  
- Personal finance / budgeting app  
- Multi-bank net-worth tracker as a consumer SKU  
- Consumer bill-pay or P2P app  
- “OpenMal” App Store / Play Store consumer brand (optional later; not the wedge)  
- GCC e-invoice consumer app  

Those would be a **different company thesis** (consumer fintech). OpenMal’s thesis is **B2B connectivity + verify/assure**.

---

## 5. If you *do* want a consumer finance app later

Only add it as a **named, separate product** with its own ICP — e.g.:

| Possible future app | ICP | Depends on |
|---|---|---|
| **OpenMal Home** (consumer) | Consumers who linked via Verify | Mature Link + compliance + support |
| **SME Cash** | SME owners | AIS + later reconcile/e-invoice |
| **Collect** | SME AR teams | PIS + CoP + invoices |

**Do not** let “consumer app” stay as an unnamed blob inside OpenMal. If it’s not on this table with a buyer, it’s not a product.

---

## 6. One-sentence boundaries

- **OpenMal** = B2B open-finance platform.  
- **Verify** = embedded bank-link for **lenders** (consumer only passes through).  
- **Assure** = bank readiness / evidence.  
- **nrahal** = paid advice to banks (not the app).  
- **Consumer finance app** = **none in v1.**

---

## 7. Decision to confirm

Pick one:

1. **Keep boundary** — no consumer app; Verify embed only (recommended).  
2. **Add a consumer app** — name it, ICP it, and accept it as a second product (budget/timeline reset).  

Until (2) is explicit, engineering and GTM should assume **(1)**.

---

## Changelog

| Version | Date | Notes |
|---|---|---|
| 1.0 | 2026-11-30 | Clarified: no consumer finance app in v1; Verify is B2B embed only. |
