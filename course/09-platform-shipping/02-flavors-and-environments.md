# Flavors and environments (dev, staging, prod)

## Outcomes

- Explain **flavors** / **product flavors** (Android) and **schemes** (iOS) conceptually.
- Pass **`--dart-define`** values for API base URLs at compile time.

## Prerequisites

- Ship checklist awareness.

## Theory

Teams separate **dev/staging/prod** backends:

- **Compile-time:** `--dart-define=API_BASE=https://api.example.com` read via `String.fromEnvironment`.
- **Flutter flavors:** different `main_dev.dart` / bundle IDs / app names (Android `productFlavors`, Xcode schemes)—setup is platform-specific and changes occasionally; follow current official flavor docs when implementing.

## Code (dart-define sketch)

```dart
const String apiBase = String.fromEnvironment('API_BASE', defaultValue: 'https://dev.example.com');
```

```bash
flutter run --dart-define=API_BASE=https://staging.example.com
```

## Common mistakes

- Committing **production secrets** in repo—use CI secrets or backend token exchange patterns; not a beginner topic but never hardcode private keys.

## Exercises

### Easy

1. Print `apiBase` from `dart-define` in `debugPrint` on app start.

### Medium

1. Read current Flutter docs on **flavors** and write a one-page note for *your* macOS/Windows/Android setup.

## Further reading

- [Flavor-specific app configs — Android](https://docs.flutter.dev/deployment/flavors)
- [dart-define](https://dart.dev/tools/dart-define)
