---
title: HealthDekho – Insurance Management System
status: draft
created: 2026-11-24
updated: 2026-11-24
---

# PRD: HealthDekho – Insurance Management System

## Purpose and vision

HealthDekho modernizes manual insurance operations to reduce delays and improve customer insights. Customers can securely access their policies, discover and register for insurance products, manage premium payments, and receive personalized AI-assisted recommendations. This draft captures the supplied assessment requirements; unresolved product decisions require confirmation.

The assessment is intended to be production-type. Detailed customer journeys, functional requirements, and entity schemas will be developed when the specification is created. This PRD remains a draft until the open questions are resolved or explicitly deferred.

## Target user

Customers need a secure way to find, register for, and manage insurance policies, review payments, and discover suitable products.

## Functional requirements

### Secure access
- **FR-1:** Customers can authenticate and securely access their information.

### Dashboard and discovery
- **FR-2:** Authenticated customers can view their registered insurance policies on a personalized dashboard.
- **FR-3:** Customers can view available insurance products they have not already registered for.
- **FR-4:** Customers can search their insurance policies.

### Recommendations and registration
- **FR-5:** Customers can receive AI-based insurance policy recommendations informed by customer information and preferences.
- **FR-6:** Customers can register for policies from the available-policy listing or from AI-generated recommendations.
- **FR-7:** AI-generated recommendations are persisted wherever specified.
- **FR-8:** Deterministic business validation remains authoritative; AI does not replace it.

### Premium payments
- **FR-9:** Customers can manage premium payments and view their payment history.
- **FR-10:** Deterministic financial calculations remain authoritative; AI does not replace them.

## Quality and delivery constraints

- Secure authentication and authorization protect customer access.
- Input validation, appropriate error handling, and HTTP status codes support reliable interactions.
- The customer interface provides loading indicators, success messages, and error handling.
- The application is deployed on AWS.
- The mandatory technology stack, architectural boundaries, persistence, and configuration requirements are captured in [addendum.md](addendum.md).

## Open questions

1. Is claim processing an assessed functional requirement, or background context? Its workflows are not specified in the supplied capabilities.
2. What customer data and preferences are available for recommendations, and when must recommendations be persisted?
3. What payment methods, payment provider, premium rules, and payment outcomes are required?
4. What authentication, customer onboarding, and account-recovery flows are required?
5. What policy search criteria, registration eligibility rules, and policy lifecycle states apply?
6. What success criteria, assessment acceptance criteria, and applicable privacy or insurance regulations should be used?