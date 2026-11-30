# OpenMal — UAE Open Finance Product Strategy & API Specs Brief

**Product:** **OpenMal**  
**Date:** 30 November 2026  
**Status:** Working baseline (from Nebras `api-specs` source of truth)  
**Audience:** Product / architecture / investment decision  
**Related:** `OpenMal_Brand.md`, `Canadian_Open_Finance_Executive_Strategy.docx`, `Canadian_Open_Finance_Product_Architecture.docx`

---

## 1. Purpose

Capture what the **UAE Open Finance API specifications** actually are, which **use cases** they fully support, and what is **portable** into a Canada/US (FDX) product strategy—especially relative to building **OpenMal** as a Plaid-like layer and/or bank-side enablement / assurance platform.

**Spec source analyzed:** `zero-nebras/api-specs` (OpenAPI YAML under `dist/`; `main` = published, authoritative).

---

## 2. Executive verdict

| Question | Answer |
|---|---|
| Are these full APIs for real use cases? | **Yes** for Hub-mediated Open Finance journeys (AIS, PIS, CoP, insurance, products/ATM, FX, account opening)—as **contracts**, not a runnable Hub. |
| Can we build a “Plaid for UAE”? | **Yes, as a licensed TPP product** on top of Standards APIs. **No** as a bypass of the API Hub or direct bank connectivity. |
| What ports to Canada / US FDX? | **Domain model, consent lifecycle, multi-FI facade, product UX.** Not wire protocols, Hub/Ozone Connect, or trust/directory mechanics. |
| Fit with Canadian strategy? | UAE is a strong **engineering precedent** for modular trust, hub interfaces, and consent control planes. Canadian entry remains **Assure → Trust/Consent → Connect** (bank-side), not “become Plaid first.” |

---

## 3. Ecosystem model (how the APIs interrelate)

UAE Open Finance is **Hub-mediated**. TPPs never call LFIs directly.

```
                    AlTareq Trust Framework (Directory)
  TPP ── standards ──► API Hub ── ozone-connect ──► LFI
                         ▲
                         │ api-hub (Consent Manager, Auth, Onboarding, Reports)
                         │
                        LFI
```

### Three published surfaces (`dist/`)

| Category | Direction | Role |
|---|---|---|
| **`standards/`** | TPP → API Hub | Product APIs: accounts, payments, CoP, insurance, products, ATM, FX, account opening, auth endpoints, webhooks |
| **`ozone-connect/`** | API Hub → LFI | What each LFI **must implement** so the Hub can proxy TPP traffic |
| **`api-hub/`** | LFI → API Hub | Control plane: Consent Manager, authorisation server (Heimdall), TPP onboarding, TPP reports |

**Versioning:** Same logical line (e.g. v2.1) across all three. Standards use **errata folders** that supersede base files; api-hub / ozone-connect bump the third version segment in place.

**Consent is the shared spine:**
1. TPP starts authorization (PAR / RAR) via standards.  
2. Hub creates consent in **Consent Manager**.  
3. Hub notifies LFI via **Ozone Connect consent events/actions**.  
4. User authorizes in LFI App/Web; LFI **PATCHes** consent (accounts, PSU ids, status, tokens).  
5. Subsequent AIS/PIS/… calls flow Standards → Hub → matching Ozone Connect API, gated by that consent.

---

## 4. Major use cases supported

### Customer / commercial journeys (Standards ↔ Ozone Connect)

1. **Bank data sharing (AIS)** — Accounts, balances, transactions, statements, beneficiaries, direct debits, standing/scheduled payments, parties, product details.  
2. **Payments (PIS)** — Consent then single / file / bulk payment initiation; long-lived and scheduled patterns.  
3. **Confirmation of Payee (CoP)** — Payee verification before payment.  
4. **Insurance data sharing** — Consented access across employment, health, home, life, motor, renters, travel.  
5. **Open / product data** — Product catalogue, leads; ATM / open data.  
6. **FX quotes** — Service-initiation style FX.  
7. **Account opening** — Initiate account-opening with an LFI.  
8. **Event notifications** — TPP webhooks for consent/payment/status updates.

### Platform / control plane

9. **Authorization & consent** — PAR + token; Consent Manager; consent events/actions; LFI auth channels.  
10. **LFI Hub ops** — Auth server, TPP onboarding, reports, health check, CAAP operations.

These are **complete enough to implement regulated journeys** against the Hub. Outside the YAMLs you still need: directory enrollment, certificates/mTLS, Hub tenancy, LFI SCA/UX, and core systems.

---

## 5. Consent data model (canonical)

