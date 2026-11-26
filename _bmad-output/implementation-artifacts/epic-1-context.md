# Epic 1 Context: Secure Access and Dashboard

<!-- Compiled from planning artifacts. Edit freely. Regenerate with compile-epic-context if planning docs change. -->

## Goal

Enable customers to authenticate securely and view their own registered policies on a personalized dashboard, or see a meaningful empty state when they have no policies. Customer isolation is foundational for subsequent epics.

## Stories

- Story 1.1: Sign in securely
- Story 1.2: View registered policies

## Requirements & Constraints

### Functional Requirements

- Authenticate customers with configured credentials. Successful authentication opens the dashboard; invalid credentials receive an appropriate error.
- Customer-specific information must be limited to the authenticated customer's authorized data.
- The dashboard displays policy identifier, name, type, term, start and maturity dates, premium frequency and amount, sum insured, and status.
- Show a meaningful empty state when the customer has no policies.
- Show loading and failure states while retrieving dashboard data.

### Non-Functional Requirements

- **Security:** Stateless JWT bearer authentication; React stores access tokens with a configurable 24-hour lifetime in `localStorage` and sends them in the `Authorization` header. CSRF is disabled because credentials are explicitly sent, not automatically attached. Logout clears the client token. No refresh token or server-side revocation is initially in scope.
- **API quality:** Validate requests, use appropriate error responses, and expose DTOs rather than JPA entities.
- **Usability:** Provide clear validation, loading, success, empty, and error states.
- **Verification:** Automated tests must cover each story's acceptance criteria and pass before story or epic completion.

## Technical Decisions

- Use Java 21 and Spring Boot 3.5.7 with Spring Security, Spring Data JPA, PostgreSQL, and Bean Validation.
- Keep one deployable Spring Boot backend organized by feature boundaries. Business logic belongs in services; REST boundaries use DTOs.
- The React client uses functional components, hooks, and Axios.
- Authenticate every customer-specific API request and scope policy retrieval to the authenticated customer. Never trust a client-supplied customer identifier as the authorization source.

## UX & Interaction Patterns

- Login accepts configured credentials. On success, redirect to the dashboard. Use a generic invalid-credentials message that does not reveal whether an account exists.
- The dashboard shows the customer's policies in a table, a loading indicator during retrieval, an appropriate retrieval error, or an empty-state message when no policies exist.
- Logout clears the client-side token and returns the user to the login flow.

## Cross-Story Dependencies

Story 1.1 (Sign in securely) is a prerequisite for Story 1.2 (View registered policies). Authentication and customer isolation also underpin later epics.
