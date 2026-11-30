# Trusted web app shell — reference

## Single-app shell layout (default)

```text
mobile-shell/
  app.config.js          # name, bundle IDs, scheme, websiteUrl, Firebase files
  App.tsx                # WebView + handleMessage
  google-services.json   # Android Firebase (or via app.config path)
  GoogleService-Info.plist
```

### Minimal app config fields

```json
{
  "expo": {
    "name": "Acme",
    "slug": "acme",
    "scheme": "acme",
    "extra": { "baseUrl": "https://app.acme.example" },
    "ios": { "bundleIdentifier": "com.acme.app" },
    "android": { "package": "com.acme.app" }
  }
}
```

At runtime, read `extra.baseUrl` (or env) as the WebView entry URL.

---

## Optional: multi-tenant white-labeling

Use only when the product needs **multiple store listings** from one shell repo.

Pattern:

1. `process.env.CLIENT` selects `clients/<client>/`.
2. Per-client `config.json`: `name`, `slug`, `scheme`, `androidPackage`, `iosBundle`, `websiteUrl`, `easProjectId`.
3. Per-client assets and Firebase files under that folder.
4. `app.config.js` merges client config into Expo output.

Each client = separate EAS project and store listing. Batch CI loops `CLIENT=`.

Do not introduce this structure on a greenfield project unless requirements explicitly mention multiple brands.

### White-label client folder

```text
clients/<client>/
  config.json
  icon.png
  adaptive-icon.png
  splash.png
  notification-icon.png
  google-services.json
  GoogleService-Info.plist
```

---

## Bridge message catalog (starter set)

### Web → native

| type | Payload | Native action |
|------|---------|---------------|
| `REQUEST_FCM_TOKEN` | — | Permission → `getToken` → reply |
| `REQUEST_NOTIFICATION_PERMISSION` | — | OS prompt → status + token |
| `GET_NOTIFICATION_PERMISSION_STATUS` | — | Reply permission enum |
| `OPEN_NOTIFICATION_SETTINGS` | — | System settings |
| `OPEN_EXTERNAL_URL` | `url` | `Linking.openURL` if off-origin |
| `OPEN_QR_SCANNER` | — | Camera → `QR_RESULT` |
| `REQUEST_NATIVE_APP_INFO` | — | Version, platform |
| `REQUEST_DEVICE_CONTACTS` | `requestId`, options | Contacts API |
| Location family | `requestId`, `accuracy?`, etc. | expo-location |

### Native → web

| type | Payload | Web action |
|------|---------|------------|
| `FCM_TOKEN` | `token`, `refreshed?` | Register with backend |
| `FCM_TOKEN_ERROR` | `message` | UI / retry |
| `NOTIFICATION_PERMISSION_STATUS` | `status` | UI state |
| `NATIVE_APP_INFO` | `platform`, `version` | Device type, updates |
| `NOTIFICATION_TAPPED` | `url` | Optional router hook |
| `QR_RESULT` | payload | Form fill |

---

## iOS dispatch quirk

Dual delivery when the WebView may still be hydrating:

```typescript
webViewRef.current?.postMessage(JSON.stringify(payload));
webViewRef.current?.injectJavaScript(`
  (function () {
    var data = ${JSON.stringify(JSON.stringify(payload))};
    window.dispatchEvent(new MessageEvent('message', { data: data }));
    document.dispatchEvent(new MessageEvent('message', { data: data }));
  })();
  true;
`);
```

---

## Association files

### assetlinks.json

```json
[
  {
    "relation": ["delegate_permission/common.handle_all_urls"],
    "target": {
      "namespace": "android_app",
      "package_name": "com.acme.app",
      "sha256_cert_fingerprints": ["AA:BB:..."]
    }
  }
]
```

### apple-app-site-association

```json
{
  "applinks": {
    "apps": [],
    "details": [
      {
        "appIDs": ["TEAMID.com.acme.app"],
        "paths": ["*"]
      }
    ]
  }
}
```

For many apps on one domain, merge multiple statements. A config API + generate script is optional for SaaS with dynamic tenants—not required for a single app (hand-maintain two files).

---

## Backend endpoints (typical)

| Endpoint | Purpose |
|----------|---------|
| `POST /api/devices` | Register FCM token (authenticated) |
| `DELETE /api/devices/:id` | Unregister |
| `GET /api/mobile-apps/version-check` | Optional in-app update |
| Push send (internal) | FCM v1 with `data.path` |

---

## Notification payload convention

```json
{
  "notification": { "title": "...", "body": "..." },
  "data": { "path": "/inbox/123" }
  }
```

Shell extracts one canonical field (`path` preferred).

---

## Security notes

- Validate URLs on native before `openURL` or forced navigation.
- No Firebase admin keys in shell or SPA.
- User-Agent detection is not authentication.