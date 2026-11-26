# Technology and implementation constraints

## Backend
- Mandatory Java 21 and Spring Boot 3.5.7; Spring Web REST APIs; Spring Security authentication and authorization; Spring Data JPA; PostgreSQL; Spring AI; Bean Validation.
- Use `spring-ai-starter-model-bedrock-converse` for Spring AI recommendations. This is an integration starter, not a model ID. Model, endpoint, region, authentication, starter version, and compatibility with the previously requested Bedrock Mantle endpoint remain unresolved; verify them before implementation.
- Use appropriate exception handling and HTTP status codes. Deploy to AWS; specific AWS services and deployment topology are not yet specified.
- Follow the supplied layered architecture: Controller → Service → Repository → Entity/DTO → AI Integration. Keep business logic strictly in services. Integration details and dependency direction require architectural clarification.
- Frontend/backend communication uses DTOs; never expose JPA entities through REST APIs.
- Maintain appropriate entity relationships and database constraints, environment-specific configuration properties, and transactions wherever required. Follow the supplied logical design in the database schema companion; physical details and noted conflicts remain open.
- Persist recommendations as required; never substitute AI for deterministic business validations or financial calculations.

## Frontend
- React.js functional components and hooks, form handling and validation, Axios REST integration, search, filtering, and tables.
- Provide appropriate loading indicators, success messages, and error handling.