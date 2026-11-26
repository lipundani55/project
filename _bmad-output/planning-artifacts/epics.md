---
status: draft
stepsCompleted: [1, 2, 3]
inputDocuments:
  - ../specs/spec-healthdekho-app/SPEC.md
  - ../specs/spec-healthdekho-app/functional-requirements.md
  - ../specs/spec-healthdekho-app/technology-constraints.md
  - ../specs/spec-healthdekho-app/database-schema.md
  - prds/prd-healthdekho-app-2026-11-24/prd.md
  - prds/prd-healthdekho-app-2026-11-24/addendum.md
  - architecture/architecture-healthdekho-app-2026-11-24/ARCHITECTURE-SPINE.md
---

# healthdekho-app - Epic Breakdown

## Overview

This document decomposes HealthDekho requirements into epics and stories. Requirement extraction is in progress; the PRD and architecture spine are drafts. No separate UX design contract was found. Source FR numbering differs between the PRD and the detailed functional companion; inventory IDs below are independent and stable within this document.

### Story Testing Gate

Every story must include automated tests mapped to its acceptance criteria, using the appropriate unit, integration, API, and/or UI test layers. A story is not complete until its tests pass; tests must be updated when its behavior changes. Each epic's completion includes passing tests for all of its stories.

## Requirements Inventory

### Functional Requirements

- **FR1:** Provide customer login against configured credentials, redirect successful authentication to the dashboard, and show an appropriate invalid-credentials message. (CAP-1; detailed FR-1A)
- **FR2:** Restrict customer-specific dashboard information, policy searches, and payment operations to the authenticated customer's authorized data. (CAP-1, CAP-2, CAP-6, CAP-7)
- **FR3:** Display all registered customer policies in a dashboard table with policy identifier, name, type, term, start and maturity dates, premium frequency and amount, sum insured, and policy status. (CAP-2; detailed FR-1B)
- **FR4:** Show an appropriate dashboard message when no policies are registered. (CAP-2; detailed FR-1B)
- **FR5:** Retrieve active products and the authenticated customer's policies; use Stream API to exclude already registered products according to the duplicate rule. (CAP-3; detailed FR-1C)
- **FR6:** Display available products with product code, policy name, type, term, sum insured, premium frequency, premium amount and Register action. (CAP-3; detailed FR-1C)
- **FR7:** Allow Register from either the available product list or an AI recommendation to open a registration form pre-populated with the chosen product. (CAP-3, CAP-4, CAP-5; detailed FR-1C, FR-2)
- **FR8:** Provide a dashboard action that generates personalized recommendations using Spring AI and the selected Bedrock Converse starter. (CAP-4; detailed FR-2)
- **FR9:** Accept one or more recommendation inputs: date of birth, goals and preferences, preferred term, and insurance type; calculate age using Java Time `LocalDate`. (CAP-4; detailed FR-2)
- **FR10:** Retrieve active database products and existing customer policies and exclude already availed products; only accept model recommendations referring to eligible retrieved products. (CAP-4; detailed FR-2)
- **FR11:** Display recommended product code, policy name, type, term, sum insured, premium frequency and amount, recommendation reason, suitability, and Register action. (CAP-4; detailed FR-2)
- **FR12:** Persist generated recommendations against the customer, with separate request and item records for auditing model metadata, prompts, rationale and selected products. (CAP-4; detailed FR-2; database schema)
- **FR13:** Provide a registration form with auto-populated customer name, DOB and contact information, product type, name, term, premium frequency and amount, and sum insured. (CAP-5; detailed FR-3A)
- **FR14:** Default policy start to the current date; calculate maturity from term and total premium payable from amount, frequency and term using `BigDecimal`. (CAP-5; detailed FR-3A)
- **FR15:** Validate mandatory fields, future DOB, configured entry-age bounds, date consistency, and positive term, premium and sum insured. (CAP-5; detailed FR-3B)
- **FR16:** Generate a unique policy identifier and prevent duplicate registration for the same customer and product. (CAP-5; detailed FR-3B)
- **FR17:** Calculate total premium, generate an installment schedule, and persist the policy and schedule transactionally in PostgreSQL. (CAP-5; detailed FR-3B)
- **FR18:** Show policy identifier and confirmation on successful registration; handle validation, business-rule and database failures appropriately. (CAP-5; detailed FR-3B)
- **FR19:** Allow a customer to find an authorized policy by unique identifier for premium management. (CAP-6; detailed FR-4A)
- **FR20:** Show policy summary with identifier, customer name, policy name and term, start and maturity dates, total premium payable, total paid and remaining amount. (CAP-6; detailed FR-4A)
- **FR21:** Show installments with number, amount, due date, grace end date, payment status and selection checkbox for eligible pending installments. (CAP-6; detailed FR-4B)
- **FR22:** Allow selection and payment of one or more eligible installments; capture paid amount, date, method and transaction details, update status and maintain immutable payment history. (CAP-6; detailed FR-4C; database schema)
- **FR23:** Apply a 10% penalty on outstanding premium when payment occurs after the one-month grace period using Java Time; exact boundary, recurrence and allocation remain open. (CAP-6; detailed FR-4C)
- **FR24:** Recalculate balances, reject overpayments and duplicate payments, and support legitimate partial payments; idempotency and allocation remain open. (CAP-6; detailed FR-4C)
- **FR25:** Mark a policy fully paid only when all applicable installments are paid; handling outstanding penalties remains open. (CAP-6; detailed FR-4C)
- **FR26:** Provide customer policy search fields for customer name, policy identifier and DOB and support exactly identifier alone, name alone, or identifier plus DOB. (CAP-7; detailed FR-5A)
- **FR27:** Validate search criteria; display matching authorized policy identifier, customer name and DOB, policy name and type, start and maturity dates, total premium payable, premium payment status, total paid and remaining premium. (CAP-7; detailed FR-5A–B)
- **FR28:** Provide a no-results message and pagination or bounded retrieval for policy search. (CAP-7; detailed FR-5B)
- **FR29:** Search available insurance products by policy name or product code and filter by policy type, term, premium frequency, premium amount and sum insured. (Epic 2; user clarification)

