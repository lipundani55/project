# HealthDekho — Technical constraints from the assessment

These are supplied implementation constraints, not additional product decisions.

## Backend
- Java 21 (mandatory), Spring Boot 3.5.7, Spring Web REST APIs, Spring Security, Spring Data JPA, PostgreSQL, Spring AI, and Bean Validation.
- Appropriate exception handling and HTTP status codes; AWS deployment.
- Layered architecture: Controller → Service → Repository → Entity/DTO → AI Integration. Business logic belongs in the service layer.
- Use DTOs for frontend/backend communication; never expose JPA entities directly through REST APIs.
- Maintain entity relationships and database constraints, environment-specific configuration properties, and transaction management wherever required.
- Persist AI-generated recommendations wherever specified. AI must not replace deterministic business validations or financial calculations.

## Frontend
- React.js with functional components and hooks, form handling and validation, and REST integration using Axios.
- Search, filtering, and tabular data presentation; loading indicators, success messages, and error handling.