---
name: HealthDekho
type: architecture-spine
purpose: build-substrate
altitude: initiative
paradigm: layered modular monolith
scope: HealthDekho insurance management
status: draft
created: 2026-11-24
updated: 2026-11-24
binds: [CAP-1, CAP-2, CAP-3, CAP-4, CAP-5, CAP-6, CAP-7]
sources:
  - ../../../specs/spec-healthdekho-app/SPEC.md
companions:
  - ../../../specs/spec-healthdekho-app/functional-requirements.md
  - ../../../specs/spec-healthdekho-app/technology-constraints.md
  - ../../../specs/spec-healthdekho-app/database-schema.md
---

# Architecture Spine — HealthDekho

## Design Paradigm

Layered modular monolith: one Spring Boot backend with feature boundaries, serving a React client. The required service-layer business logic, DTO-only REST boundary, security, persistence and AI integration constraints are inherited from the specification.

## Invariants & Rules

### AD-1 — Single backend deployment [ADOPTED]

- **Binds:** CAP-1 through CAP-7.
- **Prevents:** Independently developed features becoming separately deployed backend services by default.
- **Rule:** Implement backend capabilities within one deployable Spring Boot application, organized by feature boundaries.

## Deferred

- Policy-term ownership and historical snapshots: resolve before implementing policy registration and product updates.
- Payment allocation, idempotency, penalty semantics and provider: resolve before payment implementation.
- Authentication/session design, AWS topology, AI model and endpoint compatibility: agree before implementation of the affected integrations.
- Remaining boundaries, ownership rules and operational conventions: define during coaching before finalizing this spine.