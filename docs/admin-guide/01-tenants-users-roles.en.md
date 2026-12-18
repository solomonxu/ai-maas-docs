# Tenants, Users and Roles

[English](./01-tenants-users-roles.en.md) | [简体中文](./01-tenants-users-roles.md)

> Audience: platform administrators (`PLATFORM_ADMIN`) and tenant administrators (`TENANT_ADMIN`)
> Prerequisites: logged in; platform administrators can operate across tenants, while tenant administrators can only view and manage their own tenant; after first login or a password reset, you must change your password first.
> Risk level: High (involves account enable/disable, role authorization, password reset, and tenant lifecycle)
> Verified version: verified against current repository code and APIs (2026-12-15)

## Overview

The account and permission capabilities in the admin panel are provided jointly by the frontend `/admin/**` pages and `admin-service` (`/api/v1/admin/**`), covering three types of objects:

- **Tenant**: an isolation unit within the platform, carrying code, login domain, name, description, default role, and reserved quota JSON; the default tenant ID is `0`.
- **User (AdminUser)**: a login account belonging to a tenant and able to be associated with one or more roles; supports enable/disable, soft delete, password reset, and forced password change on first login.
- **Role**: includes system built-in roles and tenant custom roles; permissions are represented as a JSON set of "module → action" pairs and can be checked in the permission matrix.

The built-in role codes are fixed as `PLATFORM_ADMIN`, `TENANT_ADMIN`, `TRAINER`, `OBSERVER`; system built-in roles reside in the default tenant (`tenantId=0`) and cannot be deleted. Tenant custom roles are maintained per tenant, and role codes are unique within a tenant.

The master switch for permission-level interception is the system setting `security.permission_enabled`, **disabled by default**; when enabled, the gateway sends interception headers based on role permissions to business services, and the service side validates "module × action" for APIs annotated with `@RequirePermission`; platform administrators are always allowed.


![Tenant management](../images/admin-guide/en/tenants.png)

*Figure 1: Tenant management*

![User management](../images/admin-guide/en/users.png)

*Figure 2: User management*

## Entry Points

- Frontend entry: "Admin Panel" in the left menu or user menu → `/admin`; only `PLATFORM_ADMIN` / `TENANT_ADMIN` see the entry.
- Page routes:
  - Overview: `/admin/overview`
  - Tenant Management: `/admin/tenants` (visible to platform administrators only)
  - User Management: `/admin/users`
  - Role Management: `/admin/roles`
  - Assistant Model: `/admin/assistant`
  - GPU Policies: `/admin/policies`
  - Metering and Quota: `/admin/usage`
  - Audit Log: `/admin/audit`
  - Playground Audit: `/admin/model-audit`
- Related APIs on this page:
  - Tenants: `GET/POST /api/v1/admin/tenants`, `GET /api/v1/admin/tenants/{id}`, `PUT /api/v1/admin/tenants/{id}`, `PUT /api/v1/admin/tenants/{id}/status?status=`, `DELETE /api/v1/admin/tenants/{id}`, `GET /api/v1/admin/tenants/options`
  - Users: `GET/POST /api/v1/admin/users`, `GET /api/v1/admin/users/{id}`, `PUT /api/v1/admin/users/{id}`, `PUT /api/v1/admin/users/{id}/status?status=`, `POST /api/v1/admin/users/{id}/reset-password`, `DELETE /api/v1/admin/users/{id}`, `PUT /api/v1/admin/users/{id}/roles`
  - Roles: `GET/POST /api/v1/admin/roles`, `GET/PUT/DELETE /api/v1/admin/roles/{id}`, `GET /api/v1/admin/permissions`
  - Self-service password change: `POST /api/v1/admin/me/password`
  - Login: `POST /api/v1/auth/token` (`username`, `password`, optional `tenantCode`/`tenantDomain`, `remember`)

## Steps

### 1. Tenant Management (Platform Administrators Only)

1. Go to "Admin Panel → Tenant Management"; the list can be searched by keyword and shows code, domain, name, description, and status; the page size defaults to 10 and is remembered locally.
2. Click "New Tenant" and fill in `code` (required, max 64, unique within tenant), `domain` (optional, spaces are trimmed and converted to lowercase on save, globally unique), `name` (required, max 128), `description`, `defaultRole` (optional built-in or custom role code).
3. List row actions include "Details", "Edit", "Disable/Enable", and "Delete":
   - Editing can change name, domain, description, default role, and status (`active` / `disabled`).
   - After disabling, users of that tenant cannot log in via tenant code or domain; the default tenant with `id=0` cannot be disabled or deleted.
   - Deletion is a soft delete and requires secondary confirmation before the operation.
