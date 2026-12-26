---
name: integration-testing
description: Test cart behavior involving Spring MVC, JPA/H2, Liquibase, or the Product Service Feign boundary.
---

# Cart integration testing

1. Follow existing JUnit 5 and Spring Boot test conventions. Use Mockito for isolated service behavior and Spring tests for HTTP or wiring behavior.
2. Use H2 only for behavior it models adequately; test PostgreSQL-specific migration or constraint semantics with the appropriate real database environment when available.
3. Stub or control Feign responses for success, not-found, timeout, and server-error paths. Do not depend on a live Product Service for ordinary tests.
4. Cover invalid input, empty/missing carts, persistence constraints, and failure propagation relevant to the change.
5. Run targeted tests and `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`); report container or environment limitations.
