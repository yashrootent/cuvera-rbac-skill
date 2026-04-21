---
name: cuvera-rbac
description: Use when working on anything auth/authorization/permissions/roles related inside the Cuvera platform (12 microservices excluding integration-service). Covers where RBAC data lives, how JWTs flow, how `authorize()` works across services, multi-tenant scoping, and the three role-assignment paths. Trigger on keywords like "RBAC", "permission", "role", "authorize", "JWT", "tenant", "auth-service", "PolicyBinding", "GroupMembership", "AccessGrant".
---

# Cuvera RBAC Skill

Mental model and operating rules for touching authorization code in the Cuvera platform.

## The One Rule

> **`auth-service` is the only brain.** Every other service is a thin client. If you're tempted to add a role/permission check that doesn't go through `auth-service`, you're wrong — revisit.

## Platform Shape (relevant slice)

- 12 Node/TS microservices (plus `backstage` in Python; outside the `@cuvera/commons` flow).
- Repos root: `/Users/yashpatilrootent/Developer/complete_cuvera/project-root/repos/`.
- RBAC authority: `auth-service`.
- Shared helpers: `@cuvera/commons` (`extractUserPrincipal`, `setTenantContext`, `authorize`).
- Ignore `integration-service` for RBAC reasoning.

## Trust Flow (memorize this)

```
UI  ──login──▶  auth-service  ──JWT(roles[], tenantId)──▶  UI
UI  ──Bearer──▶  Gateway  ──verify JWT──▶  sets headers (user-id, tenant-id, roles)
Gateway  ──▶  Microservice
Microservice: extractUserPrincipal() → setTenantContext() → authorize('resource:action')
authorize() ──HTTP POST──▶  auth-service /rbac/check-permission  ──▶  allowed:true|false
```

Downstream services **do not re-verify JWTs**. They trust gateway-set headers.

## JWT Payload Shape

```ts
{ id, email, name, tenantId, roles: string[], employeeId?, department?, designation?, iat, exp }
```
- Signed HS256 with `JWT_SECRET` (24h) / `JWT_REFRESH_SECRET` (30d).
- `roles` are role *names*; permissions are resolved server-side each request.

## RBAC Data Model (auth-service, MongoDB)

| Collection | Purpose |
|---|---|
| `Permission` | Catalog keyed by `resource:action` (e.g. `journal:create`). Platform-wide (not tenant-scoped). |
| `Role` | Tenant-scoped (`tenantId` or `"system"`). Holds `permissions: string[]`. |
| `PolicyBinding` | User↔Role assignment. `scope: 'global' | 'group'`. TTL via `expiresAt`. |
| `GroupMembership` | User in a Group with a Role + `visibilityDepth` + `isLeader`. Auto-syncs a matching `PolicyBinding`. |
| `Group` + `GroupType` | Hierarchical org structure. `parentGroupId` enables nesting. |
| `AccessGrant` | Ad-hoc per-user permission override. Anti-escalation: grantor must hold the perm. |

**Permission resolution order** (short-circuit):
1. `AccessGrant` → 2. `PolicyBinding → Role → permissions[]` → 3. legacy `User.roles[]` → else **DENY**.

## What to Do / Not Do

### ✅ DO
- Use `authorize('<resource>:<action>')` from `@cuvera/commons` at the route level.
- Use `extractUserPrincipal()` + `setTenantContext()` in every new service's `app.ts`.
- Use `req.user.tenantId` (or `getTenantId(req)` helper) for all DB queries — never trust query/body tenant params alone.
- Name permissions `resource:action`, lowercase, colon-separated.
- Add new system permissions via the `Permission` collection and assign them into `Role.permissions[]`.
- Check `isSystem: true` before mutating seed roles/permissions — system entries are immutable.