4. To clear the login domain, leave the domain empty when editing and save.

### 2. User Management (Platform Administrators and Tenant Administrators)

1. Go to "Admin Panel → User Management"; you can filter by tenant among the tenant range visible to platform administrators and search by login name.
2. Click "New User" and fill in:
   - `username` login name (required, max 64, unique within the same tenant);
   - `tenantId` owning tenant (cannot be changed when editing; tenant administrators are fixed to their own tenant);
   - `displayName`, `email`, `description`;
   - `password` initial password (frontend validates at least 8 characters, backend requires 8–64 characters);
   - `roles` role checkboxes (loads the current tenant and built-in role list).
3. After creation, the user status is `active` and `mustChangePassword=true`; on first login, a password change dialog is forced; before changing the password, the gateway only allows `/api/v1/auth/**` and `/api/v1/admin/me/**`.
4. List row actions:
   - "Details" shows tenant, roles, status, `isPlatformAdmin`, `mustChangePassword`, last login time, and creation time.
   - "Edit" modifies display name, email, description, status, and roles; status or role changes request the gateway to revoke the user's refresh session.
   - "Reset Password" takes a new password (at least 8 characters); the backend resets it with `mustChangePassword=true` and revokes existing sessions.
   - "Disable/Enable" toggles `active` / `disabled`; after disabling, login fails and existing sessions are revoked.
   - "Delete" performs a soft delete and revokes sessions.
5. When no role is checked, the backend falls back to the tenant's `defaultRole`; if the tenant has no default role configured, `OBSERVER` is used.
6. The backend API `POST /api/v1/admin/users` accepts the boolean field `platformAdmin`, but the current frontend create/edit dialog does not expose this switch; when verifying the platform administrator flag, use the "Platform Administrator" field in user details and the actual JWT roles.

### 3. Roles and Permission Matrix

1. Go to "Admin Panel → Role Management"; platform administrators see a tenant selector at the top, defaulting to default tenant `0` (built-in roles only); tenant administrators are fixed to their own tenant.
2. When creating a custom role, platform administrators must first select the target tenant (`tenantId > 0`) in the tenant selector. Fill in `code` (converted to uppercase on save, unique within tenant), `name`, `description`, and check modules and actions in the permission matrix, which is saved as permission JSON.
3. List rows allow viewing details, editing (name, description, permission JSON), and deleting custom roles; system built-in roles (`isSystem=true`) do not show a delete button, and the backend also rejects deletion.
4. The default permissions preconfigured for built-in roles are as follows (they can be viewed via API/matrix and the roles actually bound to users can be adjusted):

| Role Code | Default Permission Highlights |
|---|---|
| `PLATFORM_ADMIN` | All permissions `{"*":["*"]}`; platform administrators are always allowed |
| `TENANT_ADMIN` | `tenant: read/update`, `user: create/read/update/delete`, `training: create/read/update/pause/delete`, `inference: create/read/update/wake/release/delete`, `gpu: read/release`, `quota: read/update`, `dataset: upload/read/delete`, `assistant: call/read_history/delete_history` |
| `TRAINER` | `training: create/read/update/pause/delete`, `dataset: upload/read/delete`, `inference: read`, `gpu: read`, `quota: read`, `assistant: call/read_history` |
| `OBSERVER` | `training: read`, `inference: read`, `gpu: read`, `quota: read`, `assistant: call/read_history` |

The permission catalog (`GET /api/v1/admin/permissions`) currently includes modules: `tenant`, `user`, `training`, `inference`, `imagegen`, `gpu`, `quota`, `dataset`, `assistant`, `node`; the operations for each module are subject to the API response.

### 4. Enable/Disable Permission-Level Interception

1. Log in with an administrator account and go to "Settings → Security"; only administrators can see this group.
2. Turning on the "Enable Permission-Level Interception" switch shows a secondary confirmation prompting you to confirm that role permissions are configured first; after confirmation, `security.permission_enabled=true` is updated.
3. The gateway queries effective role permissions and caches them for about 10 seconds; if querying `admin-service` fails, it fails closed (interception enabled with no permissions); platform administrators are not intercepted.
4. To disable, toggle the switch again to restore the default allow behavior.

### 5. Change Your Own Password

1. Go to "Settings → Account Security" and click "Change Password", or follow the forced dialog on first login/after a password reset.
2. Enter the old password, new password, and confirmation password; the new password must be at least 8 characters and no more than 64 characters (the frontend hint of 6 characters is only the local lower bound; the backend 8-character validation is authoritative).
3. After successful save, `mustChangePassword` is cleared and the current account session is revoked; in forced password change scenarios, you are logged out and returned to the login page.

