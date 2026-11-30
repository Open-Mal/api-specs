# OpenMal — Moving to the Canada FDX Model

**Date:** 30 November 2026  
**Status:** Working baseline  
**Related:** `OpenMal_Go_To_Market.md`, `OpenMal_nrahal_LFI_Cash_Ramp.md`, `UAE_Open_Finance_Product_Strategy_and_Specs.md`, Canadian Open Finance executive / architecture briefs

---

## 1. Short answer

**You don’t “port the UAE Hub product” to Canada — you port the OpenMal core and swap the jurisdiction adapter + GTM door.**

| Layer | UAE (today’s design input) | Canada (FDX / CDB target) |
|---|---|---|
| **Regulatory frame** | Open Finance / AlTareq + API Hub | Consumer-Driven Banking (CDB); BoC supervision |
| **Technical standard** | Nebras OpenAPI (Standards / Hub / Ozone Connect) | **FDX** (Finance Canada designated standards body, Nov 2026) |
| **Topology** | Mediated Hub (TPP ↛ bank direct) | Often **direct or exchange-mediated**; do **not** assume a Nebras-style national Hub |
| **OpenMal land GTM** | Verify (fintech) and/or nrahal LFI **advice** | **Assure + readiness** (bank-side); nrahal Snapshot/Sprint |
| **Year-one scope** | AIS (+ later CoP/PIS where licensed) | **Read-only data sharing**; payments only when authorized |
| **E-invoice combo** | Strong GCC wedge | **Out of scope** for CA year-one |

UAE is the **engineering precedent**. Canada is the **commercial bank-side FDX configuration**.

---

## 2. What actually moves (portable OpenMal core)

Keep these unchanged in spirit; re-implement only profile bindings:

```
  OpenMal Core (portable)
  · Canonical Account / Balance / Transaction / Party
  · Consent state machine (create → auth → active → revoke/expire)
  · Permission clusters (map codes per profile)
  · OF.Assure / Observe / Trust / Consent / Identity / Connect / Data modules
  · Fail-closed resource checks; evidence packs; no scrape
                    │
         ┌──────────┴──────────┐
         ▼                     ▼
  UAE profile pack        Canada FDX profile pack
  Nebras OpenAPI          FDX API + Canadian profile
  Hub + Ozone Connect     FI / exchange adapters
  AlTareq directory       CDB registry / accreditation adapters
```

**Portable assets from UAE work**
- Consent lifecycle design and revoke-deny tests  
- Assure control-catalog method (law/profile → test → evidence)  
- Canonical data + provenance rules  
- nrahal.com advisory ladder (Snapshot → Sprint) as cash motion  
- Module packaging: Assure → Trust/Consent → Connect  

**Not portable as drop-ins**
- Nebras YAML clients, Consent Manager, Ozone Connect handlers  
- Hub mediation assumptions in routing  
- UAE RAR/PAR wire shapes as Canada’s protocol  
- GCC e-invoice Verify+ story  
- “TPP Hub onboarding” as the bank product  

---

## 3. Topology shift (the hard mental model)

### UAE
```
Fintech/TPP → API Hub → LFI (Ozone Connect)
                 ↑
            Consent Manager
```

### Canada (design for both; don’t presume Hub)
```
Recipient (fintech) ──FDX──► Bank API  (direct)
         or
Recipient ──► Exchange (e.g. COR.CONNECT-class) ──► Bank
Bank still owns: IAM, core SoR, deployment boundary
OpenMal sits: Assure / consent enforcement / Connect adapters / evidence
```

**Product implication:** OpenMal Canada is **bank-controlled enablement + assurance**, complementary to Symcor/exchange/gateway incumbents — not “become the Canadian Hub.”

---

## 4. FDX profile pack (what to build for Canada)

Treat FDX as a **versioned jurisdiction pack**, not a rewrite of OpenMal:

| Pack component | Canada content |
|---|---|
| **API schemas** | FDX resources for accounts, balances, transactions, customers (Canadian profile when published) |
| **Security** | Canadian OAuth / FAPI-class choices per normative profile — candidate engineering baseline only until confirmed |
| **Consent** | CDB consent/withdrawal rules; resource-path enforcement; evidence |
| **Trust** | Accredited participant registry adapter; credential binding; suspension fail-closed |
| **Connect** | Core banking adapters → FDX response shapes; optional exchange connector |
| **Assure** | Control catalog mapped to CDB Act / draft regs / FDX tests; draft vs effective flags |
| **Observe** | Consent funnel, revoke latency, availability — same taxonomy, new SLO sources |

