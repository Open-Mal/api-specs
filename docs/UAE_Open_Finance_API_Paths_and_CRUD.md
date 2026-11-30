# OpenMal — UAE Open Finance API Paths & CRUD Operations

**Product:** OpenMal  
**Source:** Nebras `api-specs` `dist/` (v2.1 line)  
**Generated:** 2026-11-30

HTTP methods mapped to CRUD-style intent: `GET`=Read, `POST`=Create/Action, `PUT`=Replace, `PATCH`=Partial update, `DELETE`=Delete.

**Aggregate (all listed files including errata re-lists):** 295 path entries · 370 operations.

> Standards errata folders list only the files that **supersede** the base `v2.1` specs for those APIs. Errata paths are re-listed so you can see the authoritative surface for those APIs.

## Standards (TPP → API Hub)

`dist/standards/v2.1/`

### UAE Account Information API (`uae-account-information-openapi.yaml`)

- Paths: **14**
- Operations: **15**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `GET` | Read | `/account-access-consents` | Retrieve Bank Data Sharing Consents by BaseConsentId | `GetAccountAccessConsentsByBaseConsentId` |
| `GET` | Read | `/account-access-consents/{ConsentId}` | Retrieve Bank Data Sharing Consent by ConsentId | `GetAccountAccessConsentsConsentId` |
| `PATCH` | Update (partial) | `/account-access-consents/{ConsentId}` | Patch Consent | `PatchAccountAccessConsentsConsentId` |
| `GET` | Read | `/accounts` | Get Accounts | `GetAccounts` |
| `GET` | Read | `/accounts/{AccountId}` | Get an Account | `GetAccountsAccountId` |
| `GET` | Read | `/accounts/{AccountId}/balances` | Get Balances | `GetAccountsAccountIdBalances` |
| `GET` | Read | `/accounts/{AccountId}/beneficiaries` | Get Beneficiaries | `GetAccountsAccountIdBeneficiaries` |
| `GET` | Read | `/accounts/{AccountId}/direct-debits` | Get Direct Debits | `GetAccountsAccountIdDirectDebits` |
| `GET` | Read | `/accounts/{AccountId}/parties` | Get Parties for an Account | `PartiesByAccountId_read` |
| `GET` | Read | `/accounts/{AccountId}/product` | Get Product for an Account | `GetAccountsAccountIdProduct` |
| `GET` | Read | `/accounts/{AccountId}/scheduled-payments` | Get Scheduled Payments | `GetScheduledPayments` |
| `GET` | Read | `/accounts/{AccountId}/standing-orders` | Get Standing Orders | `GetAccountsAccountIdStandingOrders` |
| `GET` | Read | `/accounts/{AccountId}/statements` | Get Statements | `GetAccountAccountIdStatements` |
| `GET` | Read | `/accounts/{AccountId}/transactions` | Get Transactions | `GetAccountsAccountIdTransactions` |
| `GET` | Read | `/parties` | Get Parties | `Parties_read` |

<details><summary>Path index</summary>

- `/account-access-consents` — `GET`
- `/account-access-consents/{ConsentId}` — `GET`, `PATCH`
- `/accounts` — `GET`
- `/accounts/{AccountId}` — `GET`
- `/accounts/{AccountId}/balances` — `GET`
- `/accounts/{AccountId}/beneficiaries` — `GET`
- `/accounts/{AccountId}/direct-debits` — `GET`
- `/accounts/{AccountId}/parties` — `GET`
- `/accounts/{AccountId}/product` — `GET`
- `/accounts/{AccountId}/scheduled-payments` — `GET`
- `/accounts/{AccountId}/standing-orders` — `GET`
- `/accounts/{AccountId}/statements` — `GET`
- `/accounts/{AccountId}/transactions` — `GET`
- `/parties` — `GET`

</details>

### UAE Account Opening API (`uae-account-opening-service-initiation-openapi.yaml`)

- Paths: **3**
- Operations: **3**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `POST` | Create / Action | `/accounts` | Initiate account opening | `CreateAccount_signedRequest` |
| `GET` | Read | `/accounts/{AccountId}/status` | Retrieve the status of an account opening request | `Account_read` |
| `PATCH` | Update (partial) | `/accounts/{AccountId}/subscription` | Update the subscription for Event Notifications for a given Account Opening request | `UpdateWebhookSubscription_update` |

<details><summary>Path index</summary>

- `/accounts` — `POST`
- `/accounts/{AccountId}/status` — `GET`
- `/accounts/{AccountId}/subscription` — `PATCH`

</details>

### UAE ATM API (`uae-atm-openapi.yaml`)

- Paths: **1**
- Operations: **1**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `GET` | Read | `/atms` | Retrieve ATM | `getAtms` |

<details><summary>Path index</summary>

- `/atms` — `GET`

</details>

### UAE Authorization Endpoints API (`uae-authorization-endpoints-openapi.yaml`)

- Paths: **2**
- Operations: **2**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `POST` | Create / Action | `/par` | Pushed Authorization Request endpoint | `CreatePushedAuthorizationRequestV21` |
| `POST` | Create / Action | `/token` | Obtain an Access Token | `CreateAccessTokenRequestV21` |

<details><summary>Path index</summary>

- `/par` — `POST`
- `/token` — `POST`

</details>

### UAE Payment API (`uae-bank-initiation-openapi.yaml`)

- Paths: **9**
- Operations: **12**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `GET` | Read | `/file-payments` | Query for a Bulk/Batch PaymentId | `QueryFilePaymentResource` |
| `POST` | Create / Action | `/file-payments` | Create a Bulk/Batch Payment | `CreateFilePayment` |
| `GET` | Read | `/file-payments/{PaymentId}` | Retrieve a Bulk/Batch Payment | `RetrieveFilePayment` |
| `GET` | Read | `/file-payments/{PaymentId}/report` | Retrieve a Bulk/Batch Payment Report | `RetrieveFilePaymentReport` |
| `GET` | Read | `/payment-consents` | Retrieve Linked Payment Consents | `RetrievePaymentConsentsByBaseConsentId` |
| `GET` | Read | `/payment-consents/{ConsentId}` | Retrieve a Payment Consent | `RetrievePaymentConsent` |
| `PATCH` | Update (partial) | `/payment-consents/{ConsentId}` | Modify a Payment Consent | `PatchPaymentConsent` |
| `POST` | Create / Action | `/payment-consents/{ConsentId}/file` | Upload Bulk/Batch Payment Instruction | `UploadFilePaymentConsent` |
| `GET` | Read | `/payment-consents/{ConsentId}/refund` | Retrieve Refund Details | `RetrievePaymentConsentRefund` |
| `GET` | Read | `/payments` | Query for a PaymentId | `QueryPaymentResource` |
| `POST` | Create / Action | `/payments` | Create a Payment | `CreatePayment` |
| `GET` | Read | `/payments/{PaymentId}` | Retrieve a Payment | `RetrievePayment` |

<details><summary>Path index</summary>

- `/file-payments` — `GET`, `POST`
- `/file-payments/{PaymentId}` — `GET`
- `/file-payments/{PaymentId}/report` — `GET`
- `/payment-consents` — `GET`
- `/payment-consents/{ConsentId}` — `GET`, `PATCH`
- `/payment-consents/{ConsentId}/file` — `POST`
- `/payment-consents/{ConsentId}/refund` — `GET`
- `/payments` — `GET`, `POST`
- `/payments/{PaymentId}` — `GET`

</details>

### UAE Confirmation of Payee API (`uae-confirmation-of-payee-openapi.yaml`)

- Paths: **2**
- Operations: **2**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `POST` | Create / Action | `/confirmation` | Confirm the account details are correct based on the parameters supplied | `ConfirmationOfPayeeConfirmation_signedConfirmationRequest` |
| `POST` | Create / Action | `/discovery` | Discover the LFI that will confirm the payee attributes | `ConfirmationOfPayeeDiscovery_signedDiscoveryRequest` |

<details><summary>Path index</summary>

- `/confirmation` — `POST`
- `/discovery` — `POST`

</details>

### UAE FX API (`uae-fx-service-initiation-openapi.yaml`)

- Paths: **3**
- Operations: **4**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `POST` | Create / Action | `/fx-quotes` | Create an FX quote | `CreateFxQuote_unsignedRequest_CreateFxQuote_signedRequest` |
| `GET` | Read | `/fx-quotes/{FxQuoteId}` | Retrieve an FX quote | `FxQuote_read` |
| `PATCH` | Update (partial) | `/fx-quotes/{FxQuoteId}` | Update an FX quote status | `FxQuote_signedRequest` |
| `PATCH` | Update (partial) | `/fx-quotes/{FxQuoteId}/subscription` | Update the subscription for Event Notifications for a given FX Quote request | `UpdateWebhookSubscription_update` |

<details><summary>Path index</summary>

- `/fx-quotes` — `POST`
- `/fx-quotes/{FxQuoteId}` — `GET`, `PATCH`
- `/fx-quotes/{FxQuoteId}/subscription` — `PATCH`

</details>

### UAE Insurance API (`uae-insurance-openapi.yaml`)

