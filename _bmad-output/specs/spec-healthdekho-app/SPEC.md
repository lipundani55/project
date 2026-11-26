---
id: SPEC-healthdekho-app
companions:
  - functional-requirements.md
  - technology-constraints.md
  - database-schema.md
sources:
  - ../../planning-artifacts/prds/prd-healthdekho-app-2026-11-24/prd.md
  - ../../planning-artifacts/prds/prd-healthdekho-app-2026-11-24/addendum.md
---

# HealthDekho — Insurance Management System

## Why

Modernize manual insurance operations that cause delays and limit customer insights. Customers need secure access to their policies, policy discovery, personalized recommendations, registration, and premium management. The assessment targets a production-type application.

## Capabilities

- **CAP-1 — Secure access**
  - **intent:** Customers authenticate and access only their own customer-specific information.
  - **success:** Valid credentials lead to the customer's dashboard; invalid credentials produce an appropriate error and other customers' data is inaccessible.
- **CAP-2 — Dashboard**
  - **intent:** Customers see their registered insurance policies and key policy details.
  - **success:** The dashboard shows the required policy columns or an appropriate empty-state message.
- **CAP-3 — Product discovery**
  - **intent:** Customers discover active products they have not already registered for and start registration.
  - **success:** The available-product table excludes registered products and its register action opens a pre-populated registration form.
- **CAP-4 — Recommendations**
  - **intent:** Customers obtain and act on personalized insurance recommendations based on their supplied information and preferences.
  - **success:** Recommendations refer only to eligible database products, show the required details and rationale, are saved against the customer, and offer pre-populated registration.
- **CAP-5 — Policy registration**
  - **intent:** Eligible customers register a product and receive a policy and premium schedule.
  - **success:** Invalid or duplicate registrations are rejected; successful registration saves a uniquely identified policy and its installments, calculates total premium, and displays confirmation.
- **CAP-6 — Premium management**
  - **intent:** Customers inspect their policy, installment schedule, payments, and outstanding amounts and pay eligible installments.
  - **success:** Payments, including supported partial and multi-installment payments, update balances and history accurately; late payments incur the specified penalty; overpayments and duplicate payments are prevented.
- **CAP-7 — Policy search**
  - **intent:** Customers find their policies using supported criteria.
  - **success:** Supported searches return only matching, authorized policy details in bounded results, with validation and no-results messages as appropriate.

## Constraints

- Customer authentication and authorization protect customer-specific information, including policy searches and payment operations.
- Only active products not already registered by the customer may be offered for discovery or recommendation; registration enforces the duplicate rule again.
- AI recommendations must reference retrieved eligible products; deterministic rules govern registration, eligibility, and financial calculations.
- Use `spring-ai-starter-model-bedrock-converse` for Spring AI policy recommendations. Whether the previously requested Amazon Bedrock Mantle endpoint is compatible with this starter remains to be confirmed.
- A 10% penalty applies to the outstanding premium amount when payment is made after the one-month grace period; detailed boundary and allocation rules remain open.
- Financial totals use `BigDecimal`. Mandatory technology, architecture, and UI constraints are specified in the technology companion.
- PostgreSQL data design follows the database schema companion, including customer/product uniqueness and separate auditable recommendation requests and items.

## Non-goals

- AI does not replace deterministic business validations or financial calculations.

## Success signal

An authenticated customer can discover or receive an eligible recommendation, register the selected policy, view its schedule, record a valid premium payment, and subsequently find the policy and payment history without exposing another customer's information.

## Open questions

1. What are the remaining physical field types, nullability, defaults, indexes and migration requirements? `BIGINT` identifiers are selected consistently, with sequence-generated primary keys; resolve the other schema questions in the database companion.
2. Is claim processing in scope? The business context mentions it, but no claim workflow is specified.
3. What payment provider and methods, settlement/transaction outcomes, reconciliation and idempotency semantics apply? Is payment recording a simulation or real money movement?
4. How are installment due dates, grace-period end dates, time zone, month-end boundaries, penalty recurrence and partial-payment allocation defined? Are partially paid or overdue installments selectable? How do overdue and partial statuses interact?
5. What are the currency, decimal scale, rounding rules, premium frequency-to-term conversion, and handling of non-integral periods? Are penalties included in displayed totals and fully-paid status?
6. Are customers pre-provisioned, and what are the login/session, account recovery, and authorization requirements beyond customer-only access?
7. The supplied unique customer/product constraint blocks duplicates irrespective of status; should this remain true for cancelled, expired, or matured policies? What start-date and maturity-date conventions apply?
8. Which inputs are required for recommendations? Which model ID, API endpoint, region, authentication, and starter version should be configured? Is the previously requested Bedrock Mantle endpoint mandatory and compatible with the Bedrock Converse starter? What happens on unavailable, invalid, empty, or stale model output? What consent, minimization, retention, and audit rules apply?
9. What are the search name-matching semantics, pagination limits, policy lifecycle and premium payment status definitions?
10. Which jurisdictions and privacy, insurance, and payment regulations apply, and what production security, accessibility, availability, recovery, monitoring, and performance targets must be met?
11. How should policy transaction fields reconcile with the rule against duplicating product premium and coverage rules, and how should product changes affect existing policies?
12. Where should auditable prompts be stored, given no prompt-content column is specified, and what privacy and retention controls apply?
13. How are applicable penalties represented and validated, and how should a unique transaction reference work when one payment covers multiple installments?