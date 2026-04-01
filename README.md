# Flutter & Dart: From Zero to Production-Ready Thinking

Welcome. This repository is a **Markdown-only** course. You study here, then create projects on your machine with the Flutter and Dart SDKs.

## Who this is for

- You are new to programming or new to Dart and Flutter and want a structured path from basics to **Clean Architecture**, **domain modeling**, **Bloc-style state**, and **tests**.
- You are willing to type code yourself and read error messages; this is how real apps are built.

## What you will need

- A computer running Windows, macOS, or Linux.
- [Flutter SDK](https://docs.flutter.dev/get-started/install) (includes Dart). Prefer a recent **stable** channel (Flutter 3.x, Dart 3.x).
- An IDE: [VS Code](https://code.visualstudio.com/) with the Flutter and Dart extensions, or [Android Studio](https://developer.android.com/studio) with the Flutter plugin.
- An **emulator** or **physical device** for running apps (optional for the purely Dart chapters).

## How to use this course

1. Open [`course/00-overview/path.md`](course/00-overview/path.md) for the full learning path and time guidance (or the one-page [`course/INDEX.md`](course/INDEX.md)).
2. Work through folders in order: `00-overview` → `01-dart-fundamentals` → … → `11-next-steps`.
3. Each lesson lists **outcomes**, **theory**, **snippets**, **pitfalls**, **exercises**, and **official docs** links.
4. **Golden rule:** When a lesson says “create a project,” run `flutter create` or `dart create` in a folder *you* own—this repo stays documentation-only.

## Conventions in the docs

- Snippets assume **null-safe Dart** and **Material 3** where Flutter UI is shown (`ThemeData(useMaterial3: true)`, `TextTheme.titleLarge`, etc.).
- One narrative domain—a **product catalog / shop**—reappears from the data layer through architecture and tests so ideas connect.

## Repository layout

| Path | Content |
|------|--------|
| [`course/00-overview/`](course/00-overview/) | Path diagram, setup, how to study |
| [`course/01-dart-fundamentals/`](course/01-dart-fundamentals/) | Dart language: core + extended topics (mixins, sealed, isolates, …) |
| [`course/02-first-flutter-app/`](course/02-first-flutter-app/) | Widgets, layout, theming, accessibility |
| [`course/03-navigation/`](course/03-navigation/) | Routing with `go_router` |
| [`course/04-state-management/`](course/04-state-management/) | Provider, Bloc, Riverpod appendix |
| [`course/05-data-layer/`](course/05-data-layer/) | JSON, HTTP, local storage |
| [`course/06-architecture-ddd/`](course/06-architecture-ddd/) | Clean Architecture, DDD, use cases |
| [`course/07-advanced-ui/`](course/07-advanced-ui/) | Custom widgets, animations |
| [`course/08-testing-tooling/`](course/08-testing-tooling/) | Unit, widget tests, analyze, `flutter_lints`, CI sketch |
| [`course/09-platform-shipping/`](course/09-platform-shipping/) | Permissions, flavors, l10n, store checklist |
| [`course/10-capstone/`](course/10-capstone/) | Capstone spec and rubric |
| [`course/11-next-steps/`](course/11-next-steps/) | Plugins, isolates, staying current |
| [`course/_templates/`](course/_templates/) | Lesson and exercise templates for your own notes |
| [`course/INDEX.md`](course/INDEX.md) | One-page links to every module |

## License

Unless you specify otherwise, course text in this repo is yours to adapt for teaching. Add a `LICENSE` file if you intend to share publicly.
