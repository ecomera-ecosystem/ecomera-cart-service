---
name: microservice-code-review
description: Review cart changes for domain boundaries, Feign failure handling, API compatibility, persistence consistency, and regressions.
---

# Cart service code review

Review the diff and report actionable findings by severity; do not rewrite code unless asked.

- Check controller/service/client/repository separation and avoid leaking JPA entities into API contracts.
- Check Feign request/response compatibility, timeout/error handling, and whether downstream failures are mapped safely.
- Check cart ownership, quantity rules, transaction boundaries, constraints, and Liquibase changeset immutability.
- Check input validation, authorization, sensitive logging, and relevant success/failure tests.
- Report assumptions about Redis, Product Service, or other external infrastructure that were not verified.