### NonFunctional Requirements

- **NFR1 — Security:** Authenticate and authorize access to customer data; protect data across dashboard, search, recommendations and payments. Use JWT authentication with the React client sending bearer tokens in the `Authorization` header; disable CSRF because credentials are not automatically attached by the browser.
- **NFR2 — Integrity:** Enforce database keys, unique constraints, entity relationships and business validation; use transactions where required.
- **NFR3 — Financial accuracy:** Use deterministic calculations, `BigDecimal` and PostgreSQL `NUMERIC(19,2)`; AI must not replace financial or eligibility rules. Currency and rounding policy remain open.
- **NFR4 — Usability:** Provide form validation, search/filtering, tables, loading indicators, success feedback and appropriate error messages.
- **NFR5 — API quality:** Validate requests and return appropriate exception handling and HTTP status codes; expose DTOs rather than JPA entities.
- **NFR6 — Data types and audit:** Use consistent sequence-generated `BIGINT` identifiers, `DATE`/`LocalDate` for dates, timezone-aware audit timestamps, and separate auditable AI request and item records; prompt-retention policy remains open.
- **NFR7 — Scalability:** Use efficient database queries and pagination or bounded retrieval for larger policy-search result sets; no numeric performance target is specified.
- **NFR8 — Deployment and configuration:** Deploy to AWS and manage environment-specific configuration. AWS topology, operational targets and deployment details are deferred until the application is ready; AWS deployment remains required and is not yet covered by a story.
- **NFR9 — AI safety:** Restrict recommendations to eligible database products and preserve deterministic business controls; model failure handling and privacy controls remain open.
- **NFR10 — Verification:** Every story must have automated tests covering its acceptance criteria; the relevant test suite must pass before the story or its epic is considered complete.

