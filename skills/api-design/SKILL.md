---
name: api-design
description: Designs clean, predictable, and versioned REST APIs with strict input/output contracts.
---

# API Design

Design APIs as stable contracts, never as raw database mirrors.

## Rules
1. **Resource Nouns:** Use plural nouns (`/users`, `/orders`), not verbs (`/getUsers`), and match standard HTTP methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`).
2. **Accurate Status Codes:** Return real codes (`200`, `201`, `204`, `400`, `401`, `403`, `404`, `429`, `500`)—never `200 OK` with an error body.
3. **Structured Errors:** Return a consistent JSON envelope (`code`, `message`, and failing `field` for validation errors).
4. **Pagination & Versioning:** Paginate list endpoints (`limit`/`cursor`) and version public paths (`/api/v1/...`).
5. **Validate at the Boundary:** Enforce strict request schemas before touching business logic or the database.