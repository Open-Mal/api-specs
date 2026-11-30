# OpenMal — Journey Narratives (Full English)

**Date:** 30 November 2026  
**Status:** Elaborate plain-English narratives of the journeys in `OpenMal_ICP_and_Journeys.md`  
**Note:** These are stories of how work unfolds. They are not a consumer finance app story. OpenMal sells bank-connection plumbing to companies; people only pass through briefly when a lender asks them to prove their bank account.

---

## How to read this

Each journey is told as a continuous narrative: who is under pressure, what they fear, what they do step by step, what “done” feels like, and what OpenMal or nrahal is doing in the background. The tone is deliberately plain and a little boring on purpose — so the product boundaries stay clear.

---

# Part I — The bank’s world (ICP-B)

Banks and licensed financial institutions do not wake up wanting “a platform.” They wake up with a date on a slide: AlTareq go-live, a Consumer-Driven Banking accreditation checkpoint, a board meeting, a regulator letter. Someone owns the open-finance program. That someone needs to know whether the institution will be ready, what it will cost, and how to prove that consent, data sharing, and revocation actually work. That is the world of ICP-B.

OpenMal may later sell this institution software. In the early cash motion, **nrahal.com** sells them **advice**: fixed scope, fixed price, no software pushed in the same breath. The journeys below start there.

---

## Journey B-J1 — The Readiness Snapshot  
*“Tell us if we will make the date — and what stands in the way.”*

### The situation

Imagine a mid-sized bank in Canada, or an LFI in the UAE. The open-finance program lead has a calendar invite titled something like “CDB readiness” or “AlTareq Tier go-live.” Legal has forwarded a consultation. The CIO has asked for a number. The vendor that sells the exchange or Hub connectivity has sent a glossy deck. Nobody in the room can yet answer three boring questions with confidence:

1. By what date can we actually be ready?  
2. What are the ten most important gaps, in order?  
3. Roughly what will it cost to close them — build, buy, and run?

That is when they book the free thirty-minute call on nrahal.com.

### The thirty-minute call

The call is not a demo of OpenMal. It is a sorting conversation. They name the deadline. They name the owner. They say whether they already have an exchange vendor, a Hub tenancy, an internal gateway, or nothing but a task force. If the conversation is really about buying software from the advisor in disguise, it stops — because nrahal’s promise is advice without a product to sell. If the conversation is about readiness against a date, they buy a **Payments / Open Finance Snapshot**: one week, fixed price, fee credited later if they continue to a Sprint.

### The week of the Snapshot

Kickoff is dull on purpose. A short list of documents and access: org charts for the program, any existing architecture drawings, vendor contracts summaries, security policies, identity and access notes, core banking interfaces someone already knows about, and the regulatory or scheme dates they are tracking.

Then discovery walks the same ground every open-finance program eventually walks, whether the rails are UAE Hub-shaped or Canada FDX-shaped:

- **Trust and participation** — Will this institution be allowed to play? Certificates, directory or registry, accreditation path.  
- **Identity** — How does a customer prove who they are when authorizing sharing? How does the bank’s existing login and MFA fit?  
- **Consent** — How is permission recorded, shown, withdrawn? Who is the system of record for “this customer said yes to this fintech for these accounts until this date”?  
- **APIs and data** — Can accounts, balances, and transactions actually be produced in the shape the standard requires?  
- **Operations** — Who watches failures, latency, and complaints when something breaks at 2 a.m.?  
- **Evidence** — When the board or a supervisor asks “prove revocation works,” what artifact exists?

Gaps are written down without drama. Each gap gets an owner — even if the owner is “unknown, must assign.” Gaps are ranked. The top ten are the ones that can kill the date or explode the cost.

### The readout

At the end of the week there is a readout, not a product pitch. Three numbers, as the site promises: a **ready-by date** against the external deadline; a **gap count** with the ranked list; a **cost range** for build, buy, and run. The Snapshot fee is credited if they move to a Definition Sprint. Success for B-J1 is simply: they paid, they understand their position, and they can decide yes or no on the next step without pretending certainty they do not have.

OpenMal the software may not appear in this journey at all. That is correct.

---

## Journey B-J2 — The Definition Sprint  
*“Choose a target design before we spend the big money.”*

### The situation

The Snapshot scared them just enough. The date is real. The top gaps are ugly but named. Now the institution needs one target architecture, a clear posture on build versus buy versus “use the exchange and fill the holes,” and a business case a board can sign — before a multi-million implementation wanders for eighteen months.

### What the Sprint feels like

Over three to six weeks, the work goes deeper on the same spine, but decisions replace inventories.

