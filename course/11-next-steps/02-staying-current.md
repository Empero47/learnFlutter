# Staying current with Flutter and Dart

## Official sources

- [Flutter release notes](https://docs.flutter.dev/release/release-notes)
- [Dart language changelog](https://dart.dev/resources/language/evolution)
- [Flutter breaking changes](https://docs.flutter.dev/release/breaking-changes) — read before major upgrades.

## Upgrade practice

1. Pin Flutter SDK via **FVM** (Flutter Version Management) in teams (optional tool).
2. Upgrade **one major** step at a time; run `flutter pub outdated`.
3. Read **migration guides** for big moves (null safety migration era taught this lesson).
4. Keep **`flutter test`** green during upgrades—tests catch accidental breakage.

## Community

- Read **Flutter Team** blog and **Dart announcements**.
- Prefer **official docs** + **source code** (`flutter/flutter` on GitHub) over random outdated Medium posts.

## Exercise

1. Watch or read one **Flutter engagement** (e.g. “What’s new in Flutter X”) and note **one** feature you will try in a sandbox project.

## Further reading

- [pub outdated](https://dart.dev/tools/pub/cmd/pub-outdated)
