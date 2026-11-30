# OpenMal — Ideal ICP, then Journeys

**Product:** OpenMal (+ nrahal.com advisory lane)  
**Date:** 30 November 2026  
**Status:** Working baseline — **ICP first; journeys second; use cases derive later**  
**Related:** `OpenMal_Go_To_Market.md`, `OpenMal_nrahal_LFI_Cash_Ramp.md`, `OpenMal_Canada_FDX_Transition.md`, `OpenMal_30_Day_Use_Cases.md`

---

## How to read this doc

1. **ICP** — who we sell to (and who we refuse early)  
2. **Journeys** — what that ICP is trying to complete (jobs, steps, success)  
3. Use cases / backlog are **not** decided here; they fall out of journeys once ICPs are locked  

---

# Part A — Ideal Customer Profiles

## A0. Portfolio (priority order)

| Priority | ICP code | Who | Primary offer | Channel |
|---|---|---|---|---|
| **P0** | **ICP-B** | Mid-tier bank / credit union (Canada) or LFI (UAE) with an open-finance **deadline** | Readiness / Assure (advice via **nrahal**; later OpenMal Assure software) | nrahal.com |
| **P1** | **ICP-L** | Digital lender / BNPL / finance platform (UAE/GCC first) | Verify (account + cash-flow proof) | OpenMal product |
| **P2** | **ICP-M** | Major bank (point solution only) | Independent Assure / conformance beside incumbent exchange | nrahal → optional OpenMal |
| **P3** | **ICP-F** | Fintech / ERP building on open finance (after P0/P1 proof) | OpenMal API + Link / sandbox | OpenMal product |
| Later | **ICP-S** | SME platform needing invoice+bank (GCC) | Verify+ / Reconcile | After AIS wedge |

**Rule:** P0 funds and teaches; P1 proves product; P3 is platform expansion — not the cold start.

---

## A1. ICP-B — Bank / LFI / Credit Union (program buyer) ⭐ P0

### Ideal firmographic
- Regulated deposit-taker or licensed FI in **Canada (CDB)** or **UAE (AlTareq / Open Finance)**  
- Has (or is forming) an **open banking / open finance program** with a named owner  
- Feels a **date**: accreditation, Hub go-live, tier rollout, board checkpoint  
- Can buy **fixed-scope advisory** in weeks (Snapshot/Sprint) without a 12-month RFP  

### Ideal buyer persona
- **Economic:** CIO / CTO / Head of Digital / Payments  
- **Champion:** Open banking program lead, enterprise architect  
- **Blocker risk:** CISO, compliance, legal — must be included early  

### Jobs / pains
- “What is the minimum to be ready by date D?”  
- “Build vs buy vs exchange — and what does it cost?”  
- “How do we prove consent → data → revoke with evidence?”  
- Fear of failing Hub/CDB obligations or picking the wrong vendor  

### Disqualifiers (not ideal)
- Wants nrahal to **recommend and sell OpenMal** in the same breath (conflict)  
- No deadline, no budget owner, “just exploring forever”  
- Expects OpenMal to **replace** the national Hub / Symcor / FDX  

### Why ideal for next 30–90 days
- Cash via **nrahal Snapshot** without product conflict  
- Same Assure journey OpenMal will productize  
- Canada FDX motion matches executive strategy  

---

## A2. ICP-L — Lender / digital finance platform ⭐ P1

### Ideal firmographic
- Licensed or license-path **lender, BNPL, or finance platform** (UAE/GCC first)  
- Digital onboarding live or launching  
- High cost/fraud on **manual bank statements / income proof**  
- Can integrate a **webhook or API** into LOS within a pilot  

### Ideal buyer persona
- Head of Credit / Risk / Digital Onboarding / Fraud  
- Technical counterpart: LOS / eng lead  

### Jobs / pains
- Verify applicant account ownership and balances fast  
- See cash-flow / transaction signals without documents  
- Reduce fraud and time-to-yes  
- Need regulated consent, not screen scrape  

### Disqualifiers
- Consumer social app with no credit/compliance path  
- “Build us Plaid for everything” with no single hero journey  
- Cannot run a design-partner pilot (no test applicants / no legal path)  

### Why ideal
- Clear paid **outcome** (verified applicant)  
- Forces OpenMal consent + AIS core  
- Natural later upsell to Verify+ (e-invoice) without blocking day-one  

---

## A3. ICP-M — Major bank (point buyer) ⭐ P2

### Ideal firmographic
- Top-tier bank with **incumbent** gateway / exchange / aggregator already chosen  
- Needs **vendor-neutral** conformance, evidence, or trust adapters  

### Ideal buyer
- Open banking program, CISO, compliance testing lead  

### Jobs / pains
- Continuous testing and evidence beside COR.CONNECT-class or Hub vendors  
- Independent gap view for board / regulator narrative  

### Disqualifiers
- Only willing to buy if you displace the network vendor in phase 1  

### Why secondary
- Longer sales cycle; good expansion, weak cold-start cash vs ICP-B Snapshot  

---

## A4. ICP-F — Fintech / platform builder ⭐ P3 (later)

### Ideal firmographic
- Building a product that needs multi-FI account data  
- Wants **one API** after OpenMal has a reference journey  

### Jobs / pains
- Link accounts, pull balances/txns, handle webhooks  

### Why later
- Horizontal API demand is thin until Verify/Assure prove the rails  

---

## A5. Explicit non-ICP (early)

