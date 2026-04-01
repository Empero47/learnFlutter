# Milestone: Test pyramid slice

## Requirements

1. **Unit test** for your `GetProducts` (or equivalent) with fake repository.
2. **`blocTest`** for happy path load + failure path.
3. **Widget test** that finds a list tile text after `pumpWidget` with mocked data source / fake bloc.

## Rubric

- [ ] `flutter test` green locally.
- [ ] No `Future.delayed` in unit tests without `fake_async` control.

## Tier C — Stretch

Add **CI workflow** file to your learning repo on GitHub documenting the YAML in [`04-analyze-format-and-ci-sketch.md`](04-analyze-format-and-ci-sketch.md).

## Further reading

- [Integration testing](https://docs.flutter.dev/testing/integration-tests) (beyond scope—skim for later).