- Paths: **37**
- Operations: **52**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `GET` | Read | `/employment-insurance-policies` | Retrieve employment insurance policies | `EmploymentInsurancePolicies_list` |
| `POST` | Create / Action | `/employment-insurance-policies` | Create an employment insurance policy from a quote | `EmploymentInsuranceCreatePolicy_signedRequest` |
| `GET` | Read | `/employment-insurance-policies/{InsurancePolicyId}` | Retrieve an employment insurance policy | `EmploymentInsurancePoliciesById_read` |
| `GET` | Read | `/employment-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve employment insurance policy payment details | `EmploymentInsurancePolicyByIdBankAccountDetails_read` |
| `POST` | Create / Action | `/employment-insurance-quotes` | Create an employment insurance quote | `CreateEmploymentInsuranceQuote_unsignedRequest_CreateEmploymentInsuranceQuote_signedRequest` |
| `GET` | Read | `/employment-insurance-quotes/{QuoteId}` | Retrieve an employment insurance quote | `EmploymentInsuranceGetQuoteByQuoteId_read` |
| `PATCH` | Update (partial) | `/employment-insurance-quotes/{QuoteId}` | Accept an employment insurance quote | `EmploymentInsuranceQuotePatch` |
| `GET` | Read | `/health-insurance-policies` | Retrieve health insurance policies | `HealthInsurancePolicies_list` |
| `POST` | Create / Action | `/health-insurance-policies` | Create a health insurance policy from a quote | `HealthInsuranceCreatePolicy_signedRequest` |
| `GET` | Read | `/health-insurance-policies/{InsurancePolicyId}` | Retrieve a health insurance policy | `HealthInsurancePoliciesById_read` |
| `GET` | Read | `/health-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve health insurance policy payment details | `HealthInsurancePolicyByIdBankAccountDetails_read` |
| `POST` | Create / Action | `/health-insurance-quotes` | Create a health insurance quote | `CreateHealthInsuranceQuoteUnsignedOperation_CreateHealthInsuranceQuoteSignedOperation` |
| `GET` | Read | `/health-insurance-quotes/{QuoteId}` | Retrieve a health insurance quote | `HealthInsuranceGetQuoteByQuoteId_read` |
| `PATCH` | Update (partial) | `/health-insurance-quotes/{QuoteId}` | Accept a health insurance quote | `HealthInsuranceQuotePatch` |
| `GET` | Read | `/home-insurance-policies` | Retrieve home insurance policies | `HomeInsurancePolicies_list` |
| `POST` | Create / Action | `/home-insurance-policies` | Create a home insurance policy from a quote | `HomeInsuranceCreatePolicy_signedRequest` |
| `GET` | Read | `/home-insurance-policies/{InsurancePolicyId}` | Retrieve a home insurance policy | `HomeInsurancePoliciesById_read` |
| `GET` | Read | `/home-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve home insurance policy payment details | `HomeInsurancePolicyByIdBankAccountDetails_read` |
| `POST` | Create / Action | `/home-insurance-quotes` | Create a home insurance quote | `CreateHomeInsuranceQuote_unsignedRequest_CreateHomeInsuranceQuote_signedRequest` |
| `GET` | Read | `/home-insurance-quotes/{QuoteId}` | Retrieve a home insurance quote | `HomeInsuranceGetQuoteByQuoteId_read` |
| `PATCH` | Update (partial) | `/home-insurance-quotes/{QuoteId}` | Accept a home insurance quote | `HomeInsuranceQuotePatch` |
| `GET` | Read | `/insurance-consents` | Retrieve consents by BaseConsentId | `InsuranceConsents_list` |
| `GET` | Read | `/insurance-consents/{ConsentId}` | Retrieve a consent | `InsuranceConsentsByConsentId_read` |
| `PATCH` | Update (partial) | `/insurance-consents/{ConsentId}` | Modify a consent | `InsuranceConsentsByConsentId_unsignedRequestBodyUpdate_InsuranceConsentsByConsentId_signedRequestBodyUpdate` |
| `GET` | Read | `/life-insurance-policies` | Retrieve life insurance policies | `LifeInsurancePolicies_list` |
| `POST` | Create / Action | `/life-insurance-policies` | Create a life insurance policy from a quote | `LifeInsuranceCreatePolicy_signedRequest` |
| `GET` | Read | `/life-insurance-policies/{InsurancePolicyId}` | Retrieve a life insurance policy | `LifeInsurancePoliciesById_read` |
| `GET` | Read | `/life-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve life insurance policy payment details | `LifeInsurancePolicyByIdBankAccountDetails_read` |
| `POST` | Create / Action | `/life-insurance-quotes` | Create a life insurance quote | `CreateLifeInsuranceQuote_unsignedRequest_CreateLifeInsuranceQuote_signedRequest` |
| `GET` | Read | `/life-insurance-quotes/{QuoteId}` | Retrieve a life insurance quote | `LifeInsuranceGetQuoteByQuoteId_read` |
| `PATCH` | Update (partial) | `/life-insurance-quotes/{QuoteId}` | Accept a life insurance quote | `LifeInsuranceQuotePatch` |
| `GET` | Read | `/motor-insurance-policies` | Retrieve motor insurance policies | `MotorInsurancePolicies_list` |
| `POST` | Create / Action | `/motor-insurance-policies` | Create a motor insurance policy from a quote | `MotorInsuranceCreatePolicy_signedRequest` |
| `GET` | Read | `/motor-insurance-policies/{InsurancePolicyId}` | Retrieve a motor insurance policy | `MotorInsurancePoliciesById_read` |
| `GET` | Read | `/motor-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve motor insurance policy payment details | `MotorInsurancePolicyByIdBankAccountDetails_read` |
| `POST` | Create / Action | `/motor-insurance-quotes` | Create a motor insurance quote | `CreateMotorInsuranceQuote_unsignedRequest_CreateMotorInsuranceQuote_signedRequest` |
| `GET` | Read | `/motor-insurance-quotes/{QuoteId}` | Retrieve a motor insurance quote | `MotorInsuranceGetQuoteByQuoteId_read` |
| `PATCH` | Update (partial) | `/motor-insurance-quotes/{QuoteId}` | Accept a motor insurance quote | `MotorInsuranceQuotePatch` |
| `GET` | Read | `/renters-insurance-policies` | Retrieve renters insurance policies | `RentersInsurancePolicies_list` |
| `POST` | Create / Action | `/renters-insurance-policies` | Create a renters insurance policy from a quote | `RentersInsuranceCreatePolicy_signedRequest` |
| `GET` | Read | `/renters-insurance-policies/{InsurancePolicyId}` | Retrieve a renters insurance policy | `RentersInsurancePoliciesById_read` |
| `GET` | Read | `/renters-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve renters insurance policy payment details | `RentersInsurancePolicyByIdBankAccountDetails_read` |
| `POST` | Create / Action | `/renters-insurance-quotes` | Create a renters insurance quote | `CreateRentersInsuranceQuote_unsignedRequest_CreateRentersInsuranceQuote_signedRequest` |
| `GET` | Read | `/renters-insurance-quotes/{QuoteId}` | Retrieve a renters insurance quote | `RentersInsuranceGetQuoteByQuoteId_read` |
| `PATCH` | Update (partial) | `/renters-insurance-quotes/{QuoteId}` | Accept a renters insurance quote | `RentersInsuranceQuotePatch` |
| `GET` | Read | `/travel-insurance-policies` | Retrieve travel insurance policies | `TravelInsurancePolicies_list` |
| `POST` | Create / Action | `/travel-insurance-policies` | Create a travel insurance policy from a quote | `TravelInsuranceCreatePolicy_signedRequest` |
| `GET` | Read | `/travel-insurance-policies/{InsurancePolicyId}` | Retrieve a travel insurance policy | `TravelInsurancePoliciesById_read` |
| `GET` | Read | `/travel-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve travel insurance policy payment details | `TravelInsurancePolicyByIdBankAccountDetails_read` |
| `POST` | Create / Action | `/travel-insurance-quotes` | Create a travel insurance quote | `CreateTravelInsuranceQuote_unsignedRequest_CreateTravelInsuranceQuote_signedRequest` |
| `GET` | Read | `/travel-insurance-quotes/{QuoteId}` | Retrieve a travel insurance quote | `TravelInsuranceGetQuoteByQuoteId_read` |
| `PATCH` | Update (partial) | `/travel-insurance-quotes/{QuoteId}` | Accept a travel insurance quote | `TravelInsuranceQuotePatch` |

<details><summary>Path index</summary>

- `/employment-insurance-policies` — `GET`, `POST`
- `/employment-insurance-policies/{InsurancePolicyId}` — `GET`
- `/employment-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/employment-insurance-quotes` — `POST`
- `/employment-insurance-quotes/{QuoteId}` — `GET`, `PATCH`
- `/health-insurance-policies` — `GET`, `POST`
- `/health-insurance-policies/{InsurancePolicyId}` — `GET`
- `/health-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/health-insurance-quotes` — `POST`
- `/health-insurance-quotes/{QuoteId}` — `GET`, `PATCH`
- `/home-insurance-policies` — `GET`, `POST`
- `/home-insurance-policies/{InsurancePolicyId}` — `GET`
- `/home-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/home-insurance-quotes` — `POST`
- `/home-insurance-quotes/{QuoteId}` — `GET`, `PATCH`
- `/insurance-consents` — `GET`
- `/insurance-consents/{ConsentId}` — `GET`, `PATCH`
- `/life-insurance-policies` — `GET`, `POST`
- `/life-insurance-policies/{InsurancePolicyId}` — `GET`
- `/life-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/life-insurance-quotes` — `POST`
- `/life-insurance-quotes/{QuoteId}` — `GET`, `PATCH`
- `/motor-insurance-policies` — `GET`, `POST`
- `/motor-insurance-policies/{InsurancePolicyId}` — `GET`
- `/motor-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/motor-insurance-quotes` — `POST`
- `/motor-insurance-quotes/{QuoteId}` — `GET`, `PATCH`
- `/renters-insurance-policies` — `GET`, `POST`
- `/renters-insurance-policies/{InsurancePolicyId}` — `GET`
- `/renters-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/renters-insurance-quotes` — `POST`
- `/renters-insurance-quotes/{QuoteId}` — `GET`, `PATCH`
- `/travel-insurance-policies` — `GET`, `POST`
- `/travel-insurance-policies/{InsurancePolicyId}` — `GET`
- `/travel-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/travel-insurance-quotes` — `POST`
- `/travel-insurance-quotes/{QuoteId}` — `GET`, `PATCH`

</details>

### UAE Product API (`uae-product-openapi.yaml`)

- Paths: **2**
- Operations: **2**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `POST` | Create / Action | `/leads` | Create a Lead | `CreateLead` |
| `GET` | Read | `/products` | Retrieve Products | `GetProducts` |

<details><summary>Path index</summary>

- `/leads` — `POST`
- `/products` — `GET`

</details>

### UAE Webhook Template (`uae-webhook-template-openapi.yaml`)

- Paths: **1**
- Operations: **1**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `POST` | Create / Action | `/` | Event Notification Template | `UnsignedEventNotificationPayload_SignedEventNotificationPayload` |

<details><summary>Path index</summary>

- `/` — `POST`

</details>

## Standards errata v2.1-errata1

`dist/standards/v2.1-errata1/`

### UAE FX API (`uae-fx-service-initiation-openapi.yaml`)

- Paths: **3**
- Operations: **4**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `POST` | Create / Action | `/fx-quotes` | Create an FX quote | `CreateFxQuote_unsignedRequest_CreateFxQuote_signedRequest` |
| `GET` | Read | `/fx-quotes/{FxQuoteId}` | Retrieve an FX quote | `FxQuote_read` |
| `PATCH` | Update (partial) | `/fx-quotes/{FxQuoteId}` | Update an FX quote status | `FxQuote_signedRequest` |
| `PATCH` | Update (partial) | `/fx-quotes/{FxQuoteId}/subscription` | Update the subscription for Event Notifications for a given FX Quote request | `UpdateWebhookSubscription_update` |

<details><summary>Path index</summary>

- `/fx-quotes` — `POST`
- `/fx-quotes/{FxQuoteId}` — `GET`, `PATCH`
- `/fx-quotes/{FxQuoteId}/subscription` — `PATCH`

</details>

### UAE Insurance API (`uae-insurance-openapi.yaml`)

- Paths: **37**
- Operations: **52**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `GET` | Read | `/employment-insurance-policies` | Retrieve employment insurance policies | `EmploymentInsurancePolicies_list` |
| `POST` | Create / Action | `/employment-insurance-policies` | Create an employment insurance policy from a quote | `EmploymentInsuranceCreatePolicy_signedRequest` |
| `GET` | Read | `/employment-insurance-policies/{InsurancePolicyId}` | Retrieve an employment insurance policy | `EmploymentInsurancePoliciesById_read` |
| `GET` | Read | `/employment-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve employment insurance policy payment details | `EmploymentInsurancePolicyByIdBankAccountDetails_read` |
| `POST` | Create / Action | `/employment-insurance-quotes` | Create an employment insurance quote | `CreateEmploymentInsuranceQuote_unsignedRequest_CreateEmploymentInsuranceQuote_signedRequest` |
| `GET` | Read | `/employment-insurance-quotes/{QuoteId}` | Retrieve an employment insurance quote | `EmploymentInsuranceGetQuoteByQuoteId_read` |
| `PATCH` | Update (partial) | `/employment-insurance-quotes/{QuoteId}` | Accept an employment insurance quote | `EmploymentInsuranceQuotePatch` |
| `GET` | Read | `/health-insurance-policies` | Retrieve health insurance policies | `HealthInsurancePolicies_list` |
| `POST` | Create / Action | `/health-insurance-policies` | Create a health insurance policy from a quote | `HealthInsuranceCreatePolicy_signedRequest` |
| `GET` | Read | `/health-insurance-policies/{InsurancePolicyId}` | Retrieve a health insurance policy | `HealthInsurancePoliciesById_read` |
| `GET` | Read | `/health-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve health insurance policy payment details | `HealthInsurancePolicyByIdBankAccountDetails_read` |
| `POST` | Create / Action | `/health-insurance-quotes` | Create a health insurance quote | `CreateHealthInsuranceQuoteUnsignedOperation_CreateHealthInsuranceQuoteSignedOperation` |
| `GET` | Read | `/health-insurance-quotes/{QuoteId}` | Retrieve a health insurance quote | `HealthInsuranceGetQuoteByQuoteId_read` |
| `PATCH` | Update (partial) | `/health-insurance-quotes/{QuoteId}` | Accept a health insurance quote | `HealthInsuranceQuotePatch` |
| `GET` | Read | `/home-insurance-policies` | Retrieve home insurance policies | `HomeInsurancePolicies_list` |
| `POST` | Create / Action | `/home-insurance-policies` | Create a home insurance policy from a quote | `HomeInsuranceCreatePolicy_signedRequest` |
| `GET` | Read | `/home-insurance-policies/{InsurancePolicyId}` | Retrieve a home insurance policy | `HomeInsurancePoliciesById_read` |
| `GET` | Read | `/home-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve home insurance policy payment details | `HomeInsurancePolicyByIdBankAccountDetails_read` |
| `POST` | Create / Action | `/home-insurance-quotes` | Create a home insurance quote | `CreateHomeInsuranceQuote_unsignedRequest_CreateHomeInsuranceQuote_signedRequest` |
| `GET` | Read | `/home-insurance-quotes/{QuoteId}` | Retrieve a home insurance quote | `HomeInsuranceGetQuoteByQuoteId_read` |
| `PATCH` | Update (partial) | `/home-insurance-quotes/{QuoteId}` | Accept a home insurance quote | `HomeInsuranceQuotePatch` |
| `GET` | Read | `/insurance-consents` | Retrieve consents by BaseConsentId | `InsuranceConsents_list` |
| `GET` | Read | `/insurance-consents/{ConsentId}` | Retrieve a consent | `InsuranceConsentsByConsentId_read` |
| `PATCH` | Update (partial) | `/insurance-consents/{ConsentId}` | Modify a consent | `InsuranceConsentsByConsentId_unsignedRequestBodyUpdate_InsuranceConsentsByConsentId_signedRequestBodyUpdate` |
| `GET` | Read | `/life-insurance-policies` | Retrieve life insurance policies | `LifeInsurancePolicies_list` |
| `POST` | Create / Action | `/life-insurance-policies` | Create a life insurance policy from a quote | `LifeInsuranceCreatePolicy_signedRequest` |
| `GET` | Read | `/life-insurance-policies/{InsurancePolicyId}` | Retrieve a life insurance policy | `LifeInsurancePoliciesById_read` |
| `GET` | Read | `/life-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve life insurance policy payment details | `LifeInsurancePolicyByIdBankAccountDetails_read` |
| `POST` | Create / Action | `/life-insurance-quotes` | Create a life insurance quote | `CreateLifeInsuranceQuote_unsignedRequest_CreateLifeInsuranceQuote_signedRequest` |
| `GET` | Read | `/life-insurance-quotes/{QuoteId}` | Retrieve a life insurance quote | `LifeInsuranceGetQuoteByQuoteId_read` |
| `PATCH` | Update (partial) | `/life-insurance-quotes/{QuoteId}` | Accept a life insurance quote | `LifeInsuranceQuotePatch` |
| `GET` | Read | `/motor-insurance-policies` | Retrieve motor insurance policies | `MotorInsurancePolicies_list` |
| `POST` | Create / Action | `/motor-insurance-policies` | Create a motor insurance policy from a quote | `MotorInsuranceCreatePolicy_signedRequest` |
| `GET` | Read | `/motor-insurance-policies/{InsurancePolicyId}` | Retrieve a motor insurance policy | `MotorInsurancePoliciesById_read` |
| `GET` | Read | `/motor-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve motor insurance policy payment details | `MotorInsurancePolicyByIdBankAccountDetails_read` |
| `POST` | Create / Action | `/motor-insurance-quotes` | Create a motor insurance quote | `CreateMotorInsuranceQuote_unsignedRequest_CreateMotorInsuranceQuote_signedRequest` |
| `GET` | Read | `/motor-insurance-quotes/{QuoteId}` | Retrieve a motor insurance quote | `MotorInsuranceGetQuoteByQuoteId_read` |
| `PATCH` | Update (partial) | `/motor-insurance-quotes/{QuoteId}` | Accept a motor insurance quote | `MotorInsuranceQuotePatch` |
| `GET` | Read | `/renters-insurance-policies` | Retrieve renters insurance policies | `RentersInsurancePolicies_list` |
| `POST` | Create / Action | `/renters-insurance-policies` | Create a renters insurance policy from a quote | `RentersInsuranceCreatePolicy_signedRequest` |
| `GET` | Read | `/renters-insurance-policies/{InsurancePolicyId}` | Retrieve a renters insurance policy | `RentersInsurancePoliciesById_read` |
| `GET` | Read | `/renters-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve renters insurance policy payment details | `RentersInsurancePolicyByIdBankAccountDetails_read` |
| `POST` | Create / Action | `/renters-insurance-quotes` | Create a renters insurance quote | `CreateRentersInsuranceQuote_unsignedRequest_CreateRentersInsuranceQuote_signedRequest` |
| `GET` | Read | `/renters-insurance-quotes/{QuoteId}` | Retrieve a renters insurance quote | `RentersInsuranceGetQuoteByQuoteId_read` |
| `PATCH` | Update (partial) | `/renters-insurance-quotes/{QuoteId}` | Accept a renters insurance quote | `RentersInsuranceQuotePatch` |
| `GET` | Read | `/travel-insurance-policies` | Retrieve travel insurance policies | `TravelInsurancePolicies_list` |
| `POST` | Create / Action | `/travel-insurance-policies` | Create a travel insurance policy from a quote | `TravelInsuranceCreatePolicy_signedRequest` |
| `GET` | Read | `/travel-insurance-policies/{InsurancePolicyId}` | Retrieve a travel insurance policy | `TravelInsurancePoliciesById_read` |
| `GET` | Read | `/travel-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve travel insurance policy payment details | `TravelInsurancePolicyByIdBankAccountDetails_read` |
| `POST` | Create / Action | `/travel-insurance-quotes` | Create a travel insurance quote | `CreateTravelInsuranceQuote_unsignedRequest_CreateTravelInsuranceQuote_signedRequest` |
| `GET` | Read | `/travel-insurance-quotes/{QuoteId}` | Retrieve a travel insurance quote | `TravelInsuranceGetQuoteByQuoteId_read` |
| `PATCH` | Update (partial) | `/travel-insurance-quotes/{QuoteId}` | Accept a travel insurance quote | `TravelInsuranceQuotePatch` |