- “Plaid for 200 apps tomorrow” with no budget owner  
- Institutions wanting a **Hub replacement**  
- Pure consumer budgeting super-app as company identity  
- Anyone requiring nrahal to soft-sell OpenMal on bank advice work  
- Canada year-one **payment initiation** buyers as the primary bet  

---

# Part B — Journeys (by ICP)

Journeys are **end-to-end jobs**. Implementation use cases will be sliced from these after ICP lock.

---

## B1. ICP-B journeys (Bank / LFI)

### Journey B-J1 — Readiness Snapshot (cash, days 1–30) ⭐
**Goal:** Know ready-by date, top gaps, cost range.  
**Trigger:** Regulator/Hub/board date.  
**Steps:**
1. 30-minute fit call (deadline + owner)  
2. Kickoff + document/access list  
3. Gap discovery (trust, consent, APIs, IAM, core, ops)  
4. Ranked top 10 gaps + owners  
5. Readout: date, gaps, cost band; quote for Sprint  

**Success:** Paid Snapshot delivered; Sprint yes/no decision.  
**Channel:** nrahal.com only (no software).  

### Journey B-J2 — Definition Sprint (target design)
**Goal:** One target architecture, vendor posture, business case.  
**Steps:**
1. Deepen controls vs CDB/FDX or AlTareq/Hub profile  
2. Build vs buy vs exchange options  
3. Consent → data → revoke reference design  
4. Board-ready case + roadmap  
5. Optional handoff to delivery / fractional CTO  

**Success:** Budget path cleared; no forced product sale.  

### Journey B-J3 — Consent-to-revoke proof (Assure demo)
**Goal:** Prove the institution (or sandbox) can complete the regulated loop with evidence.  
**Steps:**
1. Stage data-sharing consent  
2. Customer authorizes in bank channel (or stub)  
3. Recipient/bank test client reads accounts / balances / txns  
4. Customer or bank revokes  
5. Further reads denied; evidence pack exported  

**Success:** Pass evidence pack; design-partner acceptance.  
**Product link:** Becomes OpenMal Assure later — **not** sold via nrahal on the same engagement without conflict rules.  

### Journey B-J4 — Production enablement (post-90 days)
**Goal:** Connect adapters + ongoing Observe/Assure.  
**Steps:** Profile dual-run, core adapters, monitoring, incident evidence.  
**Success:** Live read-only sharing under policy; SLOs watched.  

---

## B2. ICP-L journeys (Lender)

### Journey L-J1 — Verify applicant (hero product journey) ⭐
**Goal:** Decision-ready bank verification without PDFs.  
**Trigger:** Loan / BNPL / credit application.  
**Steps:**
1. Applicant starts Verify in lender UX  
2. OpenMal Link / consent with bank (Hub or future FDX)  
3. Applicant authorizes at LFI/FI  
4. OpenMal pulls accounts, balances, transactions (per permissions)  
5. Lender receives result + webhook (pass/fail + signals)  
6. Applicant can revoke; lender loses access  

**Success:** Time-to-verified ↓; fraud/docs ↓; consent revoke respected.  

### Journey L-J2 — Lender design-partner pilot
**Goal:** Integrate Verify into LOS in a controlled cohort.  
**Steps:** Sandbox → test applicants → security review → limited production.  
**Success:** Paid pilot criteria met; case study allowed.  

### Journey L-J3 — Verify+ (later, GCC)
**Goal:** Add e-invoice/fiscal history to underwriting.  
**Steps:** Same as L-J1 + connect e-invoice rail → combined risk pack.  
**Success:** Dual-rail evidence; **out of first 30 days**.  

---

## B3. ICP-M journeys (Major bank)

### Journey M-J1 — Independent conformance point buy
**Steps:** Scope controls → continuous tests beside incumbent → evidence for program/board.  
**Success:** Recurring Assure without displacing exchange.  

---

## B4. ICP-F journeys (Fintech platform — later)

### Journey F-J1 — Integrate OpenMal API
**Steps:** Sandbox keys → Link → accounts/balances/txns → webhooks → production.  
**Success:** Live customer links; **after** L-J1 or B-J3 proof.  

---

## B5. Journey map (summary)

```
ICP-B (Bank/LFI)          ICP-L (Lender)              ICP-F (later)
    │                         │                           │
 B-J1 Snapshot ⭐           L-J1 Verify ⭐                F-J1 API
    │                         │
 B-J2 Sprint                L-J2 Pilot
    │                         │
 B-J3 Assure proof          L-J3 Verify+ (later)
    │
 B-J4 Production enablement
```

**Near-term focus:** **B-J1** (cash) + design for **B-J3** / **L-J1** share the same consent→data→revoke spine.

---

# Part C — ICP lock questions (decide before use cases)

1. Is **P0 = ICP-B Canada** or **ICP-B UAE LFI** for the next 30 days of *selling*?  
2. Is **P1 product build** aimed at **ICP-L UAE** or deferred until B-J3 demo exists?  
3. Confirm: nrahal never sells OpenMal on ICP-B advice engagements — **Y/N**?  

Once answered, slice use cases **only** from:
- B-J1 (process/offer — mostly non-engineering)  
- B-J3 and/or L-J1 (engineering spine)  

---

## Changelog

| Version | Date | Notes |
|---|---|---|
| 1.0 | 2026-11-30 | ICP-first profiles (B/L/M/F) and journeys; use cases deferred. |
