# Testing and engineering hygiene

## Lesson order

| # | Lesson |
|---|--------|
| 1 | [01-unit-tests-domain-usecases.md](01-unit-tests-domain-usecases.md) |
| 2 | [02-bloc-tests.md](02-bloc-tests.md) |
| 3 | [03-widget-and-golden-tests.md](03-widget-and-golden-tests.md) |
| 4 | [04-analyze-format-and-ci-sketch.md](04-analyze-format-and-ci-sketch.md) |
| 5 | [05-analysis-options-and-flutter-lints.md](05-analysis-options-and-flutter-lints.md) |
| — | [exercises-milestone-testing.md](exercises-milestone-testing.md) |

Next: [`../09-platform-shipping/README.md`](../09-platform-shipping/README.md).

## `pubspec.yaml` (typical)

`bloc_test` must sit alongside the same **`bloc`** / **`flutter_bloc`** versions your app uses (resolve with `flutter pub get` after any upgrade).

```yaml
dependencies:
  flutter_bloc: ^8.1.6  # match your app; see ../04-state-management/README.md

dev_dependencies:
  flutter_test:
    sdk: flutter
  bloc_test: ^9.1.7
  mocktail: ^1.0.4
```

Pin versions per [pub.dev](https://pub.dev) compatibility with your SDK.