<details><summary>Path index</summary>

- `/employment-insurance-policies` — `GET`, `POST`
- `/employment-insurance-policies/{InsurancePolicyId}` — `GET`
- `/employment-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/employment-insurance-quotes` — `POST`
- `/employment-insurance-quotes/{QuoteId}` — `GET`, `PATCH`
- `/health-insurance-policies` — `GET`, `POST`
- `/health-insurance-policies/{InsurancePolicyId}` — `GET`
- `/health-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/health-insurance-quotes` — `POST`
- `/health-insurance-quotes/{QuoteId}` — `GET`, `PATCH`
- `/home-insurance-policies` — `GET`, `POST`
- `/home-insurance-policies/{InsurancePolicyId}` — `GET`
- `/home-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/home-insurance-quotes` — `POST`
- `/home-insurance-quotes/{QuoteId}` — `GET`, `PATCH`
- `/insurance-consents` — `GET`
- `/insurance-consents/{ConsentId}` — `GET`, `PATCH`
- `/life-insurance-policies` — `GET`, `POST`
- `/life-insurance-policies/{InsurancePolicyId}` — `GET`
- `/life-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/life-insurance-quotes` — `POST`
- `/life-insurance-quotes/{QuoteId}` — `GET`, `PATCH`
- `/motor-insurance-policies` — `GET`, `POST`
- `/motor-insurance-policies/{InsurancePolicyId}` — `GET`
- `/motor-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/motor-insurance-quotes` — `POST`
- `/motor-insurance-quotes/{QuoteId}` — `GET`, `PATCH`
- `/renters-insurance-policies` — `GET`, `POST`
- `/renters-insurance-policies/{InsurancePolicyId}` — `GET`
- `/renters-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/renters-insurance-quotes` — `POST`
- `/renters-insurance-quotes/{QuoteId}` — `GET`, `PATCH`
- `/travel-insurance-policies` — `GET`, `POST`
- `/travel-insurance-policies/{InsurancePolicyId}` — `GET`
- `/travel-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/travel-insurance-quotes` — `POST`
- `/travel-insurance-quotes/{QuoteId}` — `GET`, `PATCH`

