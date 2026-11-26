# PostgreSQL database design

This is the user-supplied logical schema, not executable DDL. Unspecified physical details and conflicts below require decisions before implementation.

## Design principles

- Normalize relational tables, define explicit primary and foreign keys and unique constraints, and index frequently searched fields.
- Use `BIGINT` consistently for all entity identifiers, generated from database sequences (for example, customer `id` 1001).
- Store money as `NUMERIC(19,2)` mapped to Java `BigDecimal`, dates as `DATE` mapped to `LocalDate`, and audit timestamps as `TIMESTAMP WITH TIME ZONE` mapped to `OffsetDateTime` or `Instant`.
- Keep insurance product master data separate from customer policy transactions without duplicating premium, term, or coverage rules across transactional tables.
- Persist AI recommendation requests and items separately so prompts, model metadata, generated rationale, and selected products remain auditable.

## Logical tables

### `customer`

**Purpose:** Authenticated customer profile.

**Columns:** `id` (`BIGINT`, PK, sequence-generated), `email` (unique), `password_hash` (bcrypt-encoded password; never store the raw password), `full_name`, `date_of_birth` (`DATE`, e.g. `1990-04-15`), `phone`, `status`, `created_at`, `updated_at`.

**Constraints and indexes:** `date_of_birth <= CURRENT_DATE`; index `status`.

**Relationships:** One customer has many `customer_policy` records and many `ai_recommendation_request` records; their `customer_id` foreign keys reference `customer.id`.

### `insurance_product`

**Purpose:** Insurance product master catalog.

**Columns:** `product_id` (PK), `product_code` (unique), `policy_name`, `policy_type`, `term_months`, `premium_frequency`, `premium_amount`, `sum_insured`, `min_entry_age`, `max_entry_age`, `active`.

**Constraints and indexes:** `premium_amount > 0`; `sum_insured > 0`; index `active`.

**Relationships:** One product has many `customer_policy` records and many `ai_recommendation_item` records.

### `customer_policy`

**Purpose:** Registered policy owned by a customer.

**Columns:** `policy_id` (PK), `policy_number` (unique), `customer_id` (FK → `customer`), `product_id` (FK → `insurance_product`), `start_date`, `maturity_date`, `premium_frequency`, `premium_amount`, `sum_insured`, `total_premium_payable`, `status`, `created_at`.

**Constraints and indexes:** Unique (`customer_id`, `product_id`), with no status exception specified; index `customer_id` and `status`.

**Relationships:** Many policies belong to one customer and one product; one policy has many `premium_installment` records.

### `premium_installment`

**Purpose:** Scheduled premium obligation for a policy.

**Columns:** `installment_id` (PK), `policy_id` (FK → `customer_policy`), `installment_number`, `due_date`, `grace_period_end_date`, `scheduled_amount`, `paid_amount`, `payment_status` (`PAID`, `PENDING`, `PARTIALLY_PAID`, `OVERDUE`).

**Constraints and indexes:** Unique (`policy_id`, `installment_number`); `paid_amount` between zero and `scheduled_amount + applicable_penalty`.

**Relationships:** Many installments belong to one policy; one installment has many `premium_payment` records.

### `premium_payment`

**Purpose:** Immutable premium payment transaction history.

**Columns:** `payment_id` (PK), `installment_id` (FK → `premium_installment`), `transaction_reference` (unique), `payment_date`, `amount_paid`, `penalty_amount`, `payment_method`, `created_at`.

**Constraints and indexes:** `amount_paid > 0`; index `installment_id` and `payment_date`.

**Relationships:** Many payments belong to one installment.

### `ai_recommendation_request`

**Purpose:** Capture each recommendation interaction.

**Columns:** `recommendation_request_id` (PK), `customer_id` (FK → `customer`), `insurance_goals`, `preferred_term`, `preferred_policy_type`, `calculated_age`, `model_name`, `model_version`, `prompt_version`, `requested_at`.

**Constraints and indexes:** Index `customer_id` and `requested_at`.

**Relationships:** Many requests belong to one customer; one request has many `ai_recommendation_item` records.

### `ai_recommendation_item`

**Purpose:** Products returned for a recommendation request.

**Columns:** `recommendation_item_id` (PK), `recommendation_request_id` (FK → `ai_recommendation_request`), `product_id` (FK → `insurance_product`), `rank_order`, `recommendation_reason`, `suitability`, `selected_for_registration`.

**Constraints and indexes:** Unique (`recommendation_request_id`, `product_id`); referenced product must exist and be active at generation time.

**Relationships:** Many items belong to one request and one product.

## Open design questions

1. The no-duplication principle conflicts with `customer_policy` carrying `premium_frequency`, `premium_amount`, and `sum_insured` also present on `insurance_product`. Are these intentional historical snapshots, or should the transactional columns be removed? How are historic terms retained when a product changes?
2. Auditability requires prompts, but the request columns list only `prompt_version`, not prompt content or a reference to it. What prompt or reference should be persisted, and what privacy, access, and retention controls apply?
3. `applicable_penalty` appears in the installment bound but is not a defined column. Where is the penalty represented, and how can the bound be enforced consistently with partial payments and history?
4. A payment references one installment and has a globally unique transaction reference. If a single transaction covers multiple installments, how should its reference and allocations be represented?
5. `BIGINT` identifiers are selected consistently, with sequence-generated primary keys (customer `id` is the primary key). Define remaining physical types, lengths, nullability, defaults, statuses, delete behavior, migration strategy, and indexes. Define how time-dependent DOB validation is enforced safely over time.
6. Confirm whether unconditional customer/product uniqueness should block re-registration after cancellation, expiry, or maturity. Define enforcement of the active-at-generation requirement without invalidating historical recommendations after a product is deactivated.