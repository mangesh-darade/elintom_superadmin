# 05 — Android merchant code → store URL pairing

**Goal:** Android ElintOM app enters a Superadmin pairing code and receives the merchant `url` to open in WebView.  
**Status:** Done + security hardening (host validation, SSL release cancel, no code logs in release, Change store, allowBackup=false). Live device not verified here.

## Files

### Superadmin (already existed)
- `index.php` (lines ~82–160) — `attendance_api/setup` / `ordertakingapi/setup`
- `core/MerchantRegistry.php` — `findByAndroidCode($code, $appType)`

### Android (`C:\wamp64\www\Android_ElintOM`)
- `api/MerchantPairingApiService.kt` — POST pairing code → parse `url`/`code`/`name`
- `MerchantCodeSetupActivity.kt` + `res/layout/activity_merchant_code_setup.xml`
- `SplashActivity.kt` — if unpaired → MerchantCodeSetup; **no hardcoded QA domain**
- `utils/PreferencesManager.kt` — `saveMerchantPairing`, `hasMerchantConnection`
- `config/AppConfig.kt` — `PAIRING_HOST_URL`, setup paths
- `AndroidManifest.xml` — register activity

## Flow

1. App start → `SplashActivity`
2. If no saved store URL → `MerchantCodeSetupActivity`
3. User enters **Merchant Code** (= `merchants.android_code` or `order_taking_code`)
4. App `POST` JSON to Superadmin:
   - Attendance/POS: `{host}/attendance_api/setup`
   - Order Taking: `{host}/ordertakingapi/setup`
5. Superadmin looks up code → checks active / plan / android flags → returns `merchants.url`
6. Android saves URL + codes → Printer setup (if needed) → `MainActivity` WebView loads that URL

```
Android  --android_code-->  Superadmin setup API  --findByAndroidCode-->  elint_master.merchants
                                                                    |
                                                                    +--> { url, code, name }
```

## API

**Request** (JSON body or form):

```json
{
  "android_code": "ATT-EXAMPLE01",
  "app": "attendance"
}
```

**Success** (example data only):

```json
{
  "status": "success",
  "message": "Setup ready",
  "data": {
    "url": "http://demo.localhost/",
    "code": "demo",
    "name": "Demo Store",
    "app": "attendance"
  },
  "url": "http://demo.localhost/",
  "code": "demo",
  "name": "Demo Store"
}
```

**Error examples:** missing code, code not found, suspended/expired, Android disabled, invalid URL.

## Local config (Android)

| Environment | Superadmin URL field |
|---|---|
| Emulator | `http://10.0.2.2/elintom_superadmin/` (default in `AppConfig`) |
| Physical device | `http://<PC-LAN-IP>/elintom_superadmin/` |

WAMP must serve `elintom_superadmin`; merchant row must have valid `url` + matching pairing code + active flags.

## DB (no change)

Uses existing `elint_master.merchants` columns: `android_code`, `order_taking_code`, `url`, `code`, `name`, `active`, `android_active`, `app_attendance_active`, `app_order_taking_active`, `plan_expiry`.

## Security (Android hardening)

- Pairing host + store URL: `http`/`https` only, host required, no redirect follow
- Pairing code / response body not logged in release (`AppLogger` / DEBUG only)
- Splash requires `android_code` + URL (legacy hardcoded domain alone → re-pair)
- Printer setup → **Change store (merchant code)** re-opens pairing
- Release SSL errors cancelled (`BuildConfig.DEBUG` only may proceed)
- `android:allowBackup="false"`; default admin PIN empty
- Cleartext: debug permissive; release limited domain list

## Test cases

| # | Steps | Expected |
|---|---|---|
| 1 | Fresh install → splash → enter valid android_code | Success; WebView opens merchants.url |
| 2 | Invalid code | Inline error; no URL saved |
| 3 | Reopen app after pair | Splash skips code screen; uses saved URL |
| 4 | Clear app data | Pairing screen shown again |
| 5 | Printer setup → Change store → new code | New merchants.url saved |
| 6 | Invalid Superadmin URL (`file://` / blank host) | Inline host error; no API call |

## Not tested here

- Production Superadmin hostname
- Physical device over LAN
- Order Taking app path end-to-end
- Release APK on Play / signed build SSL path

## Rollback

Revert Android pairing files / Splash / security patches; Superadmin API left unchanged.
