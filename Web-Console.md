# Web Console

The web console (the "panel") is a single-page application written with Vue 3, TypeScript and Vite. It is a client of the REST API in `kingres/api/openapi.yaml` and of nothing else ([ADR 0017](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0017-vue-for-the-web-panel.md) chose Vue; the Go backend and the OpenAPI-first contract are unchanged from ADR 0016). `kingresd` embeds the production build and serves it on every node, so every server has a console ([ADR 0014](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0014-one-package-panel-on-every-node.md)). See [[Control Plane and REST API]].

Status: phase 3 (panel) is done; later phases added pages. The console README says the generated API files follow contract 0.12.0 while the contract is at 0.13.0, so the newest text-only revision is not reflected in them.

## Pages

The information architecture is a first-run wizard, a **Cluster** scope and a **This server** scope. The page files in `kingres/web/src/pages` are:

- Setup wizard (create a cluster or join one), Login.
- Dashboard, Servers and Server detail, This server.
- Databases and Database detail, Shards (bucket grid), Replication, Rebalance.
- Tasks, Alerts, Logs.
- Security (roles, grants, network access), Settings, Configuration (PostgreSQL parameters from the console, phase 13).
- Workbench (SQL query), Ledger (status, verification, anchoring, client keys, bundles, audit of the publication).
- Failover dialogs, progress and report, the settings of automatic failover with its counter and banner, switchover of a group and restore of preferred primaries.

Navigation and buttons change with the signed-in cluster role (`kingres_admin`, `kingres_ops`, `kingres_readonly`, `kingres_stats`); an action that the role may not take is disabled with its reason.

## Try it without a server

```
cd kingres/web
npm ci
npm run dev        # http://localhost:5173 with an in-memory mock API
```

Sign in with `admin`, `ops`, `viewer` or `metrics` and the password `demo-password`. The mock cluster has three servers, a map group, three shard groups and two databases. `npm run dev:backend` uses a proxy to a real `kingresd` at `127.0.0.1:8091`. URL switches such as `?mock=uninitialized`, `?mock=hostile` and `?unsupported=listAlerts` show the first-run wizard, hostile names and the "not available on this server version" state.

## Tests

- `npm test` (Vitest and Testing Library against the mock, about 15 seconds): problem messages, task polling, roles, wizard, pages, accessibility with axe, hostile names, session reset, contract check that the mock covers every operation, and the contrast of the colour tokens.
- `npm run test:browser`: a real Chrome or Edge for layout at 1366, 683 and 320 px, keyboard use, axe, and the production build under the content security policy.
- `npm run typecheck`, `npm run lint`, `npm run api:check` (generated types match the contract), `npm run brand:check`.
- An end-to-end run against a real `kingresd` is described in the README.

The panel has been independently reviewed ([web panel](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-14-web-panel.md), [0.5](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-15-web-panel-0.5.md)); the later failover and ledger parts were checked against the server code by their authors, and the README lists what is not reviewed.

## Known limits

From the README: the SQL editor is a plain textarea, the replication page is a table, not a graph, and charts are simple SVG lines without zoom or tooltips. The workbench has no read-only mode because the API has none; it says "Mode: read-write". A statement cannot be cancelled after a reload because its id is not kept. Database or table names `.` and `..` cannot be opened by address. The ledger summary of a database says "Last check passed", never "verified". The Ledger console's anchoring tab depends on server code whose review has open findings (see [[Ledger]]).

## What the server must send

The server must serve `index.html` for every path that is not a file and does not start with `/api/`, send the security headers and a content security policy, and set the session cookie with the attributes in [[Security Model]]. These rules are tested on the server side.

## Sources

- [kingres/web/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/web/README.md)
- [kingres/web/DEPENDENCIES.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/web/DEPENDENCIES.md)
- [kingres/api/openapi.yaml](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/api/openapi.yaml)
- [kingres/docs/adr/0014-one-package-panel-on-every-node.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0014-one-package-panel-on-every-node.md)
- [kingres/docs/adr/0016-go-backend-react-frontend-openapi-first.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0016-go-backend-react-frontend-openapi-first.md)
- [kingres/docs/adr/0017-vue-for-the-web-panel.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0017-vue-for-the-web-panel.md)
- [kingres/docs/reviews/2026-11-14-web-panel.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-14-web-panel.md)
- [kingres/docs/reviews/2026-11-15-web-panel-0.5.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-15-web-panel-0.5.md)