</details>

## Standards errata v2.1-errata2

`dist/standards/v2.1-errata2/`

### UAE Account Information API (`uae-account-information-openapi.yaml`)

- Paths: **14**
- Operations: **15**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `GET` | Read | `/account-access-consents` | Retrieve Bank Data Sharing Consents by BaseConsentId | `GetAccountAccessConsentsByBaseConsentId` |
| `GET` | Read | `/account-access-consents/{ConsentId}` | Retrieve Bank Data Sharing Consent by ConsentId | `GetAccountAccessConsentsConsentId` |
| `PATCH` | Update (partial) | `/account-access-consents/{ConsentId}` | Patch Consent | `PatchAccountAccessConsentsConsentId` |
| `GET` | Read | `/accounts` | Get Accounts | `GetAccounts` |
| `GET` | Read | `/accounts/{AccountId}` | Get an Account | `GetAccountsAccountId` |
| `GET` | Read | `/accounts/{AccountId}/balances` | Get Balances | `GetAccountsAccountIdBalances` |
| `GET` | Read | `/accounts/{AccountId}/beneficiaries` | Get Beneficiaries | `GetAccountsAccountIdBeneficiaries` |
| `GET` | Read | `/accounts/{AccountId}/direct-debits` | Get Direct Debits | `GetAccountsAccountIdDirectDebits` |
| `GET` | Read | `/accounts/{AccountId}/parties` | Get Parties for an Account | `PartiesByAccountId_read` |
| `GET` | Read | `/accounts/{AccountId}/product` | Get Product for an Account | `GetAccountsAccountIdProduct` |
| `GET` | Read | `/accounts/{AccountId}/scheduled-payments` | Get Scheduled Payments | `GetScheduledPayments` |
| `GET` | Read | `/accounts/{AccountId}/standing-orders` | Get Standing Orders | `GetAccountsAccountIdStandingOrders` |
| `GET` | Read | `/accounts/{AccountId}/statements` | Get Statements | `GetAccountAccountIdStatements` |
| `GET` | Read | `/accounts/{AccountId}/transactions` | Get Transactions | `GetAccountsAccountIdTransactions` |
| `GET` | Read | `/parties` | Get Parties | `Parties_read` |

<details><summary>Path index</summary>

- `/account-access-consents` — `GET`
- `/account-access-consents/{ConsentId}` — `GET`, `PATCH`
- `/accounts` — `GET`
- `/accounts/{AccountId}` — `GET`
- `/accounts/{AccountId}/balances` — `GET`
- `/accounts/{AccountId}/beneficiaries` — `GET`
- `/accounts/{AccountId}/direct-debits` — `GET`
- `/accounts/{AccountId}/parties` — `GET`
- `/accounts/{AccountId}/product` — `GET`
- `/accounts/{AccountId}/scheduled-payments` — `GET`
- `/accounts/{AccountId}/standing-orders` — `GET`
- `/accounts/{AccountId}/statements` — `GET`
- `/accounts/{AccountId}/transactions` — `GET`
- `/parties` — `GET`

</details>

### UAE Authorization Endpoints API (`uae-authorization-endpoints-openapi.yaml`)

- Paths: **2**
- Operations: **2**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `POST` | Create / Action | `/par` | Pushed Authorization Request endpoint | `CreatePushedAuthorizationRequestV21` |
| `POST` | Create / Action | `/token` | Obtain an Access Token | `CreateAccessTokenRequestV21` |

<details><summary>Path index</summary>

- `/par` — `POST`
- `/token` — `POST`

</details>

### UAE Payment API (`uae-bank-initiation-openapi.yaml`)

- Paths: **9**
- Operations: **12**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `GET` | Read | `/file-payments` | Query for a Bulk/Batch PaymentId | `QueryFilePaymentResource` |
| `POST` | Create / Action | `/file-payments` | Create a Bulk/Batch Payment | `CreateFilePayment` |
| `GET` | Read | `/file-payments/{PaymentId}` | Retrieve a Bulk/Batch Payment | `RetrieveFilePayment` |
| `GET` | Read | `/file-payments/{PaymentId}/report` | Retrieve a Bulk/Batch Payment Report | `RetrieveFilePaymentReport` |
| `GET` | Read | `/payment-consents` | Retrieve Linked Payment Consents | `RetrievePaymentConsentsByBaseConsentId` |
| `GET` | Read | `/payment-consents/{ConsentId}` | Retrieve a Payment Consent | `RetrievePaymentConsent` |
| `PATCH` | Update (partial) | `/payment-consents/{ConsentId}` | Modify a Payment Consent | `PatchPaymentConsent` |
| `POST` | Create / Action | `/payment-consents/{ConsentId}/file` | Upload Bulk/Batch Payment Instruction | `UploadFilePaymentConsent` |
| `GET` | Read | `/payment-consents/{ConsentId}/refund` | Retrieve Refund Details | `RetrievePaymentConsentRefund` |
| `GET` | Read | `/payments` | Query for a PaymentId | `QueryPaymentResource` |
| `POST` | Create / Action | `/payments` | Create a Payment | `CreatePayment` |
| `GET` | Read | `/payments/{PaymentId}` | Retrieve a Payment | `RetrievePayment` |

<details><summary>Path index</summary>

- `/file-payments` — `GET`, `POST`
- `/file-payments/{PaymentId}` — `GET`
- `/file-payments/{PaymentId}/report` — `GET`
- `/payment-consents` — `GET`
- `/payment-consents/{ConsentId}` — `GET`, `PATCH`
- `/payment-consents/{ConsentId}/file` — `POST`
- `/payment-consents/{ConsentId}/refund` — `GET`
- `/payments` — `GET`, `POST`
- `/payments/{PaymentId}` — `GET`

</details>

### UAE Confirmation of Payee API (`uae-confirmation-of-payee-openapi.yaml`)

- Paths: **2**
- Operations: **2**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `POST` | Create / Action | `/confirmation` | Confirm the account details are correct based on the parameters supplied | `ConfirmationOfPayeeConfirmation_signedConfirmationRequest` |
| `POST` | Create / Action | `/discovery` | Discover the LFI that will confirm the payee attributes | `ConfirmationOfPayeeDiscovery_signedDiscoveryRequest` |

<details><summary>Path index</summary>

- `/confirmation` — `POST`
- `/discovery` — `POST`

</details>

### UAE Webhook Template (`uae-webhook-template-openapi.yaml`)

- Paths: **1**
- Operations: **1**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `POST` | Create / Action | `/` | Event Notification Template | `UnsignedEventNotificationPayload_SignedEventNotificationPayload` |

<details><summary>Path index</summary>

- `/` — `POST`

</details>

## Standards errata v2.1-errata3

`dist/standards/v2.1-errata3/`

### UAE Authorization Endpoints API (`uae-authorization-endpoints-openapi.yaml`)

- Paths: **2**
- Operations: **2**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `POST` | Create / Action | `/par` | Pushed Authorization Request endpoint | `CreatePushedAuthorizationRequestV21` |
| `POST` | Create / Action | `/token` | Obtain an Access Token | `CreateAccessTokenRequestV21` |

