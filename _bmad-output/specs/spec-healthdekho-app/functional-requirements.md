# Functional requirements

This companion preserves the supplied FR numbering. `CAP` identifiers map to the specification kernel; these FR identifiers are distinct from those in the earlier draft PRD. The supplied logical entity schema is in the database schema companion.

## FR-1 — Customer dashboard, policy discovery and registration (CAP-1–3, CAP-5)

### A. Authentication
- Provide a React login interface; authenticate using Spring Security against configured customer credentials.
- Successful authentication redirects to the dashboard. Restrict customer-specific dashboard information to the authenticated customer; show an appropriate error for invalid credentials.

### B. Dashboard
- Retrieve all policies registered by the logged-in customer and display a table with: unique policy identifier, policy name (registered insurance product), policy type (insurance category), policy term, start date, maturity date, premium frequency (monthly, quarterly, half-yearly, yearly), premium amount, sum insured, and policy status.
- Display an appropriate message if no policy is registered.

### C. Available insurance products
- Retrieve active products and the logged-in customer's existing policies from PostgreSQL; use the Stream API to exclude products already registered under the duplicate-registration rule.
- Display product code, policy name, policy type, policy term, sum insured, premium frequency, premium amount, and a Register action in a table.
- Register navigates to the registration interface with the selected product information pre-populated.

## FR-2 — AI insurance recommendations (CAP-4–5)

- Provide a dashboard action to generate personalized recommendations using Spring AI's `spring-ai-starter-model-bedrock-converse` and a configured model. Compatibility with the previously requested Bedrock Mantle endpoint remains open.
- Accept one or more inputs: date of birth, insurance goals and preferences, preferred policy term, and insurance type. Calculate age using Java Time `LocalDate`.
- Retrieve active products and existing customer policies from the database, excluding products the customer has already availed. Model output must reference only products retrieved from the database and eligible after exclusion.
- Display a table with product code, policy name, policy type, policy term, sum insured, premium frequency, premium amount, recommendation reason (AI rationale), suitability for the customer's goals, and a Register action.
- Register opens the pre-populated policy registration interface. Save generated recommendations against the customer in PostgreSQL.

## FR-3 — Insurance policy registration (CAP-5)

### A. Registration interface
- Provide a React registration form with customer name, date of birth, and contact information auto-populated; policy type retrieved from the product; policy name pre-populated; policy term, premium frequency, and sum insured auto-populated; and premium amount retrieved from the product.
- Default policy start date to the current date. Calculate maturity date based on term. Calculate and display total premium payable from amount, frequency, and term using `BigDecimal`.

### B. Business rules and persistence
- Validate mandatory fields with Bean Validation. Reject a future date of birth and enforce the product's configured minimum and maximum entry ages.
- Validate logical consistency of start and maturity dates and require positive premium amount, sum insured, and policy term.
- Generate a unique policy identifier; prevent duplicate registration for the same customer and product.
- Calculate total premium payable and generate the installment schedule. Persist the policy and associated schedule in PostgreSQL using Spring Data JPA and appropriate transaction management.
- On success display the policy identifier and confirmation; handle validation errors, database failures, and business-rule violations appropriately.

## FR-4 — Insurance premium payment management (CAP-6)

### A. Policy search and summary
- Provide a React interface to find an existing policy by its unique identifier. Restrict customer access to authorized policies.
- Display policy identifier, customer name, policy name, policy term, start date, maturity date, total premium payable, total premium paid, and total remaining premium amount.

### B. Installment schedule
- Display a table with installment number, premium amount, due date, grace period end date, payment status (`PAID`, `PENDING`, `PARTIALLY_PAID`, or `OVERDUE`), and a checkbox to select eligible pending installments.

### C. Payment processing
- Allow selection of one or more pending installments and update payment information. Capture amount paid, payment date, and transaction details; automatically update payment status using Java 21 switch expressions or pattern matching and maintain payment history.
- If payment is made after the one-month grace period, apply a 10% penalty to the outstanding premium amount using `YearMonth` / Java Time API. Exact boundary, recurrence, and partial-payment application are open questions, not established rules.
- Recalculate outstanding amounts; prevent duplicate payments against a scheduled installment while supporting partial payments where applicable; reject payments exceeding the outstanding amount. The distinction between a legitimate subsequent partial payment and a duplicate requires idempotency rules.
- Mark a policy fully paid only when every applicable installment has been paid. Interaction with outstanding penalties remains open.

## FR-5 — Customer insurance policy search (CAP-7)

### A. Search interface
- Provide fields for customer name, policy identifier, and date of birth. Accept these exact combinations: policy identifier alone; customer name alone; policy identifier with date of birth.
- Validate criteria before searching. Scope results to the authenticated customer's authorized policies.

### B. Results
- Display all matching authorized policies in a table with policy identifier, customer name, date of birth, policy name, policy type, policy start date, policy maturity date, total premium payable, premium payment status, total premium paid, and remaining premium.
- Show an appropriate message when no records match. Support pagination or bounded retrieval for larger result sets.

### C. Technical requirements
- Use efficient Spring Data JPA queries, Java 21 records for search response DTOs, Stream API for entity-to-DTO transformations, `Collectors.groupingBy()` or suitable collectors where required, and `Optional` for single-record lookups.

## Cross-cutting user experience

- Provide form handling and validation, search and filtering, and tabular data presentation. Show appropriate loading indicators, success messages, and errors.