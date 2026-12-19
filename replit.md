# Green Crab Watch

_This is a prototype app for our FLL Project this year, that helps crab team volunteers monitor sites onine._

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `PORT=22333 BASE_PATH=/ pnpm --filter @workspace/web run build` for the web artifact
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

 - Database schema in lib/db/src/schema/index.ts
 - Main app frontend in artifacts/web/src/app.ts
 - Data provider api is artifacts/api-server/src/routes

## Architecture decisions

The api for database accepts site num comma seperated or date range. 

## Product



## Todo

 - Add query for time and species

## Gotchas

 - To update database, command is get_data_update, or `pnpm --filter scripts get_data_update`
 - To uptate orval config or openapi yaml, do so and run codegen. To reload api and update data.ts, go to workflows, stop, and start again. Console shows stuff

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
