# Copilot Instructions

## Project Overview

This repository contains the TypeScript reference implementation of the Awesome Pizza API. It is a small Node.js/Express application used as the source of truth for matching implementations in other languages.

- Runtime: Node.js
- Language: TypeScript
- Framework: Express
- Data: in-memory arrays; there is no database or persistence layer
- Entry point: `src/api/server.ts`
- API contract: `docs/openapi.yaml`

## Repository Layout

- `src/api/server.ts` — Express middleware, route handlers, authentication, and server startup
- `src/api/database.ts` — in-memory menu and order data plus order helper functions
- `src/model/Model.ts` — shared TypeScript types
- `docs/openapi.yaml` — authoritative HTTP API contract
- `README.md` — setup and endpoint summary
- `ui/` — optional static UI assets served by Express

## Setup and Commands

- Install dependencies with `npm install`.
- Start the API with `npm start`.
- The server listens on `PORT` when set, otherwise port `3000`.
- There is no test script or build script currently configured.

Before finishing changes, at minimum run `npm start` and verify that the server remains healthy. If a change affects the API contract, validate it against `docs/openapi.yaml`.

## API Compatibility

Preserve the existing endpoint paths and JSON response shapes unless the request explicitly changes the contract.

Existing endpoints include:

- `GET /api/daily-menu`
- `GET /api/orders/{id}`
- `POST /api/orders`
- `PUT /api/orders/{id}`
- `POST /api/login`
- `GET /api/protected`
- `GET /api/admin`

When adding or changing endpoints:

1. Update `src/api/server.ts`.
2. Update `docs/openapi.yaml`.
3. Update `README.md` only when the endpoint summary or setup instructions change.
4. Preserve consistent success/error response shapes and status codes.

Typical success shape:

```json
{
  "success": true,
  "data": {},
  "message": "Operation description"
}
```

Typical error shape:

```json
{
  "success": false,
  "error": "Short error label",
  "message": "Human-readable explanation"
}
```

## Code and TypeScript Conventions

- Use strict, explicit TypeScript types and reuse types from `src/model/Model.ts`.
- Keep route handlers in `src/api/server.ts` and in-memory data/access helpers in `src/api/database.ts`.
- Match the project's existing four-space indentation and semicolon style.
- Use `const` and `let` appropriately; avoid unnecessary casts and `any`.
- Trim required string inputs and return `400` for invalid request data.
- Validate order sender and content arrays consistently for create and update operations.
- Use the existing status values: `RECEIVED`, `DELIVERING`, `DELIVERED`, and `CANCELED`.
- Keep changes small and preserve behavior for cross-language implementations.

## Validation and Testing

- Run `npm install` after dependency manifest changes.
- Use `npm start` to smoke-test the server.
- Test route behavior with HTTP requests or a test runner if one is added.
- When API behavior changes, verify representative success, validation, not-found, authentication, and authorization cases.
- Do not claim tests passed when no tests or test script exist.

## Authentication

The current authentication implementation is intentionally demo-only:

- Login credentials and bearer tokens are hardcoded.
- Do not present demo credentials or token handling as production security.
- Preserve existing demo behavior unless explicitly asked to replace it.
- `/api/protected` requires a bearer token.
- `/api/admin` expects a token payload with `role: "admin"`.

Do not add real secrets, credentials, or tokens to source files. Do not introduce unrelated security changes as part of routine API work.