They look at how consent will live beside existing IAM. They look at how core banking will feed account and transaction APIs without lying about freshness. They look at whether a national Hub, an exchange, or direct FDX-style interfaces sit at the edge — and they stop assuming UAE’s Hub model is Canada’s model. They draft the reference journey every regulator and every honest architect cares about: **customer grants access, data flows, customer revokes, data stops.** They put vendors in a box: what the incumbent already covers, what still must be built, what OpenMal-like tooling might one day automate — without the advisor forcing that tool into the recommendation.

### The end of the Sprint

The deliverable is a target design, a vendor posture, a staged roadmap, and a business case. Optional next step: fractional payments / open-finance CTO support while they deliver. Still advice. Still no soft-sell of OpenMal unless a completely separate commercial path and conflict rules exist later.

Success for B-J2: budget and direction are clear enough to move, and nobody can say “we didn’t know.”

---

## Journey B-J3 — Consent to data to revoke (the Assure proof)  
*“Show us the loop works, with evidence.”*

### Why this journey exists

Boards and supervisors do not buy architecture diagrams. They buy the feeling that when a customer withdraws consent, the next request for transactions fails — and that you can show the trail. Design partners and serious programs eventually demand that proof in a sandbox or controlled environment.

This is the journey that **OpenMal Assure** (the product) is born to industrialize. Early on, it may be a demo harness and a scripted evidence pack. Later it is software. Either way, the story is the same.

### Walking the loop

**Morning — staging consent.**  
A test “fintech” or recipient client starts a data-sharing authorization. In UAE language, that rhymes with pushed authorization and a consent sitting in `AwaitingAuthorization`. In Canada FDX language, the wire formats differ, but the human meaning is identical: someone has asked for permission that is not yet granted. The bank’s systems (or stubs standing in for them) receive notice that a consent is being born.

**Authorization.**  
A test customer signs in through the bank’s App or Web channel — or a stub that pretends to be that channel. They pick accounts. They confirm. The bank records that this person, for this recipient, for these permissions, until this expiry, said yes. Status becomes Authorized. Account identifiers are bound. If this step is skipped or faked badly, everything downstream is theater.

**Data flows.**  
The recipient asks for accounts. They ask for balances. They ask for a bounded set of transactions. Only consented accounts and permissions work. Amounts are boringly precise. Dates have timezones. Nothing that was not authorized leaks out. If a permission was never granted, the answer is no.

**Revocation.**  
The customer — or the bank on their behalf — withdraws consent. The authoritative status becomes Revoked. Caches that still think yesterday’s “yes” is good enough are told to forget. The recipient tries again. The read fails. No transaction list rides along in an error payload. Somewhere, an evidence pack records: consent id, times, actors, policy version, result.

### What “done” feels like

A program lead can hand a PDF or structured pack to a CIO and say: we ran grant, read, revoke, deny. Here is the trail. That is B-J3. It is also the shared technical spine behind the lender’s Verify journey — same loop, different buyer.

---

## Journey B-J4 — Production enablement (later)  
*“Now run it for real customers, every day.”*

After advice and proof comes the long work: adapters to core systems, dual-running API versions, monitoring, incident playbooks, complaint evidence, certificate rotation, and the dull courage of operating a regulated interface. OpenMal may sell Connect and Observe modules here. Exchanges and Hub vendors may already own part of the pipe. OpenMal’s honest place is often “make the bank able to prove and operate,” not “become the national network.”

Success: live read-only sharing under policy, with someone watching the dashboard when consent revocation lags.

---

# Part II — The lender’s world (ICP-L)

Lenders do not buy “open finance.” They buy fewer fake statements, faster yes/no, and less manual review. The applicant is not OpenMal’s customer. The **lender** is. The applicant only borrows OpenMal’s screens for a few minutes. That boundary matters; without it, people invent a consumer app that was never planned.

---

## Journey L-J1 — Verify the applicant  
*“Prove the bank account and cash picture without PDFs.”*

### The situation

A person applies for credit on a lender’s website or app. Today, many lenders still ask for uploaded statements, or they rely on messy methods that amount to “type your bank password into a third party.” In a market with real open-finance rails, that becomes unnecessary and eventually unacceptable. The lender wants a button: **Verify with OpenMal** (or white-labeled wording).

### Inside the lender’s flow

The applicant is already in the lender’s onboarding. They are not looking for a new money app. They hit verify. Control passes briefly to OpenMal’s Link experience: pick a supported bank or institution, understand what will be shared, continue.

Then the serious part happens at the **bank**, not in OpenMal’s branding: the applicant logs in with the bank’s own authentication, sees the bank’s consent language, chooses accounts, approves. OpenMal does not become their bank. OpenMal waits for the regulated outcome: consent authorized, accounts bound, token or access path available under rules.

### What OpenMal does next

OpenMal retrieves what the lender paid for — typically account identifiers, balances, and a window of transactions — according to permissions. It normalizes the mess of different bank shapes into a boring, consistent result. It sends that result to the lender’s loan system by API or webhook: enough for credit and fraud to work, not a lifelong consumer dashboard login.

