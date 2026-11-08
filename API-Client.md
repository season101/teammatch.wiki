# api-client

TypeScript types generated from `backend/schema.yml` with openapi-typescript. The web app wraps them with openapi-fetch in `frontend/src/lib/api.ts`.

Regenerate with `make client` (or `make schema`, which does both). Don't hand-edit `schema.ts`; CI fails if it drifts from the schema.

`ws.ts` is hand-written: the chat socket frames and close codes from the WebSocket section of `docs/architecture/api.md`. Update it when that section changes.

---

_Source: [packages/api-client/README.md](https://github.com/season101/teammatch/blob/main/packages/api-client/README.md). Edit it there: changes made in the wiki are overwritten on the next sync._
