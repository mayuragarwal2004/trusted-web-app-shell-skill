---
name: trusted-web-app-shell
description: >-
  Designs and implements trusted web applications: a React (or Vite/SPA) product
  in a native WebView shell, JSON postMessage bridges, App Links and Universal
  Links, and Firebase push (FCM/APNs). Use when scaffolding mobile shells,
  WebView bridges, deep linking, assetlinks.json, apple-app-site-association, or
  push token registration from web to backend. Multi-tenant white-labeling is an
  optional add-on, not the default shape.
---

# Trusted web application (WebView shell)

## What this architecture is

Three layers:

| Layer | Role |
|-------|------|
| **Web app** | Real product UI (React SPA). Auth, routing, API calls, most business logic. |
| **Native shell** | Thin container (typically Expo / React Native). WebView, splash, store listing, OS permissions, FCM, camera, contacts, deep links. |
| **Backend** | APIs, push delivery, optional mobile metadata (versions, association certs). |

The store ships the **shell**; users experience the **web app** inside it. Native code exists for capabilities browsers lack or handle poorly (push, SMS OTP consent, QR, contacts, background reliability).

**Trusted web application** here means **verified association** between your HTTPS origin and the native app so OS-level links open the app (Android App Links, iOS Universal Links)—not a security certification.

**Default scope:** one app, one bundle ID, one Firebase project, one `websiteUrl`. Add multi-brand white-labeling only when the product explicitly needs it (see [Optional: multi-tenant white-labeling](reference.md#optional-multi-tenant-white-labeling)).

---

## When to use this pattern

- One web codebase, iOS + Android store presence (single product).
- Push notifications that deep-link into in-app routes.
- Need native APIs without rewriting the UI in native UI toolkits.

Also consider white-labeling when multiple store listings must share one shell codebase—**not** as the starting point.

Avoid when: offline-first native UX is core, heavy 3D/games, or store policies forbid WebView-primary apps for your category (check current Google/Apple guidance).

---

## High-level data flow

```mermaid
flowchart LR
  subgraph store [Store build]
    Shell[Native shell]
    WV[WebView]
    Shell --> WV
  end
  subgraph hosted [HTTPS origin]
    SPA[React SPA]
  end
  WV -->|loads| SPA
  SPA <-->|postMessage JSON| Shell
  Shell -->|FCM token| SPA
  SPA -->|POST /devices| API[Backend]
  API -->|FCM/APNs| Shell
```

---

## Greenfield checklist (single app)

```
- [ ] Web app on stable HTTPS origin (matches production WebView URL)
- [ ] Expo (or RN) shell with react-native-webview
- [ ] app.json / app.config: bundle ID, scheme, websiteUrl → extra.baseUrl
- [ ] Firebase: google-services.json + GoogleService-Info.plist for that bundle ID
- [ ] Custom URL scheme for fallback deep links
- [ ] App Links + Universal Links: /.well-known on the web host
- [ ] Bridge message schema (web ↔ native)
- [ ] Web: isNativeApp detection + message handler at app root
- [ ] Backend: device token registration; push data includes navigable path
```

---

## Native shell responsibilities

### 1. Load the web app

- WebView loads `websiteUrl` from app config (strip trailing slashes; enforce same origin for in-app navigation).
- **Custom User-Agent** suffix (e.g. `MyApp/1.2.3`) so the web app can detect the shell before `ReactNativeWebView` injects.
- Restrict navigation: same-origin in WebView; open other URLs in the system browser via bridge.
- Offline / network errors: branded retry screen; **remember last in-app URL** on retry.

### 2. JS bridge contract

**Web → native:** `window.ReactNativeWebView.postMessage(JSON.stringify({ type, ... }))`

**Native → web:** `webViewRef.postMessage(...)`; on iOS also dispatch `MessageEvent` via `injectJavaScript` when tokens must arrive during hydration.

**Web listener:** `window.addEventListener('message', ...)` **and** `document.addEventListener('message', ...)` (Android).

Design rules:

- Every message has a string `type`.
- Async flows use `requestId` (contacts, location).
- Prefer new `type` values over breaking changes.
- Detect native: `Boolean(window.ReactNativeWebView) || UA.includes('MyApp/')` with brief polling if injection lags.

Implement a small web hook (`useReactNativeBridge`) and one native `handleMessage` switch.

See [reference.md](reference.md) for a starter message catalog.

### 3. Deep linking

Converge on one navigator: `websiteUrl + path`

1. Custom scheme (`myapp://...`) via `Linking`
2. App Links / Universal Links (`https://your-domain/...`)
3. Notification tap — `data.path` or `data.url`

Cold start: FCM initial notification → Notifee initial → `Linking.getInitialURL()` → home.

Navigate with `window.location.href` to the full URL so the SPA router stays in sync.

### 4. Trusted association (App Links / Universal Links)

- Android: `/.well-known/assetlinks.json` (package + SHA-256 signing cert)
- iOS: `/.well-known/apple-app-site-association` (`TEAMID.bundleid`, paths)

Same origin as `websiteUrl`. Expo Android: `intentFilters` for https host + custom scheme.

### 5. Firebase push end-to-end

**Native:** RN Firebase messaging; iOS APNs registration before `getToken`; Android notification channel; foreground display via Notifee.

**Bridge:** post `FCM_TOKEN` / `FCM_TOKEN_ERROR` to web.

**Web:** on `FCM_TOKEN` → `POST /api/devices` with authenticated user.

**Backend:** FCM HTTP v1; `data` carries deep-link path; secrets server-side only.

**Tap:** background/killed handlers extract path → same WebView navigation.

### 6. Store / compliance extras

- In-app update prompts: compare shell semver to store version API.
- Android release: R8 minify / ProGuard optimize if Play flags DEX metrics.
- Permissions: declare only what the bridge uses.

---

## Web app responsibilities

1. Mount bridge listener once (root or authenticated layout).
2. `isNativeApp` branches (notification settings, hide PWA install, etc.).
3. Guard all `postMessage` calls.
4. Deep routes must render on cold-start URL.

---

## Dev workflow (single app)

| Task | Command |
|------|---------|
| Native deps / Firebase / config change | `npx expo run:android` / `run:ios` |
| JS/TS shell only | `npx expo start --dev-client` |
| Local SPA | tunnel or temporary `websiteUrl` in app config |

Rebuild dev client after native dependency or Firebase changes.

---

## Agent workflow for new projects

1. **Default to single app** — one bundle ID, one web origin, one Firebase app.
2. Scaffold WebView + `REQUEST_NATIVE_APP_INFO` / `NATIVE_APP_INFO` round-trip.
3. Wire FCM: native → bridge → device registration API → tap navigation.
4. Ship association files on web deploy; validate with Google/Android and Apple tools.
5. Document message types in the shell README.
6. **Only if the user asks:** add `clients/<brand>/` white-label layout (see reference).

---

## Additional resources

- Bridge catalog, association files, backend shapes, white-label add-on: [reference.md](reference.md)
- Install (paste into any AI): [INSTALL_PROMPT.md](https://github.com/mayuragarwal2004/trusted-web-app-shell-skill/blob/main/INSTALL_PROMPT.md) — or [INSTALL.md](https://github.com/mayuragarwal2004/trusted-web-app-shell-skill/blob/main/INSTALL.md) for manual/`gh` steps