### Additional Requirements

- **AR1:** Use one deployable Spring Boot backend organized by feature boundaries; this is adopted AD-1 in the draft architecture spine.
- **AR2:** Use Java 21, Spring Boot 3.5.7, Spring Web, Spring Security, Spring Data JPA, PostgreSQL, Spring AI and Bean Validation; use React functional components/hooks and Axios. The existing project is a Spring Boot Maven application; no additional starter template was specified.
- **AR3:** Follow the supplied layered architecture; put business logic in services; use DTOs at REST boundaries, environment-specific configuration and transaction management.
- **AR4:** Use `spring-ai-starter-model-bedrock-converse`; model ID, endpoint, region, credentials, starter version and compatibility with the earlier Bedrock Mantle request remain open.
- **AR5:** Follow the seven-table logical model and specified PK/FK/unique constraints and indexes in the database schema companion; use sequence-generated `BIGINT` identifiers consistently (customer primary key column `id`, e.g. 1001); remaining physical schema and migration details require decisions.
- **AR6:** Separate product master data, customer policies, installment schedules and immutable payment history; retain the unresolved conflict between policy snapshots and the no-duplication principle.
- **AR7:** Separate AI recommendation requests from items and store customer associations, model/prompt metadata, product references, rationale, suitability and selection state. Auditable prompt content storage remains unresolved.
- **AR8:** For search use Spring Data JPA, Java 21 record response DTOs, Stream transformations, appropriate collectors where required and `Optional` single-record lookups; use Java 21 switch expressions or pattern matching for payment-status updates.
- **AR9:** Payment provider/settlement, multi-installment references, idempotency, partial-payment allocation, penalty representation and grace-period rules are deferred until the payment epic and must be resolved before implementing or finalizing payment story acceptance criteria.
- **AR10:** Use stateless JWT authentication with 24-hour access tokens stored in React `localStorage` and sent as bearer tokens in the `Authorization` header; disable CSRF. Logout clears the client-side token; no refresh token or server-side revocation is in the initial scope, so a token remains usable until expiration if copied. Production security and privacy controls, applicable regulations, operating targets, claims scope and exact customer lifecycle remain open. Discuss AWS deployment planning when the application is ready.
- **AR11:** Write and run automated tests for every story, traceable to its acceptance criteria; include appropriate unit, integration, API and/or UI tests, and require passing tests before marking the story or epic complete.

### UX Design Requirements

No dedicated UX design contract was found. The supplied interface and interaction requirements are captured in FR1–FR28 and NFR4; design tokens, accessibility targets and detailed flows are not yet specified.

### FR Coverage Map

| Requirement | Epic coverage |
| --- | --- |
| FR1 | Epic 1 — authentication |
| FR2 | Epics 1–4 — customer authorization throughout |
| FR3 | Epic 1 — policy dashboard |
| FR4 | Epic 1 — dashboard empty state |
| FR5 | Epic 2 — available products |
| FR6 | Epic 2 — product details |
| FR7 | Epics 2 and 3 — registration entry points |
| FR8 | Epic 3 — recommendation generation |
| FR9 | Epic 3 — recommendation inputs and age |
| FR10 | Epic 3 — eligible recommendations |
| FR11 | Epic 3 — recommendation table |
| FR12 | Epic 3 — recommendation persistence and audit |
| FR13 | Epic 2 — registration form |
| FR14 | Epic 2 — dates and premium total |
| FR15 | Epic 2 — registration validation |
| FR16 | Epic 2 — identifier and duplicate prevention |
| FR17 | Epic 2 — policy and installment persistence |
| FR18 | Epic 2 — confirmation and error handling |
| FR19 | Epic 4 — premium policy lookup |
| FR20 | Epic 4 — policy summary |
| FR21 | Epic 4 — installment schedule |
| FR22 | Epic 4 — payments and history |
| FR23 | Epic 4 — late-payment penalty |
| FR24 | Epic 4 — balances and partial payments |
| FR25 | Epic 4 — fully paid policy |
| FR26 | Epic 4 — search criteria |
| FR27 | Epic 4 — validated, authorized results |
| FR28 | Epic 4 — no results and bounded retrieval |
| FR29 | Epic 2 — available-product filters |