Primary definition: **Consent Manager API** (`dist/api-hub/v2.1.x/uae-api-hub-consent-manager-openapi.yaml`); schemas mirrored in Ozone Connect consent events/actions.

### Envelope

`consent` = `newConsent` + LFI-patched properties.

**`newConsent` (create / Hub state)** — required: `id`, `consentType`, `consentBody`, `request` (RAR), `requestHeaders`, `tpp`.  
Also: `parId`, `rarType`, `standardVersion`, `consentGroupId`, `status`, `interactionId`, `updatedAt`.

### Three consent types

| `consentType` | Body schema | RAR type pattern |
|---|---|---|
| Account access | `AEAccountAccessConsentBody` | `urn:openfinanceuae:account-access-consent:v…` |
| Service initiation (payments) | `AEPaymentConsentResponse` | `urn:openfinanceuae:service-initiation-consent:v…` |
| Insurance | `AEInsuranceConsentBody` | `urn:openfinanceuae:insurance-consent:v…` |

**Body shape:** `{ Data, Meta?, Subscription? }` — `Data` carries `ConsentId`, `ExpirationDateTime`, permissions / billing; payments also carry status, control parameters, charges, PII references, etc.

### Status machine (`AEConsentStatus`)

| Status | Kind |
|---|---|
| `AwaitingAuthorization` | Pending |
| `Authorized` | In use |
| `Suspended` | In use |
| `Rejected` / `Revoked` / `Expired` / `Consumed` | Terminal |

**LFI patch after auth:** `psuIdentifiers`, `accountIds` or `insurancePolicyIds`, `authorizationChannel` (`App` \| `Web`), `consentUsage`, `ConnectToken`, billing, revoke metadata — via type-specific update schemas.

---

## 6. Spec inventory (v2.1 line — implement against latest on `main`)

### Standards (TPP → Hub) — `dist/standards/v2.1/` (+ errata supersede)

- `uae-account-information-openapi.yaml` — Bank Data Sharing  
- `uae-bank-initiation-openapi.yaml` — Payments  
- `uae-confirmation-of-payee-openapi.yaml` — CoP  
- `uae-insurance-openapi.yaml` — Insurance  
- `uae-product-openapi.yaml` / `uae-atm-openapi.yaml` — Products / ATM  
- `uae-fx-service-initiation-openapi.yaml` / `uae-account-opening-service-initiation-openapi.yaml`  
- `uae-authorization-endpoints-openapi.yaml` — PAR + token  
- `uae-webhook-template-openapi.yaml`

### Ozone Connect (Hub → LFI) — `dist/ozone-connect/v2.1.x/`

- Bank data sharing, bank service initiation, insurance  
- Bank products data, bank open data  
- Consent events & actions, health check, CAAP operations  

### API Hub (LFI → Hub) — `dist/api-hub/v2.1.x/`

- Consent Manager  
- Authorisation server (Headless Heimdall)  
- TPP onboarding, TPP reports  

**Note:** `v2.2-rc1` exists for pre-release review; production design should follow announced `main` content.

---

## 7. Product strategy options (OpenMal)

### Option A — OpenMal TPP platform (“Plaid for UAE”)

**What OpenMal builds:** One developer API + Link-style UX + SDKs + webhooks + normalized data, sitting **on Standards**, talking only to the API Hub.

| Strength | Constraint |
|---|---|
| Clear AIS/PIS/CoP/insurance surface | Must be licensed / enrolled TPP |
| Multi-LFI via Hub (no N bank integrations) | Coverage = LFIs live on Hub |
| Familiar fintech GTM | Consent UX is regulated (no password scrape) |
| Upside vs classic Plaid: CoP, insurance, FX, account opening | Cannot own institution connectivity |

**Positioning:** OpenMal as middleware for UAE fintechs and enterprises—not a replacement for Nebras Hub.

### Option B — OpenMal LFI enablement (aligns with Canadian CDB posture)

**What OpenMal builds:** Ozone Connect adapters, Consent Manager integration, conformance/assurance, observe/evidence—help LFIs meet Hub obligations.

| Strength | Constraint |
|---|---|
| Same “Assure → Trust/Consent → Connect” wedge as Canada | Competes with Hub vendor tooling & SIs |
| Reuses UAE as live reference architecture | Less “consumer brand” upside |
| Portable control-plane thinking to FDX markets | Revenue tied to FI programs, not app virality |

### Option C — OpenMal multi-market platform (recommended long-term shape)