<details><summary>Path index</summary>

- `/par` — `POST`
- `/token` — `POST`

</details>

### UAE Payment API (`uae-bank-initiation-openapi.yaml`)

- Paths: **9**
- Operations: **12**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `GET` | Read | `/file-payments` | Query for a Bulk/Batch PaymentId | `QueryFilePaymentResource` |
| `POST` | Create / Action | `/file-payments` | Create a Bulk/Batch Payment | `CreateFilePayment` |
| `GET` | Read | `/file-payments/{PaymentId}` | Retrieve a Bulk/Batch Payment | `RetrieveFilePayment` |
| `GET` | Read | `/file-payments/{PaymentId}/report` | Retrieve a Bulk/Batch Payment Report | `RetrieveFilePaymentReport` |
| `GET` | Read | `/payment-consents` | Retrieve Linked Payment Consents | `RetrievePaymentConsentsByBaseConsentId` |
| `GET` | Read | `/payment-consents/{ConsentId}` | Retrieve a Payment Consent | `RetrievePaymentConsent` |
| `PATCH` | Update (partial) | `/payment-consents/{ConsentId}` | Modify a Payment Consent | `PatchPaymentConsent` |
| `POST` | Create / Action | `/payment-consents/{ConsentId}/file` | Upload Bulk/Batch Payment Instruction | `UploadFilePaymentConsent` |
| `GET` | Read | `/payment-consents/{ConsentId}/refund` | Retrieve Refund Details | `RetrievePaymentConsentRefund` |
| `GET` | Read | `/payments` | Query for a PaymentId | `QueryPaymentResource` |
| `POST` | Create / Action | `/payments` | Create a Payment | `CreatePayment` |
| `GET` | Read | `/payments/{PaymentId}` | Retrieve a Payment | `RetrievePayment` |

<details><summary>Path index</summary>

- `/file-payments` — `GET`, `POST`
- `/file-payments/{PaymentId}` — `GET`
- `/file-payments/{PaymentId}/report` — `GET`
- `/payment-consents` — `GET`
- `/payment-consents/{ConsentId}` — `GET`, `PATCH`
- `/payment-consents/{ConsentId}/file` — `POST`
- `/payment-consents/{ConsentId}/refund` — `GET`
- `/payments` — `GET`, `POST`
- `/payments/{PaymentId}` — `GET`

</details>

### UAE Insurance API (`uae-insurance-openapi.yaml`)

