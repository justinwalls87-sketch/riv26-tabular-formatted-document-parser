---
name: okta-network-zones
description: Use when creating, reviewing or changing Okta network zones (IP, DYNAMIC, DYNAMIC_V2 enhanced dynamic, blocklists), using zones in sign-in or API token policies, restricting SSWS tokens by zone, or blocking IPs, countries, ASNs or proxies. Do not use for policy rule design itself (okta-policies-mfa).
---

# Okta network zones

## Purpose
Use network zones to limit where sign-ins and API calls can come from. DRAFT skill.

Spec file: `okta-management-openapi-spec\dist\current\management-minimal.yaml` (version 2026.44.0). CONFIRMED = read there or in the developer docs repo.

## 1. Facts (CONFIRMED)
- Zones have two uses: `POLICY` (input to policy decisions) and `BLOCKLIST` (deny before policy evaluation). The blocklist applies to all org URLs.
- System zones: `LegacyIpZone` (default IP zone), `BlockedIpZone` (default IP blocklist), `DefaultEnhancedDynamicZone`. `DefaultExemptIpZone` can't be deleted and can't hold trusted proxy IPs.
- Custom types: `IP` (gateways/proxies), `DYNAMIC` (location, IP type, ASN), `DYNAMIC_V2` (Enhanced Dynamic: include or exclude locations, ASNs, IP service categories).
- To create multiple network zones, Adaptive MFA must be enabled in the org (COST DRIVER). Source: the `NetworkZone` tag description in `okta-management-openapi-spec\dist\current\management-minimal.yaml` (about line 527): "To create multiple Network Zones, you must have Adaptive MFA enabled in your Okta org."
- SSWS API tokens can be restricted to a network zone (developer docs `guides\create-an-api-token`).
- Scopes: `okta.networkZones.read` for GET, `okta.networkZones.manage` for writes.

## 2. Endpoints (CONFIRMED)
| Task | Request |
|---|---|
| List | `GET /api/v1/zones?filter=usage eq "BLOCKLIST"&limit=<N>&after=<CURSOR>` (filter on `id`, `usage`, `system`; URL-encode; `limit` default -1) |
| Create | `POST /api/v1/zones` |
| Get / replace / delete | `GET` / `PUT` / `DELETE /api/v1/zones/{zoneId}` |
| Activate / deactivate | `POST /api/v1/zones/{zoneId}/lifecycle/activate` or `/deactivate` |

Rules from the spec:
- `IP` zones need `gateways` or `proxies`. `DYNAMIC` needs `asns`, `locations` or `proxyType`. `DYNAMIC_V2` needs `asns`, `locations` or `ipServiceCategories`.
- Replace must keep the same type.
- A zone used by a policy or rule can't be deleted. In Identity Engine an `ACTIVE` zone can't be deleted; deactivate first.

## 3. Procedure: allow-list automation egress (CHANGES STATE; approval needed)
1. Collect the fixed egress IPs (CIDR) of CI or the automation host.
2. Create an `IP` zone with usage `POLICY`:
```
POST https://<OKTA_DOMAIN>/api/v1/zones
Authorization: Bearer <ACCESS_TOKEN>
{"type":"IP","name":"<ZONE_NAME>","usage":"POLICY","gateways":[{"type":"CIDR","value":"<CIDR>"}]}
```
   The `gateways` item shape is UNCONFIRMED; check the `NetworkZone` schema.
3. Restrict SSWS tokens to this zone (Admin Console token settings).
4. In sign-in policies for admin apps, add a rule that denies or steps up outside the zone (okta-policies-mfa).
5. Test from inside and outside the zone before enforcing widely.

## 4. Procedure: block bad sources (CHANGES STATE)
1. Prefer `DYNAMIC_V2` with `BLOCKLIST` usage for anonymizers or high-risk countries.
2. Keep an IP blocklist for known bad IPs from incidents. Record the incident ID in the description.
3. Review quarterly; blocklists also block real staff who travel.
4. Rollback: deactivate the zone (`/lifecycle/deactivate`).

## 5. Common errors and fixes
| Symptom | Fix |
|---|---|
| 400 on create | Missing required field for the type (see section 2) |
| Can't delete zone | Used by a policy, or still `ACTIVE`; remove from policy and deactivate |
| Can't change type | Create a new zone; types can't change on replace |
| Can't create second zone | Adaptive MFA not enabled |
| Staff blocked after change | Deactivate the blocklist zone; check proxies |

## 6. Security checklist
- [ ] Admin Console and API automation limited to known networks.
- [ ] SSWS tokens (if any) tied to a zone.
- [ ] Blocklist for anonymizers where business allows.
- [ ] Zones in Terraform or change control; changes alerted in System Log.
- [ ] Never use a zone alone as authentication; MFA still applies.

## 7. Sources
- `okta-management-openapi-spec\dist\current\management-minimal.yaml` (NetworkZone tag text; `/api/v1/zones*` about lines 28190-28500)
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\create-an-api-token\main\index.md`

## UNCONFIRMED
- `NetworkZone` body field shapes (`gateways`, `proxies`, `locations`, `asns`).
- Whether network zones restrict OAuth service app token requests (only SSWS token restriction is confirmed).
- Admin Console menu path for zones.

## Path note
All source paths in this skill are relative to `C:\Users\Justin\.kiro\crew\workspace\`. Spec paths start with `okta-management-openapi-spec\` (full base `C:\Users\Justin\.kiro\crew\workspace\okta-management-openapi-spec\`). Developer docs paths start with `okta-developer-docs\`; short paths that start with `guides\`, `concepts\`, `reference\` or `release-notes\` are under `C:\Users\Justin\.kiro\crew\workspace\okta-developer-docs\packages\@okta\vuepress-site\docs\`. If you copy this skill elsewhere, these paths only resolve on a machine that has both repos in that workspace.
