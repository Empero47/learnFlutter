# Analyze, format, and CI sketch

## Outcomes

- Run **`flutter analyze`** with **no issues**.
- Enforce **`dart format`** (or `flutter format`).
- Sketch a **GitHub Actions** workflow running analyze + tests.

## Prerequisites

- A Flutter project with tests folder.

## Theory

**Analyzer** catches unused imports, type errors, and lints per `analysis_options.yaml`.

**Formatter** ends style debates—default to `dart format .` in CI.

**CI** runs on every push/PR: `flutter pub get`, `flutter analyze`, `flutter test`.

## Sample GitHub Actions workflow (store in *your* projects, not this docs repo)

```yaml
name: flutter_ci
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with:
          channel: stable
      - run: flutter pub get
      - run: dart format --output=none --set-exit-if-changed .
      - run: flutter analyze
      - run: flutter test
```

Paths/actions versions update per current best practices.

## Common mistakes

- **`analysis_options.yaml`** missing `include: package:flutter_lints/flutter.yaml` — add recommended lints for new apps (`flutter create` often includes this).

## Exercises

### Easy

1. Introduce an **unused import**; watch analyzer fail; fix.

### Medium

Add **custom lint** via `analyzer` `errors:` section treating something as `error` severity.

## Further reading

- [Customizing static analysis](https://dart.dev/tools/analysis)
- [flutter-action](https://github.com/subosito/flutter-action)