```
        OpenMal canonical domain + consent state machine + developer UX
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
     UAE adapter     CA FDX adapter   US FDX adapter
   (Standards/Hub)    (FDX + CDB)      (FDX + 1033)
```

- **Portable OpenMal core:** accounts, balances, transactions, identity, permission clusters, consent lifecycle, multi-FI orchestration.  
- **Non-portable adapters:** auth, trust/directory, transport, resource paths, payment initiation rules, licensing.

---

## 8. Portability: UAE ↔ Canada / US FDX

### Highly portable

- Account aggregation concepts (AIS)  
- Permissioned data clusters (map UAE `ReadBalances` / `ReadTransactions*` ↔ FDX permission sets)  
- Consent lifecycle: create → authorize → active → revoke/expire  
- Multi-institution product facade  
- Canonical Account / Balance / Transaction / Party models inside *your* platform  
- Webhook / event product patterns  

### Partially portable (mapping layer)

- Field names and payload nesting (OBIE-like `Data/Links/Meta` vs FDX resources)  
- Account identifiers (UAE schemes / IBAN-like vs US routing/account vs Canadian bank IDs)  
- Money, currency, datetime conventions  
- Payments: UAE PIS + CoP are first-class; FDX is stronger on **data sharing**; initiation is market-specific  
- Insurance / ATM / FX / account opening: UAE-heavy, weak FDX analogues  

### Not portable (rebuild per market)

| Concern | UAE | Canada / US |
|---|---|---|
| Connectivity | Mandatory API Hub | Often direct FDX (or exchange) to FI |
| Auth | PAR/RAR + Hub + LFI channel | FDX / OAuth-style program auth |
| Trust | AlTareq / Nebras directory | FDX org + local accreditation |
| Consent APIs | Consent Manager + Ozone events | FDX grant/consent models |
| Spec artifacts | These Nebras OpenAPI files | FDX API specs (separate codegen) |
| Licensing | UAE TPP / LFI Open Finance rules | CDB accreditation / US consumer-permissioned banking |

**Implication for Canada strategy docs:** Keep using UAE as **modular trust + hub + consent precedent**. Do **not** assume UAE OpenAPI clients or Ozone Connect drop into an FDX bank. First-year Canadian economics stay on **read-only data exchange + assurance**, with payments as a later option—consistent with existing executive brief.

---

## 9. Build implications (if pursuing UAE)

### Minimum viable OpenMal UAE slice (TPP)

1. TPP enrollment + mTLS / directory participation  
2. Authorization endpoints (PAR + token)  
3. Account-access consent + AIS reads (accounts, balances, transactions)  
4. Consent status sync + webhook delivery to your customers  
5. Sandbox / conformance against Hub test suites  
6. Developer API that **hides** Hub/RAR detail behind your canonical model  

### LFI-side wedge (if selling to banks)

1. Ozone Connect health + consent events/actions  
2. Consent Manager PATCH flows (authorize / revoke / account binding)  
3. Bank data sharing + (later) service initiation  
4. Assure/observe evidence pack (maps cleanly to Canadian Assure module)

### Explicit non-goals for v1

- Replacing the national Hub  
- Screen scraping or credential vaulting  
- Assuming US-style “Link with bank password” UX  
- Coupling Canadian FDX delivery to UAE YAML codegen  

---

## 10. Decision frame

| If the goal is… | Then… |
|---|---|
| Enter **Canada** with bank buyers | Stick to Assure-first CDB strategy; treat UAE as reference, not product SKU. |
| Enter **UAE** as fintech infra | Pursue Option A (TPP platform) or B (LFI enablement); specs on `main` are sufficient to design. |
| Build **multi-market Open Finance** | Invest in canonical domain + adapters; UAE Hub and FDX are two adapters, one product brain. |
| “Replace Plaid globally” from these files alone | **No** — these files unlock UAE Hub participation; FDX and licensing are separate markets. |

---

## 11. Source references

- Nebras / UAE Open Finance API specs repo: `api-specs` → `dist/{standards,api-hub,ozone-connect}/`  
- Consent Manager: `dist/api-hub/v2.1.x/uae-api-hub-consent-manager-openapi.yaml`  
- Consent events/actions: `dist/ozone-connect/v2.1.x/uae-ozone-connect-consent-events-actions-openapi.yaml`  
- Repo README: three-surface model, Hub mediation, versioning/errata rules  
- Companion strategy: Canadian Open Finance executive + architecture briefs in this folder  

---

## 12. Changelog

| Version | Date | Notes |
|---|---|---|
| 1.0 | 2026-11-30 | Initial brief from live review of Nebras `api-specs` (v2.1 line) and product/portability discussion. |