## Epic List

### Epic 1: Secure Access and Dashboard

Customers sign in and view their own policies or a meaningful empty state.

**FRs covered:** FR1–FR4. Customer isolation applies throughout all epics.

### Epic 2: Discover and Register Policies

Customers browse available products, register an eligible policy and receive confirmation and an installment schedule. Builds on Epic 1.

**FRs covered:** FR2, FR5–FR7, FR13–FR18, FR29.

### Epic 3: Personalized Recommendations

Customers receive saved AI recommendations and can start registration from a recommendation. Builds on Epics 1 and 2.

**FRs covered:** FR2, FR7–FR12.

### Epic 4: Search Policies and Manage Premiums

Customers find their policies, review installments and payment history, and make supported payments. Builds on Epics 1 and 2. Payment-specific acceptance criteria remain blocked by unresolved financial and provider decisions.

**FRs covered:** FR2, FR19–FR28.

## Epic 1: Secure Access and Dashboard

Customers sign in and view their own policies or a meaningful empty state.

### Story 1.1: Sign in securely

As a customer with configured credentials,
I want to sign in,
So that I can access my dashboard.

**Acceptance Criteria:**

**Given** valid configured credentials  
**When** the customer signs in  
**Then** authentication succeeds and the dashboard opens.

**Given** invalid credentials  
**When** the customer signs in  
**Then** access is denied and an appropriate error appears.

**Given** an unauthenticated request  
**When** customer-specific dashboard information is requested  
**Then** the information is not returned.

**Given** an authenticated customer  
**When** dashboard information is requested  
**Then** another customer's information is not returned.

**Requirements:** FR1, FR2, NFR1, NFR5, NFR10, AR2, AR10–AR11. Use stateless Spring Security JWT bearer authentication; store access tokens with a configurable 24-hour lifetime in React `localStorage` and supply them in the `Authorization` header; disable CSRF. Logout clears the client-side token. No refresh token or server-side revocation is in the initial scope.

### Story 1.2: View registered policies

As an authenticated customer,
I want to see my registered policies on my dashboard,
So that I can understand my insurance coverage.

**Acceptance Criteria:**

**Given** I have registered policies  
**When** I open the dashboard  
**Then** each policy appears with its identifier, name, type, term, start and maturity dates, premium frequency and amount, sum insured, and status.

**Given** I have no registered policies  
**When** I open the dashboard  
**Then** an appropriate empty-state message appears.

**Given** policies belong to another customer  
**When** I open my dashboard  
**Then** those policies are not shown.

**Given** policies are loading or retrieval fails  
**When** I view the dashboard  
**Then** an appropriate loading indicator or error message appears.

**Requirements:** FR2, FR3, FR4, NFR1, NFR4, NFR5, NFR10, AR11.

## Epic 2: Discover and Register Policies

Customers browse available products, register an eligible policy and receive confirmation and an installment schedule.

### Story 2.1: Browse and filter available products

As an authenticated customer,
I want to see and filter active insurance products I have not registered for,
So that I can choose a product.

**Acceptance Criteria:**

**Given** active products are available to me  
**When** I open the available-products list  
**Then** I see each product's code, policy name, type, term, sum insured, premium frequency and premium amount.

**Given** I already registered for a product  
**When** I view the list  
**Then** that product is excluded according to the customer/product duplicate rule.

**Given** a product is inactive  
**When** I view the list  
**Then** it is excluded.

**Given** available products  
**When** I search by policy name or product code, ignoring case and allowing partial matches  
**Then** only matching products are displayed.

**Given** available products  
**When** I filter by policy type, term, premium frequency, premium amount range or sum insured range  
**Then** only products matching the selected filters are displayed  
**And** combined filters and search are applied together while preserving active and duplicate-exclusion rules.

