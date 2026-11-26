---
title: 'Epic 1: Secure Access and Dashboard'
type: 'feature'
created: '2026-11-25'
status: 'draft'
route: 'dispatch'
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/implementation-artifacts/epic-1-context.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** HealthDekho currently has only generated starter screens and no secure customer access or personalized policy dashboard.

**Approach:** Implement Epic 1 end-to-end: authenticate active customers with stateless JWT bearer tokens, then display only the authenticated customer's policies with complete loading, empty, and error states. The React app stores access tokens with a configurable 24-hour lifetime in `localStorage`; logout clears the token. No refresh token or server-side revocation is in scope.

## Boundaries & Constraints

**Always:** Use Java 21, Spring Boot 3.5.7, Spring Security, JPA, PostgreSQL, React, and Axios. Use sequence-generated BIGINT customer IDs, bcrypt password hashes, DTO-only REST boundaries, and customer identity derived from the validated JWT—not a request parameter. Store signing secrets in environment configuration. Configure JWT access-token expiry to 24 hours. Disable CSRF only with explicit bearer-header authentication. Write automated tests mapped to every story's acceptance criteria and pass them before completion.

**Never:** Add account registration, password recovery, refresh tokens, server-side token revocation, policy registration, payment behavior, or access to another customer's data. Do not commit credentials or signing secrets.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Login success | Active customer's email and valid password | Issue signed access JWT; client stores it and loads dashboard | N/A |
| Login rejected | Unknown, inactive, or wrong credentials | Generic authentication failure; no token issued | HTTP 401; avoid account enumeration |
| Protected request | Missing, invalid, or expired bearer token | No customer data returned | HTTP 401 |
| Policy list | Valid token for customer with policies | Return only that customer's policy summary DTOs | HTTP 200 |
| Empty policy list | Valid token; no policies | Return empty list and render empty state | HTTP 200 |
| API failure | Dashboard request fails | Show recoverable error state | Clear token and return to login on 401; otherwise preserve session and show retry feedback |
| Logout | Authenticated client | Clear stored access token and show login | N/A |

</frozen-after-approval>

## Code Map

- `health_dekho_app/src/main/java/com/demo/health_dekho_app/HealthDekhoAppApplication.java` -- existing Spring Boot entry point; retain it.
- `health_dekho_app/pom.xml` -- Java 21 / Boot 3.5.7 scaffold; add security, validation, JWT, migrations, and test dependencies as needed.
- `health_dekho_app/src/main/resources/application.yml` -- currently contains a properties-style line only; replace with valid externalized database and JWT configuration.
- `health_dekho_app/src/test/java/com/demo/health_dekho_app/HealthDekhoAppApplicationTests.java` -- only context smoke test; expand or replace with acceptance-focused tests.
- `health-dekho-ui/src/App.jsx`, `App.css`, `index.css`, `main.jsx` -- generated Vite shell; replace demo UI while retaining the React mount.
- `health-dekho-ui/package.json` -- no Axios or test runner currently; add Axios and UI test tooling/scripts.
- `_bmad-output/implementation-artifacts/epic-1-context.md` -- compiled requirements and technical context; primary feature reference.
- `_bmad-output/planning-artifacts/epics.md` -- Story 1.1 / 1.2 acceptance criteria and requirement IDs.

## Tasks & Acceptance

**Execution:**
- [ ] `health_dekho_app/pom.xml`, application config, and migration resources -- add secure, externalized stateless auth and schema support for customer, product, and customer-policy reads -- avoid in-memory/demo credentials and schema drift.
- [ ] Backend feature packages for auth, customer, and policy -- implement bcrypt-backed active-customer login, signed JWT issuance/validation, protected policy-summary API scoped from JWT subject, DTO validation, and generic errors.
- [ ] Backend tests -- cover valid/invalid/inactive login, token issuance and rejection, authorization, customer isolation, and policy result fields using an isolated test database.
- [ ] `health-dekho-ui/package.json` and UI source/styles -- implement login, token persistence and request header, logout, protected dashboard, policy table, loading/empty/error states, and responsive accessible UI.
- [ ] UI tests -- cover successful/failed login, token header and clearing, dashboard fields, empty/loading/error states, and unauthorized response handling.
- [ ] Run backend test suite, frontend tests, frontend lint, and production build; fix failures before completion.

**Acceptance Criteria:**
- Given valid active customer credentials, when the customer submits login, then the API returns a signed JWT and the app opens that customer's dashboard.
- Given invalid or inactive credentials, when login is submitted, then the API returns a generic 401 and the UI shows an appropriate error without exposing account existence.
- Given missing, malformed, or expired JWT, when a protected API is requested, then it returns 401 without customer data.
- Given an authenticated customer with policies, when the dashboard loads, then it shows all required policy fields and no other customer's policy.
- Given an authenticated customer with no policies, when the dashboard loads, then the API returns an empty list and the UI shows a meaningful empty state.
- Given policy retrieval is pending or fails, when the dashboard renders, then it shows loading or an appropriate recoverable error; a 401 clears the token and returns to login.
- Given an authenticated customer logs out, when logout is selected, then the stored token is removed and protected data is no longer rendered.
- Given either story is complete, when its mapped automated tests run, then all relevant tests pass.

## Implementation Notes


## Verification

**Commands:**
- `health_dekho_app/mvnw.cmd test` -- expected: all backend tests pass.
- `npm test -- --run` from `health-dekho-ui` -- expected: all UI tests pass.
- `npm run lint` from `health-dekho-ui` -- expected: no lint errors.
- `npm run build` from `health-dekho-ui` -- expected: production bundle builds.
