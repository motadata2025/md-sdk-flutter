# Motadata Flutter RUM — Client Integration SOP

How to add the **Motadata Flutter RUM SDK** to a Flutter (Android) app and send RUM data to a
Motadata custom endpoint (HTTP or HTTPS). Three steps: **S‑1 Install → S‑2 Initialize (config +
`runApp`) → S‑3 Auto view & action tracking**.

> This is the **canonical client SOP**. Packages (distributed via **pub.dev**; `pub add` pulls the latest):
> - `motadata_flutter_plugin` — the core RUM SDK (current **`1.0.1`**)
> - `motadata_tracking_http_client` — automatic **resource** (network) tracking for `dart:io` / `http` / `dio` (current **`1.0.0`**)

> **What the SDK includes** (all **automatic — no extra app code** beyond the snippets below):
> - **`md-api-key` query param** on every request (the param your Motadata intake authenticates on)
> - **`mdsource=flutter`** query param (identifies the SDK platform)
> - **`session.created`** (epoch‑ms) and the Motadata `_md` envelope on events
> - **view, action, resource, error, long_task, and vital** events

## Supported versions
Everything the SDK needs, and the exact versions it supports. `flutter pub add` (S‑1) pulls the latest
published packages; the native Android artifact is resolved **transitively** from Maven Central — you add
nothing by hand.

| Component | Supported | Notes |
|---|---|---|
| `motadata_flutter_plugin` (core RUM) | **1.0.1** | pub.dev; `pub add` pulls the latest |
| `motadata_tracking_http_client` (resource tracking) | **1.0.0** | pub.dev; needed **only** for automatic network `resource` events |
| **Flutter** | **`>=3.27.0`** | SDK environment constraint |
| **Dart** | **`>=3.6.0`** | SDK environment constraint |
| **Android `minSdkVersion`** | **≥ 23** | the native SDK's floor; most Flutter apps default to 24 |
| **Platform** | **Android only** (this round) | iOS is not shipped — do **not** run `pod install` |
| **Android native artifact** (Maven Central, transitive) | **1.0.1** | `com.motadata:motadata-rum-android` *(declared by the plugin, pulled transitively)* — nothing to add by hand |