## Fields and Permissions

| Field/Permission | Description | Default | Risk |
|---|---|---|---|
| Tenant `code` / `domain` | Tenant code and login domain; login resolution priority is code > domain > default tenant ID | None / optional | Duplicate or incorrect domain blocks login for the corresponding tenant |
| Tenant `status` | `active` / `disabled` | `active` | After disabling, tenant users cannot log in; the default tenant cannot be disabled |
| Tenant `defaultRole` | Default role code when a new user has no role specified | Empty | Falls back to `OBSERVER` when not configured |
| `quotaJson` | Reserved field for tenant quota JSON | Empty | Current quota editing is maintained in "Admin Panel → Metering and Quota" |
| User `username` | Login name, unique within tenant | None | Cannot be modified after creation |
| User `status` | `active` / `disabled` | `active` | Changing to `disabled` immediately revokes sessions and denies login |
| `mustChangePassword` | Whether to force a password change | `true` after creation/reset | When true, only authentication and password change APIs are allowed |
| `isPlatformAdmin` | Platform administrator flag | No | Together with JWT roles, affects management scope; the system protects the last platform administrator |
| Role `code` | Role code; custom roles are converted to uppercase on save | None | Unique within tenant; cannot be modified |
| Role `permissions` | JSON of module → action array | `{}` (empty matrix for new roles) | Only takes effect when permission interception is enabled; misconfiguration causes 403 |
| `security.permission_enabled` | Master switch for permission interception | `false` | Verify role permissions before enabling; failure querying admin-service fails closed |
| `ADMIN_INITIAL_PASSWORD` | Initial password for seeding platform administrator `admin` on first startup | None (required, at least 8 characters and must not be `admin`) | Weak password causes service startup failure; first login forces password change |

Permission notes: tenant APIs require `PLATFORM_ADMIN`; user and role management APIs require `PLATFORM_ADMIN` or `TENANT_ADMIN`; tenant administrator operations are automatically limited to their own tenant. Role and tenant/user changes are written to the audit log (`/admin/audit`).

## Verification

- After creating a tenant, the list shows the code and status `active`; duplicate code or domain returns a parameter error; disabling/deleting default tenant `0` is rejected.
- After creating a user, the status is `active` and `mustChangePassword=true`; logging in with the new account prompts a forced password change, and after changing the password you enter the system.
- After disabling a user, logging in with that account fails; existing sessions return 401/403 when calling business APIs; after re-enabling, login works again.
- After resetting a password, the old password becomes invalid, and logging in with the new password still requires a password change; audit logs show actions such as `reset-password`, `enable`, `disable`, `delete`, `update`, `create`.
- After deleting a custom role, it disappears from the list; system built-in roles have no delete entry and the API returns "system built-in roles cannot be deleted".
- After permission interception is enabled, a non-platform administrator without `assistant:call` receives 403 when calling assistant APIs; platform administrators can still call them. You can verify the matrix via `GET /api/v1/admin/permissions` and role details.
- When the last platform administrator is disabled/deleted, a protection error is returned; tenant users can optionally enter `tenantCode` or `tenantDomain` at login to switch to a non-default tenant.

## Risk and Rollback

- **Disabling a tenant/user** immediately blocks login and revokes sessions; to recover, simply re-enable, but confirm that the tenant default role and domain have not been modified.
- **Soft-deleting a tenant/user** does not physically remove data; if recovery is needed, the database administrator should assess recovery based on audit records, as the platform UI has no recycle bin.
- **Password reset/role changes/status changes** all trigger session revocation; users need to log in again, so notify relevant personnel before batch operations.
- **Permission-level interception** misconfiguration can cause widespread 403s; verify each role's permission matrix first and, if necessary, immediately disable `security.permission_enabled` to roll back to allow mode.
- **The last platform administrator** is protected; before changing platform administrators, keep at least two usable platform administrator accounts to avoid losing the ability to manage the platform.
- The initial administrator password and encryption keys (`MAAS_SECRET_KEY`, etc.) are sensitive deployment configuration; after modification, restart related services according to deployment documentation; do not write real passwords or Tokens into documentation or tickets.
- Operation records can be queried in `/admin/audit` by action/resource; for permission issues, combine gateway and service logs for troubleshooting.

## Related Documents

- [Deployment Environment Variables Specification](../ref/deploy-env.md)
- User Manual: Admin Panel
- Security Baseline Record
- [Notifications and Audit](./07-notifications-and-audit.md)
- [System Settings](./02-system-settings.md)
- [Deployment FAQ](../ref/deployment-faq/README.md)
