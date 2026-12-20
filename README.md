# icc-subs-contract

Subs API contract: the OpenAPI spec that `icc-subs-api` implements and `icc-subs-app`
consumes. The plan and standards are in
[icc-subs-hq](https://github.com/samlarsen1/icc-subs-hq).

Status: first draft covering the January release (sign-in, children, paying for a training
session, coach paid list, cash marks, Stripe webhook).

```sh
npm install
npm run lint       # Spectral, warnings fail
npm run generate   # TypeScript types into generated/
```

Not done yet: a breaking-change check against the last release, and publishing the generated
client as a package.