The applicant lands back in the lender’s flow. Continue application. OpenMal’s job for that human is mostly over.

### Revocation still matters

Days or weeks later, the applicant may revoke access through bank or OpenMal-managed revoke paths. The lender’s next attempt to refresh data must fail. If it does not, OpenMal has failed the only ethical test that matters in this category.

### What “done” feels like for the lender

An underwriter or automated decision sees verified account signals without opening a PDF. Time-to-verified drops. Fraud that depended on photoshopped statements gets harder. The lender pays OpenMal for that outcome — not for a consumer social feature.

---

## Journey L-J2 — The design-partner pilot  
*“Wire this into our real loan system with a small cohort.”*

### The situation

A lender likes the story. They do not yet trust production. They want a pilot: sandbox first, then a limited set of real applicants, security review, legal review, success criteria written down in advance.

### How it unfolds

Engineering connects the webhook. Credit defines which signals they need. Compliance asks where data lives and how long. Fraud asks how revocation works. A few dozen or a few hundred applicants run through L-J1 for real. Someone measures completion rate — carefully separating “people abandoned the bank login” from “OpenMal broke.” Someone measures whether revoke-deny holds. If the criteria are met, the pilot converts to a paid production agreement and, ideally, a case study.

Success for L-J2: OpenMal is not a deck; it is a line in the lender’s onboarding that operations will miss if you turn it off.

---

## Journey L-J3 — Verify+ with e-invoice (later, GCC)  
*“Bank truth plus invoice truth.”*

In the GCC, many SMEs already live under e-invoicing mandates. A lender financing a business may want cleared invoice history **and** bank cash-flow. Verify+ extends L-J1: after or beside bank consent, the business connects or shares fiscal invoice data from the e-invoice rail. OpenMal (with the e-invoice engine) returns a combined pack. This is powerful and also easy to overbuild. It is deliberately **later**. The first lender journey must work with bank data alone.

---

# Part III — The major bank’s smaller journey (ICP-M)

## Journey M-J1 — Independent conformance beside the incumbent  
*“We already bought the network. We still need proof.”*

A large bank may already have Symcor-class exchange connectivity, a big SI, and a gateway team. They do not want a startup to rip that out in phase one. They may still want an independent workbench that continuously tests consent and data rules, diffs profile versions, and produces evidence the internal program can trust.

The journey is quieter than a mid-tier bank’s Snapshot: scope the controls, run them beside the incumbent, deliver evidence on a cadence, expand only where the bank still has holes. Success is recurring Assure value without a displacement war.

---

# Part IV — The fintech builder’s journey (ICP-F, later)

## Journey F-J1 — Integrate the OpenMal API  
*“We are building our own product; we need bank link plumbing.”*

A fintech wants to build something of its own — onboarding, finance, embedded account link. They do not want to become experts in Hub mediation or FDX profiles. After OpenMal has proven Verify or Assure in the real world, this fintech gets sandbox keys, implements Link, receives webhooks, and goes live.

This is the “Plaid-like” journey people imagine first. It is real — but it is a **poor cold start** when the market is young. It comes after B-J3 or L-J1 have created proof and trust.

---

# Part V — One continuous picture

If you stand back, the elaborate stories collapse into a simple sequence of human problems:

1. **Banks** are afraid of missing a regulatory or scheme date → they buy a **Snapshot** and maybe a **Sprint** (nrahal).  
2. **Banks** must prove grant–read–revoke → they need an **Assure loop** (OpenMal’s technical heart).  
3. **Lenders** are afraid of fake documents and slow onboarding → they buy **Verify**, and applicants only pass through Link for a few minutes.  
4. **Later**, other fintechs rent the same plumbing as an API.  
5. **Later still**, GCC lenders may add e-invoice data beside bank data.  
6. **Never in v1** does OpenMal become the place consumers go to check their budget and feel at home.

That last sentence is the boundary that keeps every journey above from dissolving into “we should also build an app.”

---

# Part VI — What each person feels at the end

| Person | End of their journey | Feeling (plain) |
|---|---|---|
| Bank program lead after Snapshot | Ranked gaps + date + cost | “I can brief the CIO without guessing.” |
| Bank after Assure proof | Evidence pack | “Revoke actually works; I can show it.” |
| Lender after Verify | Result in LOS | “I don’t need that PDF.” |
| Applicant after Verify | Back in loan application | “I linked my bank and moved on.” |
| Fintech after API integrate (later) | Live links | “We didn’t build bank connectivity ourselves.” |

If a journey does not produce one of those feelings, it is not a journey worth implementing yet.

---

## Changelog

| Version | Date | Notes |
|---|---|---|
| 1.0 | 2026-11-30 | Full English elaborate narratives for ICP-B/L/M/F journeys. |
