# Docs index

Every feature gets its own doc in this folder, written while developing (not after). Rule is in `CLAUDE.md`.

| Doc | What |
|---|---|
| [plesk-api.md](plesk-api.md) | Plesk REST API endpoints (used and planned), auth, example requests and responses |
| [01-plesk-status.md](01-plesk-status.md) | Plesk Status screen: files, flow, data, tests |
| [02-plesk-suspend.md](02-plesk-suspend.md) | Suspend / Activate merchant subdomain in Plesk |
| [03-plesk-delete.md](03-plesk-delete.md) | Delete merchant database / subdomain in Plesk (guards, backup) |
| [04-plesk-connection-guide.md](04-plesk-connection-guide.md) | Where to get every Plesk connection detail (with screenshots) |
| [05-android-merchant-pairing.md](05-android-merchant-pairing.md) | Android merchant code → merchants.url pairing (Superadmin setup API) |
| [../PLESK_PROVISIONING.md](../PLESK_PROVISIONING.md) | Provisioning, versions, jobs, DB copy |

## Doc template for a new feature (`NN-name.md`)
1. Goal (one line) and status (planned / done / not tested).
2. Files changed.
3. Flow (screen -> action in `index.php` -> `MerchantRegistry` -> `PleskClient` -> Plesk endpoint).
4. API calls with example request and response (example data only, never real keys, passwords or merchant data).
5. DB changes and the undo SQL (if any).
6. Test cases (steps, expected) and what is not tested.
7. Rollback (git revert, SQL undo).
