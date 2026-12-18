# Getting Started

[English](./01-getting-started.en.md) | [简体中文](./01-getting-started.md)

> Intended roles: business users, algorithm engineers, tenant operators, and administrators using the OpenMaas console for the first time.
> Prerequisites: An administrator has created the account and provided the initial password; the browser can reach the console address provided by the deployment (for the local source Quickstart, the console is `http://localhost:5173` and the gateway is `http://localhost:18080`).
> Verified version: OpenMaas v0.2.1.

## Overview

OpenMaas provides one-stop management across the model lifecycle: "Base Model → Dataset → Training → Model Artifact → Inference Service → Model Evaluation". This chapter helps new users complete their first login, change the initial password, and understand platform roles, session rules, and basic operations. After completing this chapter, continue with "Interface and Navigation", then proceed to the Base Models and Datasets chapters as needed.


![Login page](../images/user-guide/en/login.png)

*Figure 1: Login page*

## Intended Roles and Prerequisites

- **First-time login users**: including platform administrators, tenant administrators, training staff (`TRAINER`), observers (`OBSERVER`), and users with custom roles.
- **Account**: Created and assigned a role by an administrator in the "Admin Panel"; administrators can reset passwords in the user details.
- **Browser**: A recent version of Chrome, Edge, or Firefox is recommended; the console is a single-page application and requires local storage and cookies to be allowed.
- **Network**: The browser must be able to reach the console entry point and the `/api/v1` gateway APIs; if the page reports a network error, first confirm that the gateway and backend services are running.

## Page Entry Points

- Login page: `/login` (visiting any protected page while logged out automatically redirects here with a `redirect` parameter).
- Home page after login: `/` (Dashboard).
- Session expiration redirects to `/login?expired=1` and shows "Login expired, please log in again".
- Visiting `/login` while logged in automatically returns to the home page.

## Steps

1. Open the console address to enter the login page.
2. Use the language dropdown in the top-right corner to select the interface language (the selection is saved in the current browser and takes effect immediately on the login page).
3. Fill in the login form:
   - **Username**: Enter the login name provided by the administrator.
   - **Password**: Enter the password; click the eye icon on the right side of the input box to toggle show/hide.
   - **Remember me**: Checked by default. When checked, credentials are stored in `localStorage` and persist after closing the browser; when unchecked, they are stored in `sessionStorage` and expire after closing the tab.
   - **Tenant login**: Needed only for multi-tenant deployments. When checked, fill in the **Tenant Code** or **Tenant Domain**; leave blank for single-tenant deployments. Tenant code takes precedence over tenant domain.
4. Click "Login". After successful login, the gateway issues a JWT, and the frontend includes `Authorization: Bearer <token>` and `X-Tenant-Id` in subsequent requests.
5. **On first login or after a password reset**, the platform displays a non-dismissible "Change Password" dialog stating "You must change the initial password before continuing on first login". Enter the old password, new password, and confirm new password, then save:
   - The new password must be 8–64 characters (final validation is on the server; the frontend first checks that the length is at least 6 characters and both entries match);
   - Both new password entries must match;
   - After a successful change, you are automatically logged out and returned to the login page; log in again with the new password.
6. After login, you enter the dashboard; the left navigation shows visible menus based on your role. Click the username in the bottom-left corner to open "Settings", "Admin Panel" (visible to administrators), or "Log Out".
7. When you log out actively, the frontend clears the local session and revokes the refresh session with the gateway (network failures do not block local logout), then returns to the login page; active logout does not retain the last visited location.

### Login Error Messages

| Message | Meaning and Handling |
|---|---|
| Please enter username and password | Username or password is empty |
| Invalid username or password | Incorrect account or password; the server returns `401` / `40100` |
| Account is not authorized or has been disabled | Account status is abnormal or the current tenant is unavailable (`403`) |
| Too many attempts, please try again later | Login rate limit triggered (`429`); wait and retry |
| Unable to connect to the service, please check the network or gateway | Network error or gateway unreachable |

> The platform no longer provides an `admin/admin` default weak-password fallback. The initial administrator account is seeded via `ADMIN_INITIAL_PASSWORD` at deployment time and is forced to change the password on first login; static accounts are only enabled when a non-weak password is explicitly configured.

### Roles and Permissions Overview

The console UI shows or hides entry points based on the roles in the JWT; actual API authorization is enforced by the gateway and each service. Built-in roles include:

