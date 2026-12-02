---
description: Guidelines for defining types in the model folder
applyTo: 'src/model/'
---

# Model Type Guidelines

## Scope

The files in `src/model/` define the shared data shapes used by the Awesome Pizza API. Keep these types synchronized with `docs/openapi.yaml` and the values stored or returned by `src/api/database.ts` and `src/api/server.ts`.

## Existing Types

- `menu_entry` represents an item in the daily pizza menu.
- `order` represents a persisted or in-memory order.
- `order.status` is restricted to `RECEIVED`, `DELIVERING`, `DELIVERED`, or `CANCELED`.
- `order.contents` is an array of order items containing a string `name` and a numeric `quantity`.

Preserve these public names and fields unless an API contract change explicitly requires a breaking change.

## Type Conventions

- Export types that are consumed outside `src/model/`.
- Use TypeScript object `type` aliases for the existing model style.
- Use explicit primitive types: `string`, `number`, arrays, and string-literal unions.
- Represent enum-like values with string-literal unions rather than plain `string`.
- Avoid `any`, `unknown`, and unsafe casts.
- Keep nested reusable structures such as order items in a named exported type when reuse or clarity improves maintenance.
- Use four-space indentation and semicolons consistently.
- Do not place runtime validation, helper functions, database access, or Express types in this folder.

## API Compatibility

When a model field changes:

1. Update `docs/openapi.yaml` to match the corresponding schema.
2. Update all database fixtures and helper functions that construct or modify the type.
3. Update route handlers that read or return the type.
4. Update README or API examples only if externally visible documentation needs changing.

For order items:

- `name` must be a non-empty string at runtime.
- `quantity` must be a positive number at runtime.

TypeScript cannot express every runtime constraint through these properties alone, so keep request validation in `src/api/server.ts`.

## Examples

```ts
export type menu_entry = {
    name: string,
    description: string,
    imageUrl: string
}

export type order_status =
    | 'RECEIVED'
    | 'DELIVERING'
    | 'DELIVERED'
    | 'CANCELED';

export type order_item = {
    name: string,
    quantity: number
}

export type order = {
    id: string,
    sender: string,
    status: order_status,
    contents: order_item[]
}
```