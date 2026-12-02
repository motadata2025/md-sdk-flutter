# Changelog

## 1.0.1

- `MotadataConfiguration.site` now defaults to `MotadataSite.us1` and is no
  longer required, matching the Android SDK. When a custom endpoint is used the
  site is ignored for routing, so it can be omitted entirely.

## 1.0.0

- Initial release of the Motadata Flutter RUM SDK (Android).
- RUM: views, user actions, resources, errors and long tasks, plus view vitals.
- Inherits the Motadata wire contract from the native `com.motadata:motadata-rum-android:1.0.1`.
