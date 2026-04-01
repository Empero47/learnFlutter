# `analysis_options.yaml`, `flutter_lints`, and CI parity

## Outcomes

- Create an **`analysis_options.yaml`** that includes **`flutter_lints`** (or `lints`).
- Explain why **`flutter analyze`** in CI should match what contributors see in the IDE.
- Tune **severity** (`error` vs `warning`) for a team without turning off useful checks blindly.

## Prerequisites

- [04-analyze-format-and-ci-sketch.md](04-analyze-format-and-ci-sketch.md)

## Theory

The Dart **analyzer** runs static checks. **`analysis_options.yaml`** at the project root configures:

- which **rule sets** to include (`include: package:flutter_lints/flutter.yaml`),
- **additional** `rules:` toggles,
- **`analyzer:`** language mode and exclude globs,
- per-file or per-directory **`// ignore:`** (use rarely).

**`flutter_lints`** (maintained with Flutter SDK) is the default recommendation for new apps (`flutter create` adds it). **`lints`** is the Dart-team core set for pure Dart packages.

**CI vs IDE:** if GitHub Actions runs `flutter analyze` but your IDE uses a different SDK channel or no `analysis_options.yaml`, you get “works on my machine” drift. Pin the **Flutter version** in CI (as in your CI lesson) and open the **same folder** that contains `analysis_options.yaml`.

## Example: typical Flutter app

**`analysis_options.yaml`**

```yaml
include: package:flutter_lints/flutter.yaml

analyzer:
  exclude:
    - "**/*.g.dart"
    - "**/*.freezed.dart"
  language:
    strict-casts: true
    strict-inference: true
    strict-raw-types: true

linter:
  rules:
    prefer_const_constructors: true
    prefer_final_locals: true
    avoid_print: true # use logging in real apps; adjust for CLI exercises
```

Project **`pubspec.yaml`:**

```yaml
dev_dependencies:
  # Prefer the same major as `flutter create` outputs for your SDK (often ^4.x or ^5.x).
  flutter_lints: ^5.0.0
```

Run:

```bash
dart pub get
flutter analyze
```

## Common mistakes

- **`exclude:`** hiding **all** generated code without regenerating—sometimes excluding only `*.g.dart` is right; sometimes you must fix generator config.
- Raising every lint to **`error`** on day one—teams often start with defaults, then tighten.
- Using **`// ignore_for_file`** at file top to silence unrelated rules—prefer narrower `// ignore:` on specific lines with a comment.

## Exercises

### Easy

1. Introduce an **`unused_local_variable`** and confirm the analyzer flags it; remove it.

### Medium

1. Enable **`prefer_single_quotes`** in `linter: rules:` and run `dart fix --dry-run` then `dart fix --apply` on a toy file.

### Stretch

1. Read [Customizing static analysis](https://dart.dev/tools/analysis) and add one **`error · .../**`** severity mapping experiment in a scratch branch (revert if too noisy).

## Further reading

- [flutter_lints](https://pub.dev/packages/flutter_lints)
- [Linter rules](https://dart.dev/tools/linter-rules)
- [Diagnostic messages](https://dart.dev/tools/diagnostic-messages)
