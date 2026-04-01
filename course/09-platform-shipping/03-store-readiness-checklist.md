# Store readiness checklist

Use this before claiming “production ready.” Not every item applies to every app.

## Product and policy

- [ ] Privacy policy URL and in-app disclosures match actual data collection.
- [ ] Account deletion / data export flow if you collect accounts (store rules evolve—read current Apple/Google guidance).
- [ ] Content rating questionnaires completed honestly.

## Visual assets

- [ ] Adaptive icons (Android), correct sizes for App Store / Play Console.
- [ ] Screenshots for required device classes; feature graphic if needed.

## Technical quality

- [ ] Release build tested (`flutter build apk` / `appbundle` / `ipa`).
- [ ] Obfuscation consideration for Dart (release flags per docs) if threat model needs it.
- [ ] Crash reporting wired (Firebase/Crashlytics/Sentry) for production?
- [ ] Performance profiled on **low-end** device; jank investigated.
- [ ] **Offline** / airplane mode behaviors acceptable.

## App behavior

- [ ] Deep links / universal links verified if marketing depends on them.
- [ ] Push notification categories (if used) make sense and are localized if needed.

## Engineering hygiene

- [ ] Versioning scheme (`pubspec.yaml` version + build number per platform rules).
- [ ] CI green; tagged releases documented.

## Exercises

1. Score your capstone against this list; pick **three** gaps to close.
2. Read the current **Play Console** and **App Store Connect** checklist pages (official).

## Further reading

- [Build and release](https://docs.flutter.dev/deployment)
- [Android deployment](https://docs.flutter.dev/deployment/android)
- [iOS deployment](https://docs.flutter.dev/deployment/ios)