## Prerequisites
- A Flutter app **targeting Android** that meets the **[Supported versions](#supported-versions)** above.
- From the client's Motadata org: **RUM application id** and **client token**.
- **No credentials needed to fetch the SDK** — the Dart packages are on **public pub.dev** (no auth), and the
  Android native SDK is on **Maven Central** (a default Gradle repository — no GitHub PAT).

---

## S‑1 — Install

### 1a. Add the packages — project root
```sh
flutter pub add motadata_flutter_plugin motadata_tracking_http_client
```
This writes both to `pubspec.yaml` and runs `pub get`. (`motadata_tracking_http_client` is optional — add it
only if you want automatic network **resource** events.)

> **Android only this round.** Do **not** run `cd ios && pod install` — iOS is not shipped.

### 1b. Android native dependency — nothing to configure
The plugin declares `com.motadata:motadata-rum-android:1.0.1` itself, and your app's Gradle build resolves it
**transitively from Maven Central**. Ensure `mavenCentral()` is in your app repositories (the default for
Flutter apps) — **no custom repo, no credentials**.

### 1c. Manifest — `android/app/src/main/AndroidManifest.xml`
Add the INTERNET permission (usually already present). **Only if your Motadata endpoint is plain HTTP**,
allow cleartext (globally as below, or scoped via a `network-security-config`). For HTTPS endpoints, omit
`usesCleartextTraffic`.
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:usesCleartextTraffic="true">   <!-- only for HTTP endpoints -->
        <!-- ... -->
    </application>
</manifest>
```

---

## S‑2 — Initialize the SDK (config + `runApp`)

Initialize **once**, as early as possible, in `main()`. The single block below builds the configuration,
points RUM at your **custom endpoint**, enables resource tracking, and starts the app through
`MotadataSdk.runApp` — which wires up **automatic error + crash reporting** for you.

### `lib/main.dart`
```dart
import 'package:flutter/material.dart';
import 'package:motadata_flutter_plugin/motadata_flutter_plugin.dart';
import 'package:motadata_tracking_http_client/motadata_tracking_http_client.dart';

import 'my_app.dart'; // your root widget (S-3)

void main() {
  final configuration = MotadataConfiguration(
    clientToken: '<MOTADATA_CLIENT_TOKEN>',   // → becomes the md-api-key on the wire
    env: '<ENVIRONMENT_NAME>',                // e.g. 'prod', 'staging', 'dev'
    service: '<your-app-service-name>',       // optional; e.g. 'my-flutter-app'
    nativeCrashReportEnabled: true,           // native (Android/JVM) crashes → error events
    // firstPartyHosts: ['api.your-backend.com'], // optional: distributed tracing on your hosts
    rumConfiguration: MotadataRumConfiguration(
      applicationId: '<MOTADATA_RUM_APPLICATION_ID>',
      customEndpoint: 'http://<your-motadata-host>:<port>/api/v2/rum/', // your Motadata intake
      sessionSamplingRate: 100.0,   // % of SESSIONS sent (0–100); 100 = all. Lower to sample.
      detectLongTasks: true,        // main-isolate + native stalls → long_task events
      longTaskThreshold: 0.1,       // seconds (min 0.02); stalls longer than this are long tasks
      trackNonFatalAnrs: true,      // Android main-thread hangs → error events
      // vitals (CPU / memory / refresh-rate) are ON by default (vitalUpdateFrequency: average)
      // and ride on view events — no extra config needed.
    ),
  )
    // HTTP ENDPOINT ONLY — remove this line for an https:// endpoint:
    ..additionalConfig['_dd.needsClearTextHttp'] = true
    // Automatic resource (network) tracking for dart:io / http / dio — omit if not needed:
    ..enableHttpTracking();

  // runApp sets up automatic Flutter + uncaught-Dart error reporting, then runs your app.
  MotadataSdk.runApp(configuration, TrackingConsent.granted, () {
    runApp(const MyApp());
  });
}
```

> **No `site` needed:** `site` defaults to `MotadataSite.us1` and, with `customEndpoint` set, is never used
> for routing — all data goes to your endpoint. So it's omitted here entirely.
>
> **Session sampling:** `sessionSamplingRate: 100.0` sends every session. It's all‑or‑nothing per session —
> a sampled‑out session sends **no** events.
>
> **`enableHttpTracking()`** is an extension method from `motadata_tracking_http_client`. It installs a global
> `HttpClient` override, so **all** `dart:io` HTTP calls — and the `http` and `dio` packages, which use it —
> become RUM **resource** events automatically. Call it **before** `runApp` (as above). If you already set your
> own `HttpOverrides.global`, do so before this call.

### ⚠️ Cleartext HTTP endpoint — requires TWO things
If your Motadata endpoint is plain **`http://`** (not `https://`), you must enable cleartext in **both**
places — either one alone is not enough:
1. **OS / manifest** — `android:usesCleartextTraffic="true"` (or a scoped `network-security-config`), from S‑1c.
2. **SDK** — `..additionalConfig['_dd.needsClearTextHttp'] = true` on the configuration (S‑2 above), or the
   SDK rejects the `http://` endpoint.

**For an `https://` endpoint:** remove the `_dd.needsClearTextHttp` line and omit `usesCleartextTraffic` —
neither is needed.

---

## S‑3 — Automatic view & action tracking (root widget)

Wrap your app in **two** pieces — both point at the already‑initialized SDK:
- **`MotadataNavigationObserver`** added to `MaterialApp.navigatorObservers` → every route change becomes a
  RUM **view** event. No per‑screen code.
- **`RumUserActionDetector`** wrapping the app → taps and gestures become RUM **action** events.

### `lib/my_app.dart`
```dart
import 'package:flutter/material.dart';
import 'package:motadata_flutter_plugin/motadata_flutter_plugin.dart';

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return RumUserActionDetector(                 // taps / gestures → action events
      rum: MotadataSdk.instance.rum,
      child: MaterialApp(
        navigatorObservers: [                     // screen / route changes → view events
          MotadataNavigationObserver(motadataSdk: MotadataSdk.instance),
        ],
        home: const HomeScreen(),                 // ... your real home screen
      ),
    );
  }
}
```

> **Named routes only — give pages a `RouteSettings(name: ...)`.** The observer names each view from the
> route's `settings.name`. For `MaterialApp` with `routes:` / `onGenerateRoute:` this is automatic. If you push
> routes manually with `Navigator.push(MaterialPageRoute(...))`, pass
> `settings: const RouteSettings(name: 'ScreenName')` so the view is named instead of showing as unknown.
>
> **Even before your first real view, you are never at zero** — an `ApplicationLaunch` view is emitted at
> startup, so actions/resources/errors that occur before your first navigation still attach to a view.

### Manual view tracking (apps without a `Navigator`)
If your app switches screens by state (no `Navigator`/routes), skip the observer and mark views yourself —
the `key` must be stable and match between `startView` / `stopView`:
```dart
final rum = MotadataSdk.instance.rum;
rum?.startView('home-key', 'Home');   // (key, viewName) — when a screen appears
rum?.stopView('home-key');            // when it disappears
```

---

## Events produced (with the config above)
Following this SOP exactly, these RUM event types flow — no extra app code beyond the snippets above:

| `type` | Produced by | Enabled by |
|---|---|---|
| **view** | screen / route changes | `MotadataNavigationObserver` in `navigatorObservers` (S‑3); `rum.startView`/`stopView` otherwise |
| **action** | taps, gestures | `RumUserActionDetector` wrapping the app (S‑3) |
| **resource** | `dart:io` / `http` / `dio` network calls | `..enableHttpTracking()` on the configuration (S‑2) |
| **error** | uncaught Flutter + Dart errors, and native (Android/JVM) crashes | `MotadataSdk.runApp` (automatic) + `nativeCrashReportEnabled: true` |
| **long_task** | main‑isolate stalls > `longTaskThreshold`, plus native main‑thread stalls | `detectLongTasks: true`, `longTaskThreshold: 0.1` |
| **vital** | app‑launch timing + mobile vitals | automatic (`vitalUpdateFrequency`, default `average`) |

> **Vitals — two distinct things.**
> 1. **Performance vitals** (CPU, memory, refresh rate) flow as **fields on `view` events**, not as separate
>    events. On by default (`vitalUpdateFrequency: VitalsFrequency.average`); set to `null` to disable.
> 2. **App‑launch vital** — a standalone vital is emitted once at startup. Because it fires once at launch and
>    rides a later upload batch, it is easy to miss in a short capture, but it does flow.

---

## When automatic isn't enough — manual API

**Always prefer the generic hooks above (S‑2/S‑3).** They cover the common cases with no per‑screen or
per‑widget code. Reach for the manual API **only** for the blind spots below — it is additive, so you keep the
generic hooks and add manual calls just where needed. Everything is on `MotadataSdk.instance.rum`.

| Generic hook | Blind spot (won't fire automatically) | Manual fallback |
|---|---|---|
| `MotadataNavigationObserver` (views) | Screens that change **without a `Navigator` route** — `BottomNavigationBar`/tabs swapping bodies, `PageView`, `IndexedStack`, custom routers; also **unnamed** routes → blank view names | `rum.startView(key, name)` / `rum.stopView(key)` in the screen's lifecycle |
| `RumUserActionDetector` (actions) | **Custom widgets** it can't recognize, **non‑tap** gestures (swipe/drag), and **business events** that aren't UI taps ("checkout succeeded") | `customGestureDetector` to name custom widgets, **or** `rum.addAction(RumActionType.tap, name)` / `rum.startAction` + `rum.stopAction` |
| `..enableHttpTracking()` (resources) | Traffic **not** over `dart:io` `HttpClient` — WebSockets, gRPC, native/platform HTTP libs | `rum.startResource(key, RumHttpMethod.get, url)` / `rum.stopResource(key, statusCode, RumResourceType.native)` |
| `MotadataSdk.runApp` (errors) | **Handled/caught** errors (try/catch) are intentionally **not** reported — only *uncaught* ones are | `rum.addError(error, RumErrorSource.source, stackTrace: st)` |

```dart
final rum = MotadataSdk.instance.rum;

// Manual VIEW — e.g. a tab/page that isn't a pushed route:
rum?.startView('cart-tab', 'Cart');   // when it becomes visible
rum?.stopView('cart-tab');            // when it leaves

// Manual ACTION — a business event or unrecognized gesture:
rum?.addAction(RumActionType.tap, 'checkout_completed');

// Manual ERROR — report a HANDLED (caught) error:
try {
  risky();
} catch (e, st) {
  rum?.addError(e, RumErrorSource.source, stackTrace: st);
}

// Manual RESOURCE — a non-HttpClient call (e.g. WebSocket/gRPC):
rum?.startResource('ws-1', RumHttpMethod.get, 'wss://host/stream');
rum?.stopResource('ws-1', 101, RumResourceType.native);
```

> **Naming custom tap targets without manual calls:** pass `customGestureDetector` to `RumUserActionDetector`
> (S‑3) to give your own widgets a readable action name while keeping automatic detection:
> ```dart
> RumUserActionDetector(
>   rum: MotadataSdk.instance.rum,
>   customGestureDetector: (widget) =>
>       widget is MyButton ? const RumGestureDetectorInfo('MyButton') : null,
>   child: MaterialApp(/* ... */),
> )
> ```

All types are `Rum*` (`RumActionType`, `RumErrorSource`, `RumResourceType`, `RumHttpMethod`,
`RumGestureDetectorInfo`) — exported from `motadata_flutter_plugin`.

---

## Verify
Run the app on an Android device/emulator, then exercise it (open screens, tap buttons, make network calls).
```
flutter run
```
Runtime checks:
- Request hits your **custom Motadata host**; the query is `mdsource=flutter&md-api-key=<clientToken>`
- Headers are `MD-API-KEY`, `MD-EVP-ORIGIN`, `MD-EVP-ORIGIN-VERSION`, `MD-REQUEST-ID`, `MD-IDEMPOTENCY-KEY`
- Event bodies use `"_md"`; view events carry `session.created`
- Navigating between screens produces **view** events; tapping produces **action** events; `http`/`dio`/`dart:io`
  calls produce **resource** events; thrown errors produce **error** events
- Endpoint returns **200/202** (with a valid registered token) — and events appear in the client's Motadata
  org. *(A `401` means the `md-api-key`/token isn't recognized by the intake.)*

To watch the native SDK on Android: `adb logcat -s Motadata`.

---

## Notes
- **Replace all placeholders:** `<MOTADATA_CLIENT_TOKEN>`, `<MOTADATA_RUM_APPLICATION_ID>`,
  `<ENVIRONMENT_NAME>`, `<your-app-service-name>`, `http://<your-motadata-host>:<port>/api/v2/rum/`.
- The `md-api-key` is taken automatically from your `clientToken` — nothing extra to configure for auth.
- **Scope this round — RUM only (Android):** views, actions, resources, errors, long tasks, native crashes,
  and distributed tracing (for `firstPartyHosts`). **Not available:** Logs, Session Replay, WebView tracking,
  and iOS (not shipped).
- Optional add‑ons (only if needed): manual events via `MotadataSdk.instance.rum` —
  `startView`/`stopView`, `addAction`, `addError`, `startResource`/`stopResource`, `addTiming`; global
  user info via `MotadataSdk.instance.setUserInfo(...)`. Add these separately so each can be verified.
