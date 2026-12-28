---
name: spring-boot-feature
description: Implement or extend cart behavior, endpoints, persistence, or product-service integration in this Spring Boot service.
---

# Cart feature workflow

1. Trace the requested behavior through `CartController`, DTOs, `CartService`, `ProductServiceClient`, repositories, and tests.
2. Define the client-visible HTTP contract and the downstream product-service calls involved. Keep DTOs separate from entities and preserve established paths and error responses.
3. Keep cart rules in the service layer. Treat Feign as a failure-prone boundary and map downstream failures to the existing API error convention.
4. If schema changes are needed, use a new Liquibase changeset and preserve applied changesets.
5. Test business rules, validation, missing products, downstream failures, and persistence behavior as relevant. Run targeted tests and `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`).