**Rule:** External paths/fields come from the **final Canadian FDX profile**, not invented UAE field names.

---

## 5. GTM move (flip the door)

| | UAE / GCC | Canada |
|---|---|---|
| **Hero** | OpenMal Verify (+ e-invoice Verify+) | **OpenMal Assure** + nrahal readiness |
| **Buyer** | Lenders / fintechs | Mid-tier banks, credit unions; majors for point Assure |
| **Cash now** | Product pilot and/or GCC rails | **nrahal Snapshot/Sprint** (advice-only) → later Assure software via OpenMal entity |
| **Platform API** | Expansion after Verify proof | Recipient sandbox later; avoid unapproved regulated services |
| **Payments** | CoP/PIS expansion path | **Not year-one economics** |

### Practical sequence Canada

1. **Now — nrahal.com:** Open banking / CDB Snapshot against accreditation & readiness deadlines (independence preserved).  
2. **Parallel — OpenMal Assure MVP:** control catalog + consent→data→revoke sandbox evidence (FDX stubs → real profile).  
3. **Design partners:** 2–3 mid-tier FIs; acceptance = journey + evidence pack.  
4. **Expand:** Trust/Consent modules; Connect where bank asks; coexist with exchange vendors.  
5. **Only later:** fintech recipient tooling / thin Verify-like outcomes — after bank rails exist.

This matches the Canadian executive brief: *Assure first; read-only first; bank-side control plane.*

---

## 6. Mapping UAE learnings → Canadian modules

| UAE artifact / lesson | Canada FDX use |
|---|---|
| Standards ↔ Ozone Connect pairing | FDX edge ↔ core adapter pairing |
| Consent Manager + events/actions | Bank consent authority + event projection (no CM clone required) |
| Errata / version dual-run | FDX profile version router + draft/effective controls |
| Permission codes (ReadBalances, etc.) | FDX permission / scope clusters in Canadian pack |
| Hub operational policies (latency, availability) | Observe KPIs — **not** copied as Canadian regulatory SLOs |
| LFI PATCH accountIds / PSU | FDX account entitlement binding after auth |
| nrahal AlTareq deadline selling | nrahal CDB / accreditation deadline selling |

---

## 7. What to stop doing when “moving to FDX”

- Pitching Ozone Connect as Canada’s bank API  
- Assuming every FI must talk through a single national Hub  
- Leading Canada with GCC e-invoice  
- Leading Canada with Plaid-style horizontal API before Assure proof  
- Selling OpenMal software through nrahal.com on bank engagements (conflict)  
- Promising a universal bank go-live date before final regs/profile  

---

## 8. 90-day Canada FDX move plan

| Days | Outcome |
|---|---|
| **1–30** | Legal/role map (advisory vs product); FDX Canada pack skeleton; pin public CDB/FDX sources; nrahal open-banking Snapshot pipeline |
| **31–60** | Canonical ↔ FDX field map (accounts/balances/txns); consent state + revoke-deny test; registry mock; Assure control catalog v0 |
| **61–90** | Demo: consent → FDX-shaped data → revoke → deny + evidence; 1–2 design-partner conversations; decide OpenMal vs nrahal-only for first paid CA work |

**Exit criteria:** One repeatable Assure demo on FDX-shaped contracts + clear rule that UAE Hub code stays behind the UAE adapter.

---

## 9. Decision summary

| Question | Answer |
|---|---|
| Can OpenMal move to Canada FDX? | **Yes — as a profile pack + bank-side Assure/Connect, not a Hub clone.** |
| What moves first? | **nrahal readiness cash + OpenMal Assure core**, not Verify/e-invoice. |
| What is FDX here? | **Technical standard + Canadian profile**, designated in the CDB framework — OpenMal adapts to it. |
| UAE role after move? | **Live reference + GCC product line**; feeds patterns, not wire protocol. |

---

## 10. Changelog

| Version | Date | Notes |
|---|---|---|
| 1.0 | 2026-11-30 | UAE→Canada FDX transition: portable core, topology shift, GTM flip, 90-day plan. |