- Paths: **37**
- Operations: **52**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `GET` | Read | `/employment-insurance-policies` | Retrieve employment insurance policies | `EmploymentInsurancePolicies_list` |
| `POST` | Create / Action | `/employment-insurance-policies` | Create an employment insurance policy from a quote | `EmploymentInsuranceCreatePolicy_signedRequest` |
| `GET` | Read | `/employment-insurance-policies/{InsurancePolicyId}` | Retrieve an employment insurance policy | `EmploymentInsurancePoliciesById_read` |
| `GET` | Read | `/employment-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve employment insurance policy payment details | `EmploymentInsurancePolicyByIdBankAccountDetails_read` |
| `POST` | Create / Action | `/employment-insurance-quotes` | Create an employment insurance quote | `CreateEmploymentInsuranceQuote_unsignedRequest_CreateEmploymentInsuranceQuote_signedRequest` |
| `GET` | Read | `/employment-insurance-quotes/{QuoteId}` | Retrieve an employment insurance quote | `EmploymentInsuranceGetQuoteByQuoteId_read` |
| `PATCH` | Update (partial) | `/employment-insurance-quotes/{QuoteId}` | Accept an employment insurance quote | `EmploymentInsuranceQuotePatch` |
| `GET` | Read | `/health-insurance-policies` | Retrieve health insurance policies | `HealthInsurancePolicies_list` |
| `POST` | Create / Action | `/health-insurance-policies` | Create a health insurance policy from a quote | `HealthInsuranceCreatePolicy_signedRequest` |
| `GET` | Read | `/health-insurance-policies/{InsurancePolicyId}` | Retrieve a health insurance policy | `HealthInsurancePoliciesById_read` |
| `GET` | Read | `/health-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve health insurance policy payment details | `HealthInsurancePolicyByIdBankAccountDetails_read` |
| `POST` | Create / Action | `/health-insurance-quotes` | Create a health insurance quote | `CreateHealthInsuranceQuoteUnsignedOperation_CreateHealthInsuranceQuoteSignedOperation` |
| `GET` | Read | `/health-insurance-quotes/{QuoteId}` | Retrieve a health insurance quote | `HealthInsuranceGetQuoteByQuoteId_read` |
| `PATCH` | Update (partial) | `/health-insurance-quotes/{QuoteId}` | Accept a health insurance quote | `HealthInsuranceQuotePatch` |
| `GET` | Read | `/home-insurance-policies` | Retrieve home insurance policies | `HomeInsurancePolicies_list` |
| `POST` | Create / Action | `/home-insurance-policies` | Create a home insurance policy from a quote | `HomeInsuranceCreatePolicy_signedRequest` |
| `GET` | Read | `/home-insurance-policies/{InsurancePolicyId}` | Retrieve a home insurance policy | `HomeInsurancePoliciesById_read` |
| `GET` | Read | `/home-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve home insurance policy payment details | `HomeInsurancePolicyByIdBankAccountDetails_read` |
| `POST` | Create / Action | `/home-insurance-quotes` | Create a home insurance quote | `CreateHomeInsuranceQuote_unsignedRequest_CreateHomeInsuranceQuote_signedRequest` |
| `GET` | Read | `/home-insurance-quotes/{QuoteId}` | Retrieve a home insurance quote | `HomeInsuranceGetQuoteByQuoteId_read` |
| `PATCH` | Update (partial) | `/home-insurance-quotes/{QuoteId}` | Accept a home insurance quote | `HomeInsuranceQuotePatch` |
| `GET` | Read | `/insurance-consents` | Retrieve consents by BaseConsentId | `InsuranceConsents_list` |
| `GET` | Read | `/insurance-consents/{ConsentId}` | Retrieve a consent | `InsuranceConsentsByConsentId_read` |
| `PATCH` | Update (partial) | `/insurance-consents/{ConsentId}` | Modify a consent | `InsuranceConsentsByConsentId_unsignedRequestBodyUpdate_InsuranceConsentsByConsentId_signedRequestBodyUpdate` |
| `GET` | Read | `/life-insurance-policies` | Retrieve life insurance policies | `LifeInsurancePolicies_list` |
| `POST` | Create / Action | `/life-insurance-policies` | Create a life insurance policy from a quote | `LifeInsuranceCreatePolicy_signedRequest` |
| `GET` | Read | `/life-insurance-policies/{InsurancePolicyId}` | Retrieve a life insurance policy | `LifeInsurancePoliciesById_read` |
| `GET` | Read | `/life-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve life insurance policy payment details | `LifeInsurancePolicyByIdBankAccountDetails_read` |
| `POST` | Create / Action | `/life-insurance-quotes` | Create a life insurance quote | `CreateLifeInsuranceQuote_unsignedRequest_CreateLifeInsuranceQuote_signedRequest` |
| `GET` | Read | `/life-insurance-quotes/{QuoteId}` | Retrieve a life insurance quote | `LifeInsuranceGetQuoteByQuoteId_read` |
| `PATCH` | Update (partial) | `/life-insurance-quotes/{QuoteId}` | Accept a life insurance quote | `LifeInsuranceQuotePatch` |
| `GET` | Read | `/motor-insurance-policies` | Retrieve motor insurance policies | `MotorInsurancePolicies_list` |
| `POST` | Create / Action | `/motor-insurance-policies` | Create a motor insurance policy from a quote | `MotorInsuranceCreatePolicy_signedRequest` |
| `GET` | Read | `/motor-insurance-policies/{InsurancePolicyId}` | Retrieve a motor insurance policy | `MotorInsurancePoliciesById_read` |
| `GET` | Read | `/motor-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve motor insurance policy payment details | `MotorInsurancePolicyByIdBankAccountDetails_read` |
| `POST` | Create / Action | `/motor-insurance-quotes` | Create a motor insurance quote | `CreateMotorInsuranceQuote_unsignedRequest_CreateMotorInsuranceQuote_signedRequest` |
| `GET` | Read | `/motor-insurance-quotes/{QuoteId}` | Retrieve a motor insurance quote | `MotorInsuranceGetQuoteByQuoteId_read` |
| `PATCH` | Update (partial) | `/motor-insurance-quotes/{QuoteId}` | Accept a motor insurance quote | `MotorInsuranceQuotePatch` |
| `GET` | Read | `/renters-insurance-policies` | Retrieve renters insurance policies | `RentersInsurancePolicies_list` |
| `POST` | Create / Action | `/renters-insurance-policies` | Create a renters insurance policy from a quote | `RentersInsuranceCreatePolicy_signedRequest` |
| `GET` | Read | `/renters-insurance-policies/{InsurancePolicyId}` | Retrieve a renters insurance policy | `RentersInsurancePoliciesById_read` |
| `GET` | Read | `/renters-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve renters insurance policy payment details | `RentersInsurancePolicyByIdBankAccountDetails_read` |
| `POST` | Create / Action | `/renters-insurance-quotes` | Create a renters insurance quote | `CreateRentersInsuranceQuote_unsignedRequest_CreateRentersInsuranceQuote_signedRequest` |
| `GET` | Read | `/renters-insurance-quotes/{QuoteId}` | Retrieve a renters insurance quote | `RentersInsuranceGetQuoteByQuoteId_read` |
| `PATCH` | Update (partial) | `/renters-insurance-quotes/{QuoteId}` | Accept a renters insurance quote | `RentersInsuranceQuotePatch` |
| `GET` | Read | `/travel-insurance-policies` | Retrieve travel insurance policies | `TravelInsurancePolicies_list` |
| `POST` | Create / Action | `/travel-insurance-policies` | Create a travel insurance policy from a quote | `TravelInsuranceCreatePolicy_signedRequest` |
| `GET` | Read | `/travel-insurance-policies/{InsurancePolicyId}` | Retrieve a travel insurance policy | `TravelInsurancePoliciesById_read` |
| `GET` | Read | `/travel-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve travel insurance policy payment details | `TravelInsurancePolicyByIdBankAccountDetails_read` |
| `POST` | Create / Action | `/travel-insurance-quotes` | Create a travel insurance quote | `CreateTravelInsuranceQuote_unsignedRequest_CreateTravelInsuranceQuote_signedRequest` |
| `GET` | Read | `/travel-insurance-quotes/{QuoteId}` | Retrieve a travel insurance quote | `TravelInsuranceGetQuoteByQuoteId_read` |
| `PATCH` | Update (partial) | `/travel-insurance-quotes/{QuoteId}` | Accept a travel insurance quote | `TravelInsuranceQuotePatch` |

<details><summary>Path index</summary>

- `/employment-insurance-policies` — `GET`, `POST`
- `/employment-insurance-policies/{InsurancePolicyId}` — `GET`
- `/employment-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/employment-insurance-quotes` — `POST`
- `/employment-insurance-quotes/{QuoteId}` — `GET`, `PATCH`
- `/health-insurance-policies` — `GET`, `POST`
- `/health-insurance-policies/{InsurancePolicyId}` — `GET`
- `/health-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/health-insurance-quotes` — `POST`
- `/health-insurance-quotes/{QuoteId}` — `GET`, `PATCH`
- `/home-insurance-policies` — `GET`, `POST`
- `/home-insurance-policies/{InsurancePolicyId}` — `GET`
- `/home-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/home-insurance-quotes` — `POST`
- `/home-insurance-quotes/{QuoteId}` — `GET`, `PATCH`
- `/insurance-consents` — `GET`
- `/insurance-consents/{ConsentId}` — `GET`, `PATCH`
- `/life-insurance-policies` — `GET`, `POST`
- `/life-insurance-policies/{InsurancePolicyId}` — `GET`
- `/life-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/life-insurance-quotes` — `POST`
- `/life-insurance-quotes/{QuoteId}` — `GET`, `PATCH`
- `/motor-insurance-policies` — `GET`, `POST`
- `/motor-insurance-policies/{InsurancePolicyId}` — `GET`
- `/motor-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/motor-insurance-quotes` — `POST`
- `/motor-insurance-quotes/{QuoteId}` — `GET`, `PATCH`
- `/renters-insurance-policies` — `GET`, `POST`
- `/renters-insurance-policies/{InsurancePolicyId}` — `GET`
- `/renters-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/renters-insurance-quotes` — `POST`
- `/renters-insurance-quotes/{QuoteId}` — `GET`, `PATCH`
- `/travel-insurance-policies` — `GET`, `POST`
- `/travel-insurance-policies/{InsurancePolicyId}` — `GET`
- `/travel-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/travel-insurance-quotes` — `POST`
- `/travel-insurance-quotes/{QuoteId}` — `GET`, `PATCH`

</details>

## API Hub (LFI → API Hub)

`dist/api-hub/v2.1.x/`

### Headless Heimdall APIs (`uae-api-hub-authorisation-server-openapi.yaml`)

- Paths: **4**
- Operations: **4**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `GET` | Read | `/auth` | Initiate an authorisation interaction | `getAuth` |
| `POST` | Create / Action | `/auth/{interactionId}/doConfirm` | End an authorisation interaction with a success response | `doConfirm` |
| `POST` | Create / Action | `/auth/{interactionId}/doFail` | End an authorisation interaction with a failure response | `doFail` |
| `GET` | Read | `/hello-mtls` | check connectivity including mtls and provides information about the client cert that the server received | `helloMtls` |

<details><summary>Path index</summary>

- `/auth` — `GET`
- `/auth/{interactionId}/doConfirm` — `POST`
- `/auth/{interactionId}/doFail` — `POST`
- `/hello-mtls` — `GET`

</details>

### Consent Manager API (`uae-api-hub-consent-manager-openapi.yaml`)

- Paths: **14**
- Operations: **16**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `PATCH` | Update (partial) | `/account-opening-log/{logId}` | Patch the status of an account opening request. | `UpdateAccountOpeningLog` |
| `GET` | Read | `/accounts/{accountId}/consents` | Retrieve consents of a account by its id | `getAccountIdConsents` |
| `GET` | Read | `/consent-groups/{consentGroupId}/consents` | Retrieves consents within a consent group | `getConsentsInConsentGroup` |
| `POST` | Create / Action | `/consent-groups/{consentGroupId}/consents/action/revoke` | Revokes consents within a consent group | `revokeConsentsInConsentGroup` |
| `GET` | Read | `/consents` | Retrieves all the consents that meet the search criteria | `getAllConsents` |
| `POST` | Create / Action | `/consents` | Creates a new consent | `addConsent` |
| `GET` | Read | `/consents/{consentId}` | Retrieve a consent by its id | `getConsentsByConsentId` |
| `PATCH` | Update (partial) | `/consents/{consentId}` | Patches one or more fields in a consent | `patchConsent` |
| `POST` | Create / Action | `/consents/{consentId}/action/revoke` | Revoke a consent by its id | `revokeConsentsByConsentId` |
| `GET` | Read | `/consents/{consentId}/audit` | Retrieve an audit of a consent by the consent's id | `getAuditConsentsByConsentId` |
| `PATCH` | Update (partial) | `/fx-quote-log/{logId}` | Patch the status of an FX quote. | `UpdateFxQuoteLog` |
| `GET` | Read | `/hello-mtls` | check connectivity including mtls and provides information about the client cert that the server received | `helloMtls` |
| `PATCH` | Update (partial) | `/insurance-quote-log/{logId}` | Patch the status of an insurance quote. | `UpdateInsuranceQuoteLog` |
| `GET` | Read | `/payment-log` | Retrieve a log of Payments by Consent ID | `getAuditConsentsByConsentIdw` |
| `PATCH` | Update (partial) | `/payment-log/{id}` | Patches one or more fields in a payment-log based on id . | `patchPymentlog` |
| `GET` | Read | `/psu/{userId}/consents` | Retrieves all the consents associated with a given PSU | `getConsents` |

<details><summary>Path index</summary>

- `/account-opening-log/{logId}` — `PATCH`
- `/accounts/{accountId}/consents` — `GET`
- `/consent-groups/{consentGroupId}/consents` — `GET`
- `/consent-groups/{consentGroupId}/consents/action/revoke` — `POST`
- `/consents` — `GET`, `POST`
- `/consents/{consentId}` — `GET`, `PATCH`
- `/consents/{consentId}/action/revoke` — `POST`
- `/consents/{consentId}/audit` — `GET`
- `/fx-quote-log/{logId}` — `PATCH`
- `/hello-mtls` — `GET`
- `/insurance-quote-log/{logId}` — `PATCH`
- `/payment-log` — `GET`
- `/payment-log/{id}` — `PATCH`
- `/psu/{userId}/consents` — `GET`

</details>

### UAE Onboarding API (`uae-api-hub-tpp-onboarding-openapi.yaml`)

- Paths: **1**
- Operations: **1**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `POST` | Create / Action | `/tpp-registration` | Onboard a TPP with a given LFI | `TppOnboarding_create` |

<details><summary>Path index</summary>

- `/tpp-registration` — `POST`

</details>

### UAE TPP Reports API (`uae-api-hub-tpp-reports-openapi.yaml`)

- Paths: **1**
- Operations: **1**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `GET` | Read | `/tpp-reports` | TPP Reports for Open Finance Platform | `TppReports_read` |

<details><summary>Path index</summary>

- `/tpp-reports` — `GET`

</details>

## Ozone Connect (API Hub → LFI)

`dist/ozone-connect/v2.1.x/`

### Ozone Connect - Bank Data Sharing APIs (`uae-ozone-connect-bank-data-sharing-openapi.yaml`)

- Paths: **13**
- Operations: **13**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `GET` | Read | `/accounts` | Retrieve accounts | `findAccounts` |
| `GET` | Read | `/accounts/{accountId}` | Retrieve an account | `findByAccountId` |
| `GET` | Read | `/accounts/{accountId}/balances` | Fetch the balances for the account specified by the account id. | `findBalancesByAccountId` |
| `GET` | Read | `/accounts/{accountId}/beneficiaries` | Fetch the beneficiaries specified by the account id | `findBeneficiariesByAccountId` |
| `GET` | Read | `/accounts/{accountId}/customer` | Fetch the customers specified by the account id | `findCustomerByAccountId` |
| `GET` | Read | `/accounts/{accountId}/direct-debits` | Fetch the direct debits specified by the account id | `findDirectDebitByAccountId` |
| `GET` | Read | `/accounts/{accountId}/products` | Fetch products. | `findProducts` |
| `GET` | Read | `/accounts/{accountId}/scheduled-payments` | Fetch the scheduled payments specified by the account id | `findScheduledPaymentByAccountId` |
| `GET` | Read | `/accounts/{accountId}/standing-orders` | Fetch the standing orders specified by the account id | `findStandingOrderByAccountId` |
| `GET` | Read | `/accounts/{accountId}/statements` | Get statements for a given account | `getStatementsByAccountId` |
| `GET` | Read | `/accounts/{accountId}/transactions` | Fetch transactions for the account specified by the accountId | `findTransactionsByAccountId` |
| `GET` | Read | `/customer` | Fetch customer | `findCustomer` |
| `POST` | Create / Action | `/customers/action/cop-query` | Fetches customer data based on a confirmation of payee query | `findCustomerForCop` |

<details><summary>Path index</summary>

- `/accounts` — `GET`
- `/accounts/{accountId}` — `GET`
- `/accounts/{accountId}/balances` — `GET`
- `/accounts/{accountId}/beneficiaries` — `GET`
- `/accounts/{accountId}/customer` — `GET`
- `/accounts/{accountId}/direct-debits` — `GET`
- `/accounts/{accountId}/products` — `GET`
- `/accounts/{accountId}/scheduled-payments` — `GET`
- `/accounts/{accountId}/standing-orders` — `GET`
- `/accounts/{accountId}/statements` — `GET`
- `/accounts/{accountId}/transactions` — `GET`
- `/customer` — `GET`
- `/customers/action/cop-query` — `POST`

</details>

### UAE Ozone Connect - Open Data API (`uae-ozone-connect-bank-open-data-openapi.yaml`)

- Paths: **1**
- Operations: **1**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `GET` | Read | `/atm` | Retrieve ATM data | `ReadAtmData_read` |

<details><summary>Path index</summary>

- `/atm` — `GET`

</details>

### Ozone Connect - Bank Products Data (`uae-ozone-connect-bank-products-data-openapi.yaml`)

- Paths: **2**
- Operations: **2**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `POST` | Create / Action | `/leads` | Create a Lead | `CreateLead` |
| `GET` | Read | `/products` | Retrieve Products | `GetProducts` |

<details><summary>Path index</summary>

- `/leads` — `POST`
- `/products` — `GET`

</details>

### Ozone Connect - Bank Service Initiation APIs (`uae-ozone-connect-bank-service-initiation-openapi.yaml`)

- Paths: **10**
- Operations: **11**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `POST` | Create / Action | `/accounts` | Create an account | `CreateAccount_create` |
| `GET` | Read | `/accounts/{AccountId}/status` | Retrieve the status of an account opening request | `Account_read` |
| `POST` | Create / Action | `/fx-quotes` | Create an FX quote | `CreateFxQuote_create` |
| `GET` | Read | `/fx-quotes/{FxQuoteId}` | Retrieve an FX quote | `FxQuote_read` |
| `PATCH` | Update (partial) | `/fx-quotes/{FxQuoteId}` | Update an FX quote status | `FxQuote_patch` |
| `POST` | Create / Action | `/payment-consents` | Create a payment consent for file payment operations | `createBulkBatchPaymentConsent` |
| `POST` | Create / Action | `/payment-consents/{consentId}/file` | Submit payment instruction file for bulk/batch payments | `createBulkBatchPaymentInstructionFile` |
| `GET` | Read | `/payment-consents/{consentId}/refund` | Retrieve Refund Account Details for a Payment Consent | `getRefund` |
| `POST` | Create / Action | `/payments` | Make a payment | `makePayment` |
| `GET` | Read | `/payments/{paymentId}` | Get a payment | `getPayment` |
| `GET` | Read | `/payments/{paymentId}/report-file` | report file for bulk payments | `reportFile` |

<details><summary>Path index</summary>

- `/accounts` — `POST`
- `/accounts/{AccountId}/status` — `GET`
- `/fx-quotes` — `POST`
- `/fx-quotes/{FxQuoteId}` — `GET`, `PATCH`
- `/payment-consents` — `POST`
- `/payment-consents/{consentId}/file` — `POST`
- `/payment-consents/{consentId}/refund` — `GET`
- `/payments` — `POST`
- `/payments/{paymentId}` — `GET`
- `/payments/{paymentId}/report-file` — `GET`

</details>

### Ozone Connect - UAE CAAP Operations API Description (`uae-ozone-connect-caap-operations-openapi.yaml`)

- Paths: **18**
- Operations: **18**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `GET` | Read | `/accounts` | Retrieve accounts | `caapFindAccounts` |
| `GET` | Read | `/accounts/{accountId}` | Retrieve an account | `caapFindByAccountId` |
| `POST` | Create / Action | `/consent/actions/augment` | Provide data to update a given Consent | `AugmentConsentOperation` |
| `POST` | Create / Action | `/consent/actions/validate` | Validate a given Consent | `ValidateConsentOperation` |
| `GET` | Read | `/employment-insurance-policies` | Retrieve employment insurance policies | `CaapEmploymentInsuranceReadInsurancePoliciesOperation` |
| `GET` | Read | `/health-insurance-policies` | Retrieve health insurance policies | `CaapHealthInsuranceReadInsurancePoliciesOperation` |
| `GET` | Read | `/home-insurance-policies` | Retrieve home insurance policies | `CaapHomeInsuranceReadInsurancePoliciesOperation` |
| `GET` | Read | `/life-insurance-policies` | Retrieve life insurance policies | `CaapLifeInsuranceReadInsurancePoliciesOperation` |
| `GET` | Read | `/motor-insurance-policies` | Retrieve motor insurance policies | `CaapMotorInsuranceReadInsurancePoliciesOperation` |
| `GET` | Read | `/renters-insurance-policies` | Retrieve renters insurance policies | `CaapRentersInsuranceReadInsurancePoliciesOperation` |
| `GET` | Read | `/travel-insurance-policies` | Retrieve travel insurance policies | `CaapTravelInsuranceReadInsurancePoliciesOperation` |
| `POST` | Create / Action | `/users/actions/challenge/complete` | Complete a user challenge | `CompleteUserChallenge_completeUserChallenge` |
| `POST` | Create / Action | `/users/actions/challenge/initialize` | Create a user challenge resource | `CreateUserChallenge_initializeUserChallenge` |
| `POST` | Create / Action | `/users/actions/challenge/query` | Query an outstanding user challenge | `QueryUserChallenge_queryUserChallenge` |
| `POST` | Create / Action | `/users/actions/deregister` | Deregistration of a User | `DeregistrationUser_deregisterUser` |
| `POST` | Create / Action | `/users/actions/pii/decrypt` | Decrypt PII associated with a given user. | `DecryptPii_decryptPii` |
| `POST` | Create / Action | `/users/actions/register/complete` | Complete the registration of a User | `CompleteUserRegistration_completeRegistration` |
| `POST` | Create / Action | `/users/actions/register/initialize` | Initialize the registration of a User | `InitializeUserRegistration_initializeRegistration` |

<details><summary>Path index</summary>

- `/accounts` — `GET`
- `/accounts/{accountId}` — `GET`
- `/consent/actions/augment` — `POST`
- `/consent/actions/validate` — `POST`
- `/employment-insurance-policies` — `GET`
- `/health-insurance-policies` — `GET`
- `/home-insurance-policies` — `GET`
- `/life-insurance-policies` — `GET`
- `/motor-insurance-policies` — `GET`
- `/renters-insurance-policies` — `GET`
- `/travel-insurance-policies` — `GET`
- `/users/actions/challenge/complete` — `POST`
- `/users/actions/challenge/initialize` — `POST`
- `/users/actions/challenge/query` — `POST`
- `/users/actions/deregister` — `POST`
- `/users/actions/pii/decrypt` — `POST`
- `/users/actions/register/complete` — `POST`
- `/users/actions/register/initialize` — `POST`

</details>

### Ozone Connect - Consent Event & Action APIs (`uae-ozone-connect-consent-events-actions-openapi.yaml`)

- Paths: **3**
- Operations: **3**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `POST` | Create / Action | `/consent/action/augment` | Account action augmentation | `augmentAccountConsent` |
| `POST` | Create / Action | `/consent/action/validate` | Provides an opportunity for a financial institution to validate a consent before it is created | `validateConsent` |
| `POST` | Create / Action | `/consent/event/{operation}` | Called to inform a financial institution that a consent has been created or modified | `consentEvent` |

<details><summary>Path index</summary>

- `/consent/action/augment` — `POST`
- `/consent/action/validate` — `POST`
- `/consent/event/{operation}` — `POST`

</details>

### Ozone Connect - Health Check APIs (`uae-ozone-connect-health-check-openapi.yaml`)

- Paths: **3**
- Operations: **3**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `GET` | Read | `/echo-cert` | Provides information about the client cert that the server received | `echoCert` |
| `GET` | Read | `/hello` | check connectivity without a mutual tls check | `hello` |
| `GET` | Read | `/hello-mtls` | check connectivity including mtls | `helloMtls` |

<details><summary>Path index</summary>

- `/echo-cert` — `GET`
- `/hello` — `GET`
- `/hello-mtls` — `GET`

</details>

### Ozone Connect - UAE Insurance API Description (`uae-ozone-connect-insurance-openapi.yaml`)

- Paths: **35**
- Operations: **49**

| Method | CRUD | Path | Summary | operationId |
|---|---|---|---|---|
| `GET` | Read | `/employment-insurance-policies` | Retrieve employment insurance policies | `EmploymentInsuranceReadInsurancePoliciesOperation` |
| `POST` | Create / Action | `/employment-insurance-policies` | Create an employment insurance policy from a quote | `EmploymentInsuranceCreateInsurancePolicyOperation` |
| `GET` | Read | `/employment-insurance-policies/{InsurancePolicyId}` | Retrieve an employment insurance policy | `EmploymentInsuranceReadInsurancePolicyByInsurancePolicyIdOperation` |
| `GET` | Read | `/employment-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve employment insurance policy payment details | `EmploymentInsuranceReadInsurancePolicyByIdBankAccountDetailsOperation` |
| `POST` | Create / Action | `/employment-insurance-quotes` | Create an employment insurance quote | `CreateEmploymentInsuranceQuoteOperation` |
| `GET` | Read | `/employment-insurance-quotes/{QuoteId}` | Retrieve an employment insurance quote | `EmploymentInsuranceReadInsuranceQuoteByQuoteIdOperation` |
| `PATCH` | Update (partial) | `/employment-insurance-quotes/{QuoteId}` | Accept an employment insurance quote | `EmploymentInsuranceUpdateInsuranceQuoteByQuoteIdOperation` |
| `GET` | Read | `/health-insurance-policies` | Retrieve health insurance policies | `HealthInsuranceReadInsurancePoliciesOperation` |
| `POST` | Create / Action | `/health-insurance-policies` | Create a health insurance policy from a quote | `HealthInsuranceCreateInsurancePolicyOperation` |
| `GET` | Read | `/health-insurance-policies/{InsurancePolicyId}` | Retrieve a health insurance policy | `HealthInsuranceReadInsurancePolicyByInsurancePolicyIdOperation` |
| `GET` | Read | `/health-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve health insurance policy payment details | `HealthInsuranceReadInsurancePolicyByIdBankAccountDetailsOperation` |
| `POST` | Create / Action | `/health-insurance-quotes` | Create a health insurance quote | `CreateHealthInsuranceQuoteOperation` |
| `GET` | Read | `/health-insurance-quotes/{QuoteId}` | Retrieve a health insurance quote | `HealthInsuranceReadInsuranceQuoteByQuoteIdOperation` |
| `PATCH` | Update (partial) | `/health-insurance-quotes/{QuoteId}` | Accept a health insurance quote | `HealthInsuranceUpdateInsuranceQuoteByQuoteIdOperation` |
| `GET` | Read | `/home-insurance-policies` | Retrieve home insurance policies | `HomeInsuranceReadInsurancePoliciesOperation` |
| `POST` | Create / Action | `/home-insurance-policies` | Create a home insurance policy from a quote | `HomeInsuranceCreateInsurancePolicyOperation` |
| `GET` | Read | `/home-insurance-policies/{InsurancePolicyId}` | Retrieve a home insurance policy | `HomeInsuranceReadInsurancePolicyByInsurancePolicyIdOperation` |
| `GET` | Read | `/home-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve home insurance policy payment details | `HomeInsuranceReadInsurancePolicyByIdBankAccountDetailsOperation` |
| `POST` | Create / Action | `/home-insurance-quotes` | Create a home insurance quote | `CreateHomeInsuranceQuoteOperation` |
| `GET` | Read | `/home-insurance-quotes/{QuoteId}` | Retrieve a home insurance quote | `HomeInsuranceReadInsuranceQuoteByQuoteIdOperation` |
| `PATCH` | Update (partial) | `/home-insurance-quotes/{QuoteId}` | Accept a home insurance quote | `HomeInsuranceUpdateInsuranceQuoteByQuoteIdOperation` |
| `GET` | Read | `/life-insurance-policies` | Retrieve life insurance policies | `LifeInsuranceReadInsurancePoliciesOperation` |
| `POST` | Create / Action | `/life-insurance-policies` | Create a life insurance policy from a quote | `LifeInsuranceCreateInsurancePolicyOperation` |
| `GET` | Read | `/life-insurance-policies/{InsurancePolicyId}` | Retrieve a life insurance policy | `LifeInsuranceReadInsurancePolicyByInsurancePolicyIdOperation` |
| `GET` | Read | `/life-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve life insurance policy payment details | `LifeInsuranceReadInsurancePolicyByIdBankAccountDetailsOperation` |
| `POST` | Create / Action | `/life-insurance-quotes` | Create a life insurance quote | `CreateLifeInsuranceQuoteOperation` |
| `GET` | Read | `/life-insurance-quotes/{QuoteId}` | Retrieve a life insurance quote | `LifeInsuranceReadInsuranceQuoteByQuoteIdOperation` |
| `PATCH` | Update (partial) | `/life-insurance-quotes/{QuoteId}` | Accept a life insurance quote | `LifeInsuranceUpdateInsuranceQuoteByQuoteIdOperation` |
| `GET` | Read | `/motor-insurance-policies` | Retrieve motor insurance policies | `MotorInsuranceReadInsurancePoliciesOperation` |
| `POST` | Create / Action | `/motor-insurance-policies` | Create a motor insurance policy from a quote | `MotorInsuranceCreateInsurancePolicyOperation` |
| `GET` | Read | `/motor-insurance-policies/{InsurancePolicyId}` | Retrieve a motor insurance policy | `MotorInsuranceReadInsurancePolicyByInsurancePolicyIdOperation` |
| `GET` | Read | `/motor-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve motor insurance policy payment details | `MotorInsuranceReadInsurancePolicyByIdBankAccountDetailsOperation` |
| `POST` | Create / Action | `/motor-insurance-quotes` | Create a motor insurance quote | `CreateMotorInsuranceQuoteOperation` |
| `GET` | Read | `/motor-insurance-quotes/{QuoteId}` | Retrieve a motor insurance quote | `MotorInsuranceReadInsuranceQuoteByQuoteIdOperation` |
| `PATCH` | Update (partial) | `/motor-insurance-quotes/{QuoteId}` | Accept a motor insurance quote | `MotorInsuranceUpdateInsuranceQuoteByQuoteIdOperation` |
| `GET` | Read | `/renters-insurance-policies` | Retrieve renters insurance policies | `RentersInsuranceReadInsurancePoliciesOperation` |
| `POST` | Create / Action | `/renters-insurance-policies` | Create a renters insurance policy from a quote | `RentersInsuranceCreateInsurancePolicyOperation` |
| `GET` | Read | `/renters-insurance-policies/{InsurancePolicyId}` | Retrieve a renters insurance policy | `RentersInsuranceReadInsurancePolicyByInsurancePolicyIdOperation` |
| `GET` | Read | `/renters-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve renters insurance policy payment details | `RentersInsuranceReadInsurancePolicyByIdBankAccountDetailsOperation` |
| `POST` | Create / Action | `/renters-insurance-quotes` | Create a renters insurance quote | `CreateRentersInsuranceQuoteOperation` |
| `GET` | Read | `/renters-insurance-quotes/{QuoteId}` | Retrieve a renters insurance quote | `RentersInsuranceReadInsuranceQuoteByQuoteIdOperation` |
| `PATCH` | Update (partial) | `/renters-insurance-quotes/{QuoteId}` | Accept a renters insurance quote | `RentersInsuranceUpdateInsuranceQuoteByQuoteIdOperation` |
| `GET` | Read | `/travel-insurance-policies` | Retrieve travel insurance policies | `TravelInsuranceReadInsurancePoliciesOperation` |
| `POST` | Create / Action | `/travel-insurance-policies` | Create a travel insurance policy from a quote | `TravelInsuranceCreateInsurancePolicyOperation` |
| `GET` | Read | `/travel-insurance-policies/{InsurancePolicyId}` | Retrieve a travel insurance policy | `TravelInsuranceReadInsurancePolicyByInsurancePolicyIdOperation` |
| `GET` | Read | `/travel-insurance-policies/{InsurancePolicyId}/payment-details` | Retrieve travel insurance policy payment details | `TravelInsuranceReadInsurancePolicyByIdBankAccountDetailsOperation` |
| `POST` | Create / Action | `/travel-insurance-quotes` | Create a travel insurance quote | `CreateTravelInsuranceQuoteOperation` |
| `GET` | Read | `/travel-insurance-quotes/{QuoteId}` | Retrieve a travel insurance quote | `TravelInsuranceReadInsuranceQuoteByQuoteIdOperation` |
| `PATCH` | Update (partial) | `/travel-insurance-quotes/{QuoteId}` | Accept a travel insurance quote | `TravelInsuranceUpdateInsuranceQuoteByQuoteIdOperation` |

<details><summary>Path index</summary>

- `/employment-insurance-policies` — `GET`, `POST`
- `/employment-insurance-policies/{InsurancePolicyId}` — `GET`
- `/employment-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/employment-insurance-quotes` — `POST`
- `/employment-insurance-quotes/{QuoteId}` — `GET`, `PATCH`
- `/health-insurance-policies` — `GET`, `POST`
- `/health-insurance-policies/{InsurancePolicyId}` — `GET`
- `/health-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/health-insurance-quotes` — `POST`
- `/health-insurance-quotes/{QuoteId}` — `GET`, `PATCH`
- `/home-insurance-policies` — `GET`, `POST`
- `/home-insurance-policies/{InsurancePolicyId}` — `GET`
- `/home-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/home-insurance-quotes` — `POST`
- `/home-insurance-quotes/{QuoteId}` — `GET`, `PATCH`
- `/life-insurance-policies` — `GET`, `POST`
- `/life-insurance-policies/{InsurancePolicyId}` — `GET`
- `/life-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/life-insurance-quotes` — `POST`
- `/life-insurance-quotes/{QuoteId}` — `GET`, `PATCH`
- `/motor-insurance-policies` — `GET`, `POST`
- `/motor-insurance-policies/{InsurancePolicyId}` — `GET`
- `/motor-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/motor-insurance-quotes` — `POST`
- `/motor-insurance-quotes/{QuoteId}` — `GET`, `PATCH`
- `/renters-insurance-policies` — `GET`, `POST`
- `/renters-insurance-policies/{InsurancePolicyId}` — `GET`
- `/renters-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/renters-insurance-quotes` — `POST`
- `/renters-insurance-quotes/{QuoteId}` — `GET`, `PATCH`
- `/travel-insurance-policies` — `GET`, `POST`
- `/travel-insurance-policies/{InsurancePolicyId}` — `GET`
- `/travel-insurance-policies/{InsurancePolicyId}/payment-details` — `GET`
- `/travel-insurance-quotes` — `POST`
- `/travel-insurance-quotes/{QuoteId}` — `GET`, `PATCH`

</details>

---

## Totals

- Spec sections listed above
- Aggregate path entries counted across files: **295**
- Aggregate operations: **370**
