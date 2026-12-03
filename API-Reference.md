# API Reference

Base path `/api`, JSON in and out. Signed-in routes need `Authorization: Bearer <token>` and a patient account.

```json
{ "success": true,  "data": {} }
{ "success": false, "error": { "code": "...", "message": "..." } }
```

| Area | Main endpoints |
|---|---|
| Accounts | `POST /auth/register`, `/auth/verify-email`, `/auth/login`, `/auth/forgot-password`, `/auth/reset-password` · `GET /auth/me` |
| Profile | `GET /account` · `PATCH /account/profile` · `POST /account/password` |
| Health record | `/record/entries`, `/record/symptoms` · `GET /record/events`, `/record/home` |
| Search | `GET /search?q=` |
| Documents | `/vault/documents` · `POST /vault/documents/:id/analyze` · `GET /documents/:id/download` |
| Visit summary | `/prep` · `POST /prep/:id/approve` |
| Sharing (patient) | `GET`, `POST /shares` · `POST /shares/:id/revoke` · `GET /shares/:id/events` |
| Sharing (public) | `POST /share-view/view`, `/share-view/translate`, `/share-view/document` |
| Assistant | `GET /assistant/status` · `POST /assistant/consent`, `/chat`, `/overview`, `/safety` |
| Notifications | `/notifications` |
| Translation | `POST /translations` |
| Health check | `GET /health` |

A row that belongs to someone else is answered as `404`, never `403`.

Parameters, bodies and error codes: [api-spec.md](https://github.com/haniyousrii18/MARJEA/blob/main/docs/reference/api-spec.md)