**Given** search or filters match no available products  
**When** I view the results  
**Then** an appropriate no-results message appears and I can clear the search and filters to view available products again.

**Given** products are loading or retrieval fails  
**When** I view the list  
**Then** an appropriate loading indicator or error message appears.

**Requirements:** FR2, FR5, FR29, NFR1, NFR4, NFR10, AR11; use the Stream API for exclusion. The product list is independently useful for discovery; the Register action is added with the registration flow in the next story.

### Story 2.2: Register for a policy

As an authenticated customer,
I want to register for an available product,
So that I receive an insurance policy and premium schedule.

**Acceptance Criteria:**

**Given** I select the Register action on an available product  
**When** the registration form opens  
**Then** customer name, date of birth and contact information, and product policy type, name, term, premium frequency, premium amount and sum insured are pre-populated  
**And** the start date defaults to the current date and maturity date and total premium payable are calculated from the product terms using `BigDecimal` for financial calculations.

**Given** valid details and an eligible product  
**When** I submit the registration  
**Then** a uniquely identified policy and its installment schedule are saved together  
**And** the policy identifier and a confirmation message are displayed.

**Given** mandatory fields are invalid, date of birth is in the future, entry age is outside product bounds, policy dates are inconsistent, or premium amount, term or sum insured are not positive  
**When** I submit the registration  
**Then** registration is rejected with appropriate validation feedback.

**Given** a product is inactive or I already registered for it  
**When** I submit a registration  
**Then** registration is rejected with an appropriate business-rule message.

**Given** persistence fails  
**When** registration is attempted  
**Then** neither a partial policy nor a partial schedule remains saved  
**And** an appropriate error is displayed.

**Requirements:** FR2, FR6–FR7, FR13–FR18, NFR1–NFR5, NFR10, AR3, AR5–AR6, AR11. This story adds the Register action to the available-product list and implements its flow. Exact date, installment, rounding and historical-price rules remain open before implementation.

## Epic 3: Personalized Recommendations

Customers receive saved AI recommendations and can start registration from a recommendation.

### Story 3.1: Generate personalized recommendations

As an authenticated customer,
I want recommendations based on my information and preferences,
So that I can discover suitable insurance products.

**Acceptance Criteria:**

**Given** I provide one or more supported inputs—date of birth, goals and preferences, preferred term, or insurance type  
**When** I request recommendations  
**Then** the system uses those inputs and calculates age using Java Time when a date of birth is available.

**Given** active products and my existing policies  
**When** recommendations are generated  
**Then** already-registered products are excluded and every returned product matches an eligible database product.

**Given** recommendations are generated  
**When** I view them  
**Then** each shows product code, policy name, type, term, sum insured, premium frequency, premium amount, AI rationale, suitability and a Register action.

**Given** recommendations are generated  
**When** they are saved  
**Then** separate request and recommendation item records are associated with my customer account and contain the required model metadata, rationale and selected product references.

**Given** generation fails  
**When** the result is unavailable  
**Then** I see an appropriate error and no unvalidated recommendation is presented.

**Requirements:** FR2, FR8–FR12, NFR1, NFR4, NFR6, NFR9–NFR10, AR2–AR5, AR7, AR11. The configured model and endpoint, audit-prompt storage, and detailed failure behavior remain open.

### Story 3.2: Register from a recommendation

As an authenticated customer,
I want to select Register on a recommendation,
So that I can register for that product without entering its details again.

**Acceptance Criteria:**

**Given** a recommendation is displayed  
**When** I select Register  
**Then** the existing registration form opens with the recommended product and customer details pre-populated.

**Given** the product is no longer active or I have since registered for it  
**When** I submit the form  
**Then** deterministic validation rejects the registration with an appropriate message.

**Given** registration succeeds  
**When** the recommendation is associated with that registration  
**Then** its selection state is recorded for audit.

**Requirements:** FR2, FR7, FR12, FR15–FR18, NFR1, NFR2, NFR9–NFR10, AR7, AR11.