| Role Code | Description | Typical Permissions |
|---|---|---|
| `PLATFORM_ADMIN` | Platform administrator, cross-tenant | All permissions; can access the Admin Panel, tenant management, and security settings |
| `TENANT_ADMIN` | Tenant administrator | Management capabilities within the tenant: users, training, inference, GPU read/release, quotas, datasets, Assistant, etc. |
| `TRAINER` | Training staff | Create/view/modify/pause/delete training jobs; upload/view/delete datasets; read-only access to inference and GPU, etc. |
| `OBSERVER` | Observer | Read-only capabilities for training, inference, GPU, quotas, and Assistant conversations, etc. |

Administrators can create custom roles and configure a "module × action" permission matrix. "Enable permission-level interception" in the "Global Security" section of the Settings page is off by default; when enabled, APIs are intercepted according to role permissions (platform administrators are always allowed), and changes take effect in about 10 seconds.

### Sessions and Re-login

- The Access Token is valid for **1800 seconds** (30 minutes) by default; the frontend automatically renews it while the user is active in the foreground, but background tabs do not proactively renew.
- Sessions are also constrained by an idle timeout (default 1800 seconds) and an absolute limit (default 43200 seconds; 604800 seconds when "Remember me" is checked).
- When a request receives `401`, the frontend first attempts to refresh the token and replay the original request; if refresh fails, it clears the local session and redirects to the login page.
- When redirected due to session expiration, the platform records the current page (path, query parameters, and anchor); after re-login, you automatically return to the page before expiration. If the source address is invalid or not an in-site path, you return to the home page.

## Field Reference

| Field | Description | Required | Default |
|---|---|---|---|
| Username | Login account name | Yes | Empty |
| Password | Login password | Yes | Empty |
| Remember me | Retain login state across browser sessions when checked | No | Checked |
| Tenant login | Expand tenant options for multi-tenant deployments | No | Unchecked |
| Tenant code | Unique tenant code; leave blank for single-tenant; takes precedence over domain | No | Empty |
| Tenant domain | Used to resolve the tenant by domain | No | Empty |
| Old password | Current password when changing password | Yes | Empty |
| New password | New password, 8–64 characters | Yes | Empty |
| Confirm new password | Re-enter the new password; must match the previous field | Yes | Empty |

## Verify Result

- After successful login, you are redirected to the dashboard (or the page visited before login), and navigation groups accessible to the current account appear on the left.
- When the `mustChangePassword` value returned by login is true, a mandatory password change dialog appears in the center of the page and cannot be closed; after a successful change, you return to the login page and can log in normally with the new password.
- The account menu in the bottom-left corner shows the current username; after clicking "Log Out", you return to the login page and can no longer access protected pages.
- If you receive an unauthorized response immediately after a successful login, verify the gateway authentication configuration and whether the account role is correct.

## FAQ

- **Logged out back to the login page immediately after login?** Check that the system time is correct, the account has not been disabled or had its password changed, and that the gateway and Redis are healthy; changing a password, disabling an account, or changing a role attempts to revoke that user's existing sessions. See [Platform Troubleshooting](../ref/troubleshooting.en.md).
- **Forgot the administrator password?** Another platform administrator can reset it in "Admin Panel → User Management"; if there is only one administrator, reset the initial administrator configuration or database account according to the deployment documentation. See [Deployment FAQ](../ref/deployment-faq/README.en.md).
- **Prompted to change the password on first login but don't know the old password?** Use the initial password provided by the administrator; if it has been reset, obtain the latest temporary password from the administrator.
- **For multi-tenant login, should I enter the code or the domain?** If both code and domain are present, the code takes precedence; keep it blank for single-tenant deployments.
- **Why didn't I return to the previous page after logging out?** Active logout does not record a return address; only re-login triggered by session expiration returns to the original page.
- **How do I restore the page language to Chinese?** Select "简体中文" in the language panel at the top-right of the login page or at the bottom of the sidebar.

## Related Documents

- [Interface and Navigation](./02-navigation-and-account.en.md)
- [Base Models](./03-base-models.en.md)
- [Datasets](./04-datasets.en.md)
- [Admin Guide](../admin-guide/README.en.md)
- [Deployment FAQ](../ref/deployment-faq/README.en.md)
- [Deployment Environment Variable Reference](../ref/deploy-env.en.md)
- [Platform Troubleshooting](../ref/troubleshooting.en.md)
