---
applyTo: "**"
---
# API Contracts & Integration Agreements

This file defines the shared contracts between agents.
**Any agent that changes an API endpoint, request/response shape, or DB schema MUST update this file.**

---

## Conventions

### Response Envelope (all Flask endpoints)
```json
{
  "data": { },
  "error": null,
  "meta": { "page": 1, "total": 100 }
}
```
On error:
```json
{
  "data": null,
  "error": { "code": "VALIDATION_ERROR", "message": "..." }
}
```

### Authentication
- Method: JWT in `httpOnly` cookie (`access_token`)
- Refresh: separate `refresh_token` cookie
- React sends cookies automatically via `axios` with `withCredentials: true`
- Flask reads token from cookie, NOT from `Authorization` header

### Base URL
- Local dev: `http://localhost:5000/api/v1`
- Production: `https://<domain>/api/v1`
- React uses env variable: `VITE_API_BASE_URL`

---

## Endpoint Registry

> Agents: add new endpoints here when created. Mark deprecated endpoints with ~~strikethrough~~.

| Method | Path | Owner Agent | Request body | Response `data` | Auth required |
|--------|------|-------------|--------------|-----------------|---------------|
| GET | `/health` | Flask Developer | — | `{ status: "ok" }` | No |

---

## Database ↔ Backend Contract

> Database Agent defines models. Flask Developer consumes them. Conflicts go here.

| Table / Model | SQLAlchemy class | Flask Blueprint | Notes |
|---|---|---|---|
| *(add rows as models are created)* | | | |

---

## Frontend ↔ Backend Contract

> React Frontend defines what it needs. Flask Developer implements it. Mismatches go here.

### TypeScript interfaces (source of truth for request/response shapes)
> React Frontend agent maintains these. Flask Developer must match them.

```typescript
// Add interfaces here as they are defined
```

---

## Known Integration Issues / Open Questions

> Agents: log unresolved cross-team conflicts here so the Orchestrator can resolve them.

*(none yet)*
