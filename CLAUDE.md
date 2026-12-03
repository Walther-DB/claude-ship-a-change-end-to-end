# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project

A small Express 4 API used as a starter for the Claude Code course. Data lives in
memory and resets when the server restarts.

## Commands

- `npm install` — install dependencies
- `npm run dev` — start the server with file watching (default port 3000)
- `npm start` — start the server
- `npm test` — run tests with the Node test runner
- `npm run lint` — run ESLint

CI runs `npm install`, `npm run lint` and `npm test` on Node 22 for every push
and pull request.

## Structure

- `server.js` — creates the app and mounts the routers; only listens when run directly
- `routes/` — one router file per resource
- `db/store.js` — in-memory data helper
- `tests/` — tests using `node:test`, `node:assert` and `supertest`

## Conventions

- CommonJS (`require` / `module.exports`).
- Routes access data only through `db/store.js`.
- Each route has a short comment above it, such as `// GET /users — list every user`.
- Errors are returned as JSON: `{ "error": "message" }` with a matching status code.
- Validate request input in the route and return 400 when it is invalid.

## Rules

- Don't edit the provided grading tests (`tests/update-user.test.js`, `tests/notes.test.js`).
- Never commit `.env` or other secrets. Add new variables to `.env.example` with placeholder values.
- Keep each commit to one logical change.
- Work on a branch, not on `main`.
