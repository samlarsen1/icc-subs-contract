# icc-subs-contract

The OpenAPI contract for the Subs API. Plan and standards: `../icc-subs-hq/PLAN.md`.

- `openapi.yaml` is the single definition of the API. Change it here first, then the API,
  then the app.
- `npm run lint` checks it with Spectral. Warnings fail.
- `npm run generate` writes TypeScript types to `generated/` (not committed).
- Money fields are whole pence and end in `Pence`.
- Every operation has an `operationId`, a description, a tag and its error responses.
- Do not remove or rename fields in a released version. Add new ones.
- Public repo: examples must be invented, never real people.
