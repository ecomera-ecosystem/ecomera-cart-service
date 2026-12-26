# Ecomera Cart Service

## Project context

This Java 17 / Spring Boot 3.5.11 MVC service implements the shopping cart API. It uses Spring Data JPA/PostgreSQL, Liquibase, Redis/cache dependencies, OpenFeign for the product service, Spring Cloud Config/Eureka/Vault integrations, Actuator, and Micrometer/Brave Zipkin tracing. Code is under `src/main/java/com/ecomera/cart`, with `cart`, `client`, and `shared` packages; configuration and changelogs are in `src/main/resources`. Tests are under `src/test` and include H2 support.

The code configures client integrations; it does not prove that PostgreSQL, Redis, Product Service, Config Server, Eureka, Vault, or Zipkin are running.

## Engineering conventions

- Keep HTTP, cart use cases, Feign clients, and persistence in their existing controller/service/client/repository boundaries. Use constructor injection and focused classes.
- Treat `ProductServiceClient` as an external service boundary. Preserve its contract and handle unavailable/malformed downstream responses using established exception handling.
- Keep DTOs separate from JPA entities. Preserve cart endpoint behavior, validation, and error responses unless a compatible contract change is explicitly requested.
- Use Liquibase for schema changes, always as a new changeset; never edit an already-applied changeset. Follow existing constraints and rollback conventions.
- Avoid logging credentials, tokens, or unnecessary customer data. Do not assume cache or external infrastructure availability without verification.

## Testing and workflow

- Tests use JUnit 5/Spring Boot testing and H2. Test cart rules in isolation, controller validation/security at the HTTP boundary, and Feign behavior with controlled clients/mocks.
- Cover empty/missing carts, invalid quantities, product-service failures, and persistence constraints where relevant.
- Inspect API/client contracts, Liquibase files, and tests before editing. Keep changes focused and avoid unrelated refactoring.
- Run relevant tests and `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`). Report actual results and review the full diff.
- Do not commit, push, merge, or deploy without explicit authorization.

## Definition of Done

- Cart behavior meets acceptance criteria and remains compatible with Product Service and existing clients.
- Relevant success and failure paths are tested and verification results are reported.
- Schema work uses a new Liquibase changeset; prior changesets are untouched.
- The reviewed diff is focused, secure, and contains no secrets.