### ❌ DO NOT
- Do **not** add local role arrays / enums in other microservices. Roles live in `auth-service` only.
- Do **not** verify JWTs inside downstream services. The gateway does it.
- Do **not** confuse `procurementRole` (cuvera-core-service, HR hiring metadata) with auth roles.
- Do **not** perform record-level authorization via `authorize()` — it's coarse-grained. Filter by `tenantId` and owner fields in the handler.
- Do **not** bypass the anti-escalation check when creating `AccessGrant`s.
- Do **not** cache permission responses without thinking about invalidation — `auth-service` has no push-invalidation today.

## Common Tasks — Recipes

### Add a new permission-protected endpoint
1. Pick name: `<resource>:<action>` (e.g. `meeting:archive`).
2. Insert into `Permission` collection (or seed script in `auth-service/src/scripts/`).
3. Assign to appropriate `Role.permissions[]`.
4. In the target service route: `router.post('/archive', authorize('meeting:archive'), handler);`
5. Ensure `extractUserPrincipal()` + `setTenantContext()` are mounted in that service's `app.ts`.

### Add a new role
- POST to `auth-service` `/rbac/roles` with `{ tenantId, name, permissions[] }`.
- Or seed via `auth-service/src/scripts/seedMenus.ts` for system defaults.
- Do NOT mark `isSystem: true` unless it's a platform default.

### Assign a role to a user
- Global: POST `/rbac/roles/:id/bind` (or equivalent `PolicyBinding` creation) with `scope: 'global'`.
- Team-scoped: add user to a Group via `/rbac/groups/:groupId/members` — auto-creates the group-scoped `PolicyBinding`.

### One-off permission override
- Use `AccessGrant` via `/rbac/grants`. Grantor must have the permission themselves.

### Debug "why can't this user do X?"
1. `GET /rbac/users/:userId/effective` — flattened permission set.
2. `GET /rbac/users/:userId/memberships` — groups & roles.
3. Check `AccessGrant` docs directly (grantee + active).
4. Confirm request carries `tenant-id` header matching user's `tenantId`.
5. Verify `AUTH_SERVICE_URL` env var in the calling service.

## Permission Naming Conventions

- `<resource>:<action>` — lowercase, colon-delimited.
- Examples: `journal:create`, `rbac:update`, `meeting:delete`.
- Named roles you'll see in menus: `user`, `admin`, `superAdmin`, `support`, `HR`, `HOD` — these are tags, not checks.

## Multi-Tenancy

- Every RBAC collection (except `Permission`) is tenant-keyed.
- `tenantId: "system"` = platform-wide defaults.
- Tenant resolution priority (cuvera-core-service `getTenantId`):
  `req.user.tenantId > x-tenant-id header > ?tenantId query > body.tenantId`
- `meeting-service` sets `connectionManager.setDBPrefix('meeting')` — DB names are prefixed per tenant.

## Key Files to Read First (absolute paths)

```
/Users/yashpatilrootent/Developer/complete_cuvera/project-root/repos/
  auth-service/src/models/rbac/*.ts
  auth-service/src/services/rbacService.ts
  auth-service/src/controllers/rbacController.ts
  auth-service/src/routes/rbacRoutes.ts
  auth-service/src/utils/jwt.ts
  auth-service/src/middlewares/auth.ts
  auth-service/src/interfaces/{auth,rbac}.interface.ts
  cuvera-core-service/src/models/teamRbac.ts
  cuvera-core-service/src/utils/authUtils.ts
  cuvera-ui/src/utils/auth.ts
```

Shared lib (consumed by all Node services):
```
@cuvera/commons/dist/principal.js     # extractUserPrincipal
@cuvera/commons/dist/authorize.js     # authorize(permKey)
```

## Known Gaps (flag these in reviews)

- No permission caching — every protected call round-trips to `auth-service`.
- No record-level ACLs — handlers must filter manually.
- No role inheritance — hierarchy via `Group.parentGroupId` + `visibilityDepth` only.
- No visible service-account / m2m flow — event consumers and cross-service sync calls operate outside RBAC.
- `backstage` (Python) must reimplement the header-principal contract — audit separately.

## When In Doubt

Read `CUVERA_RBAC.md` in the workspace root — it has the full diagrams (trust flow, ER, resolution, per-service breakdown).
