---
name: api-contract-review
description: Review cart REST endpoints and the Feign contract with Product Service, including DTOs, validation, status codes, and errors.
---

# Cart API contract review

1. Inspect the affected cart controller/DTOs, global exception mapping, and `ProductServiceClient` contract.
2. Verify paths, methods, request/response fields, validation, authentication/authorization, status codes, and error responses on both boundaries.
3. Preserve compatibility for the Angular client and Product Service unless a breaking change is explicitly required; identify affected consumers.
4. Add/update tests for valid requests, invalid quantities or identifiers, missing resources, and downstream failures. Never expose credentials or internal exception details.
