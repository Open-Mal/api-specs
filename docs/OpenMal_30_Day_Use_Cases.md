# OpenMal — Use Cases to Implement (Next 30 Days)

**Product:** OpenMal  
**Window:** Days 1–30 from 30 November 2026  
**Status:** Execution baseline  
**Principle:** One vertical slice + cash motion — not full platform, payments, or e-invoice yet.

---

## 1. Goal for day 30

Demonstrate **consent → authorized data → revoke → deny**, with evidence, on **pinned specs** — and have a **sellable readiness offer** live via nrahal.com for LFI/bank cash.

| Track | Day-30 outcome |
|---|---|
| **A — Product slice** | Sandbox journey works end-to-end (UAE-shaped **or** FDX-shaped — pick one primary) |
| **B — Cash motion** | Open Finance / CDB **Snapshot** packaged and in outreach (advice-only) |
| **C — Hardening** | Specs pinned, roles clear (nrahal vs OpenMal), no scrape, fail-closed revoke |

---

## 2. Primary use cases (implement these)

### UC-01 — Create & stage bank data-sharing consent  
**Actor:** TPP / sandbox fintech (or Assure test harness)  
**Steps:** Start authorization (PAR/RAR or FDX-equivalent stub) → consent `AwaitingAuthorization`  
**Done when:** Consent id stored; status and permissions visible; audit event emitted  

### UC-02 — Authorize consent (LFI / user channel stub)  
**Actor:** LFI stub / test user  
**Steps:** Simulate App/Web authorization → bind `accountIds` (or FDX entitlements) + PSU identifiers → status `Authorized`  
**Done when:** Resource checks see effective Authorized + account binding  

### UC-03 — Read accounts (AIS / FDX accounts)  
**Actor:** Authorized client  
**Steps:** GET accounts list + single account  
**Done when:** Only consented accounts returned; canonical Account model + provenance  

### UC-04 — Read balances  
**Actor:** Authorized client  
**Requires:** Balance permission / scope  
**Done when:** Fixed-precision amounts; deny if permission missing  

### UC-05 — Read transactions (bounded)  
**Actor:** Authorized client  
**Steps:** Transactions for one account with date window / pagination stub  
**Done when:** Canonical Transaction list; no data if consent wrong/expired  

### UC-06 — Revoke consent & fail closed  
**Actor:** TPP, LFI, or PSU (stub)  
**Steps:** Revoke → status `Revoked` → cache invalidate → repeat UC-03/04/05  
**Done when:** **Denied** with evidence; no protected payload; correlated audit trail  

### UC-07 — Assure evidence pack (export)  
**Actor:** Bank program / internal  
**Steps:** Run UC-01…06 → export control results (pass/fail, timestamps, consent id refs)  
**Done when:** One PDF/Markdown/JSON pack reusable in a Snapshot readout  

### UC-08 — nrahal Open Finance / CDB Snapshot (commercial use case)  
**Actor:** LFI / Canadian FI buyer  
**Steps:** 30-min call → 1-week Snapshot SOW → gap list + ready-by date + cost range  
**Done when:** Offer one-pager + outreach list (10 targets); **no OpenMal software sold on nrahal engagements**  

---

## 3. Explicitly **out** of the next 30 days

| Deferred | Why |
|---|---|
| Payment initiation (PIS) / CoP | Heavier licensing; not year-one Canada |
| Insurance, FX, account opening | Not needed for wedge proof |
| GCC e-invoice / Verify+ | Separate rail; after AIS slice |
| Public OpenMal developer API / Link polish | Platform GTM after wedge proof |
| Full Ozone Connect production LFI deploy | After Assure demo + design partner |
| Multi-LFI live Hub coverage | Sandbox / stubs first |
| Selling OpenMal SaaS via nrahal.com | Independence conflict |

---

## 4. Pick **one** technical primary (day 1 decision)

| Option | Implement UC-01…07 against | Choose if… |
|---|---|---|
| **UAE-primary** | Nebras standards v2.1 (+ errata) account-information + auth stubs | GCC Verify path / Hub learning is priority |
| **Canada-primary** | FDX-shaped accounts/balances/transactions + consent stubs | CDB/nrahal bank cash is priority |

**Recommendation:** **Canada-primary** for cash (nrahal + Assure), keep UAE field maps as a **second adapter stub** only if capacity allows — do not finish two full stacks in 30 days.

---

## 5. Day-30 acceptance checklist

- [ ] UC-01 → UC-06 green in sandbox (automated or scripted)  
- [ ] UC-06 revoke-deny proven under repeat call  
- [ ] UC-07 evidence pack generated once  
- [ ] Specs/commits pinned in repo or ADR  
- [ ] UC-08 Snapshot one-pager live; ≥10 ICP names; ≥3 conversations booked or completed  
- [ ] Written rule: nrahal = advice only; OpenMal product = separate path  

---

## 6. Suggested 30-day build order

| Week | Focus |
|---|---|
| **Week 1** | Lock primary profile (CA vs UAE); pin specs; consent model + statuses; nrahal Snapshot page/one-pager |
| **Week 2** | UC-01–03 (consent + accounts); resource-path permission check |
| **Week 3** | UC-04–06 (balances, transactions, revoke-deny); Observe basics |
| **Week 4** | UC-07 evidence pack; demo script; outreach for UC-08; ADR on adapter boundary |

---

## 7. Success = two numbers

1. **Product:** 1 working consent-to-revoke vertical slice  
2. **Cash path:** Snapshot offer in market with active LFI/FI conversations  

Everything else waits for days 31–90.

---

## 8. Changelog

| Version | Date | Notes |
|---|---|---|
| 1.0 | 2026-11-30 | Next-30-days use cases: AIS/consent slice + nrahal Snapshot; defer pay/e-invoice/platform. |
