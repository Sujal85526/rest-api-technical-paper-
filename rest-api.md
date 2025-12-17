# REST API — Quick Reference

A short, simple guide to REST APIs (Representational State Transfer).

## What is REST?
REST is an architectural style for networked applications. It uses standard HTTP methods to operate on resources identified by URIs. REST APIs exchange representations (usually JSON or XML).

## Key Concepts
- Resource: Any object or data (e.g., user, order) identified by a URI: `/users/123`.
- Representation: Format for resource data (commonly JSON).
- Stateless: Each request contains all information needed; server does not store client session.
- Uniform interface: Use standard methods and status codes.

## Common HTTP Methods
- GET — read a resource or list
- POST — create a resource
- PUT — replace a resource
- PATCH — partially update a resource
- DELETE — remove a resource

## Example URIs
- List users: GET /users
- Get a user: GET /users/{id}
- Create user: POST /users
- Update user: PUT /users/{id}
- Delete user: DELETE /users/{id}

## Typical Request / Response (JSON)
Request:
```json
POST /users
Content-Type: application/json

{
  "name": "Alex",
  "email": "alex@example.com"
}
```

Response:
```json
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": 42,
  "name": "Alex",
  "email": "alex@example.com"
}
```

## Useful HTTP Status Codes
- 200 OK — success (GET, PUT)
- 201 Created — resource created (POST)
- 204 No Content — success with no body (DELETE)
- 400 Bad Request — invalid input
- 401 Unauthorized — no/invalid credentials
- 403 Forbidden — not allowed
- 404 Not Found — resource missing
- 409 Conflict — duplicate or version conflict
- 500 Internal Server Error — server problem

## Headers & Content Negotiation
- Content-Type: indicates request body format (e.g., `application/json`)
- Accept: client preferred response format
- Use appropriate caching and CORS headers as needed

## Authentication & Security
- Use HTTPS
- Common approaches: bearer tokens (OAuth2), API keys, JWT
- Implement rate limiting, input validation, and authorization checks

## Pagination, Filtering, Sorting
- Pagination: `?page=2&limit=20` or cursor-based: `?cursor=abc123`
- Filtering: `?status=active`
- Sorting: `?sort=-created` (prefix for descending)

## Error Responses
Return structured error details:
```json
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
  "error": "invalid_input",
  "message": "Email is required",
  "fields": { "email": "required" }
}
```

## Best Practices (Short)
- Keep endpoints resource-oriented
- Use plural nouns: `/users`, `/orders`
- Maintain consistent status codes and error formats
- Version APIs: `/v1/users` or via headers
- Document endpoints and examples

## Minimal cURL Example
Create a user:
```bash
curl -X POST https://api.example.com/v1/users \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"name":"Alex","email":"alex@example.com"}'
```

That's the essentials — concise and practical for building and using REST APIs.