---
name: Frontend API organization
overview: "Server data stays in TanStack Query. Each feature owns plain fetch functions plus query hooks. Zustand keeps only the session. Issues #30–#33 add the users feature on that split, starting with the list."
todos:
  - id: query-defaults
    content: Set QueryClient so 4xx ApiError responses are not retried; clear the cache on logout and unauthorized.
    status: in_progress
  - id: users-list-api
    content: "With issue #30, add features/users types, listUsers, query keys, useUsersQuery, and cached option loaders."
    status: pending
  - id: users-mutations
    content: "Add create, update, deactivate, delete, and temporary-password hooks with the issues that use them (#31, #32, #33)."
    status: pending
isProject: false
---

# Frontend API calls with TanStack Query

Yes. [docs/architecture-decisions-react.md](c:/web/AIPLY/learn_react/experiment/docs/architecture-decisions-react.md) already decided this (AD-R03 and AD-R04), and the app already follows the first half of it.

- **TanStack Query** holds lists, details, and mutations.
- **Zustand** holds the logged-in user only. Entity lists do not go there.
- **`apiFetch`** in [src/shared/api/client.ts](src/shared/api/client.ts) stays the only HTTP wrapper: bearer token, one refresh on 401, `ApiError`.
- Login already does this: [src/features/auth/auth-api.ts](src/features/auth/auth-api.ts) is a plain function, and [src/features/auth/login-form.tsx](src/features/auth/login-form.tsx) calls it from `useMutation`.

Screens never call `fetch` or `apiFetch`. They call a feature hook.

```mermaid
flowchart LR
  screen[Users page or form]
  hook[Feature hook]
  api[Feature API function]
  client[apiFetch]
  screen --> hook --> api --> client
```

## Where files live

A feature owns its DTOs, API functions, query keys, and hooks. Shared code stays the client and `ApiError`.

```text
src/features/users/
  users-types.ts
  users-api.ts
  users-keys.ts
  use-users-query.ts
  use-user-mutations.ts
  use-temporary-password.ts
  index.ts
```

Hooks land with the issue that needs them, not as an unused skeleton.

- **#30 Users list:** `listUsers`, `useUsersQuery`, and the manager/PDP option queries.
- **#31 Create user:** `createUser` and `useCreateUser`. The create response includes `temporaryPassword`; the form shows it once. Query does not cache that secret.
- **#32 Edit and inactive:** `updateUser`, `deactivateUser`, `deleteUser`, and their mutations.
- **#33 Temporary password:** `GET/POST /users/:id/temporary-password` and `POST /users/me/password`. `mustChangePassword` is a session flag in Zustand, read by a route guard. It is not a query.

## Query keys and invalidation

Keys live in `users-keys.ts` and include every value that changes the response.

- `['users', 'list', params]` for the page. `params` is the server query: filters that have a value, `sortBy`, `sortOrder`, and the API page.
- `['users', 'options', { role }]` for the manager and PDP dropdowns.
- `['users', 'detail', id]` when a screen loads one user.
- `['users', 'temporary-password', id]` only while a super user has asked to reveal it.

The data view page index is zero-based. The API page is one-based. `listUsers` adds one. The page passes the view state in and does not know about that offset.

Mutations that change the list (`create`, `update`, `deactivate`, `delete`, new temporary password) invalidate `['users']`. Logout in [src/app/app-shell.tsx](src/app/app-shell.tsx) and the unauthorized handler call `queryClient.clear()` so the next session does not reuse the previous user’s rows.

Dropdowns still take `loadOptions: () => Promise<...>`. Those functions call `queryClient.fetchQuery` with the options key, so the manager and PDP lists are cached and shared with the page.

## Query client defaults

[src/app/providers.tsx](src/app/providers.tsx) currently uses `new QueryClient()` with the library defaults, which retry a failed query three times. `apiFetch` already retries once after a refresh. The client should retry only when the failure is not an `ApiError` with status under 500. Mutations stay at zero retries. `ApiError` messages stay the form and alert text, the same way login does it.

## What the users page owns

The page keeps filter, sort, and page state and passes that object to `useUsersQuery`. The data view stays presentational: `filteringMode="server"`, `sortingMode="server"`, `paginationMode="server"`, `rows={query.data?.data}`, `total={query.data?.total}`. Loading and error come from the query result, not from the data view.
