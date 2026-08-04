# AGENTS.md

Express.js template that deploys to Vercel. Plain CommonJS JavaScript — no TypeScript, no build step, no linter.

## Commands

- `npm run dev` — start with nodemon + `--env-file=.env` (hot reload)
- `npm start` — run with plain node + `--env-file=.env`
- `npm test` — intentionally a placeholder that always fails (`exit 1`). Do not use it for verification.

There is no lint/typecheck/test suite. Verify changes by running `npm run dev` and hitting the routes.

## Env

Env vars are read at module top level in `api/index.js` and injected via Node's `--env-file=.env` flag (Node 20.6+, no dotenv). Copy `.env.example` to `.env` before running:
`PORT=3000`, `HOSTNAME="0.0.0.0"`, `ORIGINS="*"`.

Env is loaded once at process start — editing `.env` while `npm run dev` is running has no effect until restart.

## Architecture

- `api/index.js` is the single entrypoint. It works in two modes:
  - Locally: `server.listen(port, hostname, ...)` boots an HTTP server.
  - On Vercel: the `module.exports = server` export is used as a serverless function; `server.listen` is a no-op there.
- `vercel.json` rewrites every route (`/(.*)`) to `/api`, so all Express routes live in `api/index.js`.
- Middleware comes from the `exhandlers` package (`corsHandler`, `logHandler`, `rateLimitHandler`, `asyncHandler`, etc.), not hand-rolled.
- Route handlers must be wrapped in `asyncHandler(async (req, res) => ...)`. `notFoundHandler` and `errorHandler` are mounted last — add new routes before them. Follow the `{ success, message }` response envelope from the root route.

## Gotchas

- `.env` and `logs/` are gitignored; never commit them.
- This repo is a scaffold from `@pr4j3sh/frames`. When adding a route, follow the existing handler/middleware pattern.
