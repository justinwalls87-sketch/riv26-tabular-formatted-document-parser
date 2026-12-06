---
name: okta-devices
description: Use when listing, searching, suspending, deactivating or deleting devices in the Okta device inventory (Identity Engine, Okta Verify and FastPass enrolled devices), finding a user's devices, or handling a lost or stolen device. Do not use for device assurance policy design (okta-policies-mfa) or MFA factor resets (okta-user-factors).
---

# Okta devices (device inventory)

## Purpose
Find and contain devices safely. DRAFT skill.

Spec file: `okta-management-openapi-spec\dist\current\management-minimal.yaml` (version 2026.44.0). CONFIRMED items were read there (`/api/v1/devices*`, about lines 10633-11000; Device tag text). Most Devices operations are LIMITED_GA and Identity Engine only.

## 1. Facts (CONFIRMED)
- Devices show up after admins enable Okta FastPass. New Okta Verify enrollments on Identity Engine create a device record by default.
- Scopes: `okta.devices.read` (list, get, OS accounts) and `okta.devices.manage` (lifecycle, delete).
- A user's devices: `GET /api/v1/users/{userId}/devices` (`okta.users.read`).
- Device lifecycle calls are idempotent and synchronous.

## 2. Endpoints (CONFIRMED)
| Task | Request | Notes |
|---|---|---|
| List / search | `GET /api/v1/devices?search=<SCIM>&limit=20&after=&expand=userSummary` | `limit` 1-200, default 200, spec recommends 20. `search` covers profile properties plus `id`, `status`, `lastUpdated`; `co` only on `displayName`, `serialNumber`, `imei`, `meid`, `udid`, `sid`. Eventually consistent: don't update records from search results; look up by `id` first. URL-encode. |
| Get | `GET /api/v1/devices/{deviceId}` | |
| Suspend | `POST /api/v1/devices/{deviceId}/lifecycle/suspend` | Temporary, not destructive. |
| Unsuspend | `POST /api/v1/devices/{deviceId}/lifecycle/unsuspend` | Only from `SUSPENDED`. |
| Deactivate | `POST /api/v1/devices/{deviceId}/lifecycle/deactivate` | Removes all device user links. Destructive for device factors and client certificates. |
| Activate | `POST /api/v1/devices/{deviceId}/lifecycle/activate` | |
| Delete | `DELETE /api/v1/devices/{deviceId}` | Only when `DEACTIVATED`. Permanent; profile data can't be recovered. Re-enrollment creates a new record. |
| OS accounts | `GET /api/v1/devices/{deviceId}/os-accounts` | EA |

## 3. Procedure: lost or stolen device (CHANGES STATE; approval needed)
1. Find the device: `GET /api/v1/users/{userId}/devices`, then `GET /api/v1/devices/{deviceId}` to confirm by ID.
2. Suspend first (`/lifecycle/suspend`). It is reversible.
3. Revoke the user's sessions (okta-users-groups) and unenroll the device's factors if needed (okta-user-factors).
4. If the device is confirmed gone, deactivate (`/lifecycle/deactivate`). This destroys its factors and client certificates.
5. Delete only if your records policy allows; deletion can't be undone.
6. Rollback: unsuspend (only from suspend). No rollback after deactivate or delete; the user re-enrolls.

## 4. Procedure: inventory report (read-only)
1. Use a read-only app with `okta.devices.read`.
2. Page with `limit=20` (or up to 200) and the `next` link.
3. Use `expand=userSummary` instead of fetching each user.
4. Store device IDs and platform only; avoid serial numbers and SIDs unless needed. (Recommendation.)

## 5. Common errors and fixes
| Symptom | Fix |
|---|---|
| Delete fails | Device isn't `DEACTIVATED`; deactivate first |
| Unsuspend fails | Device isn't `SUSPENDED` |
| Device missing | FastPass not enabled, or user's Okta Verify enrollment predates the OIE upgrade |
| Stale search results | Search is eventually consistent; look up by `id` |
| 403 | Missing `okta.devices.*` scope or admin role |

## 6. Security checklist
- [ ] Suspend before deactivate; deactivate before delete.
- [ ] Lost device response also revokes sessions.
- [ ] Device identifiers (serial, IMEI, SID) treated as sensitive.
- [ ] Read-only app for reporting.

## 7. Sources
- `okta-management-openapi-spec\dist\current\management-minimal.yaml` (Device tag about line 330; `/api/v1/devices*` about lines 10633-11000; `/api/v1/users/{userId}/devices` about line 26395)

## UNCONFIRMED
- Device user link paths; `queryOsAccountExpand` values; device status names other than `ACTIVE`, `SUSPENDED`, `DEACTIVATED`.
- System Log event names for device lifecycle.

## Path note
All source paths in this skill are relative to `C:\Users\Justin\.kiro\crew\workspace\`. Spec paths start with `okta-management-openapi-spec\` (full base `C:\Users\Justin\.kiro\crew\workspace\okta-management-openapi-spec\`). Developer docs paths start with `okta-developer-docs\`; short paths that start with `guides\`, `concepts\`, `reference\` or `release-notes\` are under `C:\Users\Justin\.kiro\crew\workspace\okta-developer-docs\packages\@okta\vuepress-site\docs\`. If you copy this skill elsewhere, these paths only resolve on a machine that has both repos in that workspace.