## Epic 4: Search Policies and Manage Premiums

Customers find their policies, review installments and payment history, and make supported payments.

### Story 4.1: Search registered policies

As an authenticated customer,
I want to search my registered policies,
So that I can find their details and payment status.

**Acceptance Criteria:**

**Given** I enter a policy identifier, customer name, or policy identifier together with date of birth  
**When** I search  
**Then** matching authorized policies are returned.

**Given** I enter an unsupported combination or invalid criteria  
**When** I search  
**Then** I receive an appropriate validation message.

**Given** matching results exist  
**When** they are displayed  
**Then** the table includes policy identifier, customer name, date of birth, policy name and type, start and maturity dates, total premium payable, payment status, total paid, and remaining premium.

**Given** no authorized policies match  
**When** I search  
**Then** an appropriate no-results message appears.

**Given** a larger result set  
**When** results are retrieved  
**Then** retrieval is paginated or bounded.

**Requirements:** FR2, FR26–FR28, NFR1, NFR4, NFR5, NFR7, NFR10, AR8, AR11. Name-matching semantics and retrieval limit remain open.

### Story 4.2: View a premium schedule

As an authenticated customer,
I want to find my policy and review its premium schedule,
So that I know what I owe and when.

**Acceptance Criteria:**

**Given** I enter my policy identifier  
**When** I open premium management  
**Then** I see the policy identifier, customer name, policy name and term, start and maturity dates, total payable, total paid, and remaining amount.

**Given** the policy has installments  
**When** I view its schedule  
**Then** I see each installment's number, amount, due date, grace-period end date, and payment status (`PAID`, `PENDING`, `PARTIALLY_PAID` or `OVERDUE`).

**Given** an installment is eligible for payment  
**When** I view it  
**Then** a selection checkbox is available.

**Given** a policy belongs to another customer or does not exist  
**When** I search for it  
**Then** its details are not disclosed.

**Requirements:** FR2, FR19–FR21, NFR1, NFR4, NFR5, NFR10, AR11. Eligibility for partially paid or overdue installments remains open.

### Story 4.3: Pay premium installments

As an authenticated customer,
I want to pay one or more eligible installments, including partial payments,
So that my premium balance and payment history stay accurate.

**Acceptance Criteria:**

**Given** eligible installments are selected  
**When** a valid payment is recorded  
**Then** the amount, date, method and transaction details are saved  
**And** the affected balances and statuses are updated.

**Given** a legitimate partial payment  
**When** it is recorded  
**Then** the remaining balance is retained for a later payment.

**Given** a duplicate payment or an amount exceeding the outstanding amount  
**When** it is submitted  
**Then** it is rejected without changing balances.

**Given** payment is made after the one-month grace period  
**When** the amount due is calculated  
**Then** a 10% penalty is applied to the outstanding premium.

**Given** all applicable installments are paid  
**When** the policy payment state is evaluated  
**Then** the policy is marked fully paid.

**Requirements:** FR2, FR22–FR25, NFR1–NFR3, NFR5, NFR10, AR3, AR5–AR6, AR9, AR11. **Blocked for implementation:** payment provider and settlement, idempotency, multi-installment allocation, grace-period boundary, penalty recurrence and penalty-payment rules remain unresolved; revisit when reaching this epic.

### Story 4.4: View payment history

As an authenticated customer,
I want to review payments made against my policy,
So that I can verify my premium-payment history.

**Acceptance Criteria:**

**Given** payments exist for my policy  
**When** I open its payment history  
**Then** I see the recorded payment date, amount, penalty amount, method and transaction reference for each payment.

**Given** no payments exist  
**When** I open the history  
**Then** an appropriate empty-state message appears.

**Given** a policy belongs to another customer  
**When** I request its payment history  
**Then** its payment details are not disclosed.

**Requirements:** FR2, FR22, NFR1, NFR4, NFR5, NFR10, AR5–AR6, AR11.