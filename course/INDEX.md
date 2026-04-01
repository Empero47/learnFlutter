# Course index

**Canonical order and time estimates:** [`00-overview/path.md`](00-overview/path.md).  
**This page** is a compact inventory so you can confirm every module and file at a glance.

---

## Module map

| # | Folder | Lessons & milestones |
|---|--------|------------------------|
| 0 | [`00-overview/`](00-overview/README.md) | [`path.md`](00-overview/path.md), [`setup-and-mindset.md`](00-overview/setup-and-mindset.md) |
| 1 | [`01-dart-fundamentals/`](01-dart-fundamentals/README.md) | **22** lessons (`01`–`22`) · core **01–08** · extended **09–22** · [`exercises-milestone-dart.md`](01-dart-fundamentals/exercises-milestone-dart.md) |
| 2 | [`02-first-flutter-app/`](02-first-flutter-app/README.md) | **5** lessons · [`exercises-milestone-flutter-ui.md`](02-first-flutter-app/exercises-milestone-flutter-ui.md) |
| 3 | [`03-navigation/`](03-navigation/README.md) | **3** lessons · [`exercises-milestone-navigation.md`](03-navigation/exercises-milestone-navigation.md) |
| 4 | [`04-state-management/`](04-state-management/README.md) | **5** lessons (lesson **5** = optional Riverpod appendix) · [`exercises-milestone-state.md`](04-state-management/exercises-milestone-state.md) |
| 5 | [`05-data-layer/`](05-data-layer/README.md) | **4** lessons (lesson **3** = SQLite + **shared_preferences** section) · [`exercises-milestone-data.md`](05-data-layer/exercises-milestone-data.md) |
| 6 | [`06-architecture-ddd/`](06-architecture-ddd/README.md) | **6** lessons · [`exercises-milestone-architecture.md`](06-architecture-ddd/exercises-milestone-architecture.md) |
| 7 | [`07-advanced-ui/`](07-advanced-ui/README.md) | **5** lessons (lesson **5** = optional render appendix) · [`exercises-milestone-advanced-ui.md`](07-advanced-ui/exercises-milestone-advanced-ui.md) |
| 8 | [`08-testing-tooling/`](08-testing-tooling/README.md) | **5** lessons · [`exercises-milestone-testing.md`](08-testing-tooling/exercises-milestone-testing.md) |
| 9 | [`09-platform-shipping/`](09-platform-shipping/README.md) | **4** lessons (includes **gen-l10n**) · *no separate milestone file* |
| 10 | [`10-capstone/`](10-capstone/README.md) | [`spec.md`](10-capstone/spec.md), [`rubric.md`](10-capstone/rubric.md) · *implementation lives in your own repo* |
| 11 | [`11-next-steps/`](11-next-steps/README.md) | **2** lessons |

## Supporting material

| Path | Purpose |
|------|---------|
| [`_templates/lesson-template.md`](_templates/lesson-template.md) | Structure for new notes |
| [`_templates/exercise-set-template.md`](_templates/exercise-set-template.md) | Exercise rubric template |
| [`assets/`](assets/) | Empty placeholder for future diagrams or exports |

---

## Conventions (course-wide)

- **Dart 3**, **sound null safety**, **Flutter 3.x**, **Material 3** (`useMaterial3: true`, current `TextTheme` roles) in UI snippets.
- **Package versions** in lessons are examples—confirm on [pub.dev](https://pub.dev) for your SDK.
- Lessons end with **tiered exercises** and **official documentation** links.

---

## Topic → file (quick lookup)

| Topic | Where |
|------|--------|
| Riverpod (optional) | [`04-state-management/05-riverpod-appendix.md`](04-state-management/05-riverpod-appendix.md) |
| `analysis_options` / `flutter_lints` | [`08-testing-tooling/05-analysis-options-and-flutter-lints.md`](08-testing-tooling/05-analysis-options-and-flutter-lints.md) |
| Accessibility / semantics | [`02-first-flutter-app/05-accessibility-and-semantics.md`](02-first-flutter-app/05-accessibility-and-semantics.md) |
| i18n / `gen-l10n` | [`09-platform-shipping/04-internationalization-l10n.md`](09-platform-shipping/04-internationalization-l10n.md) |
| `shared_preferences` | Section inside [`05-data-layer/03-sqflite-cache.md`](05-data-layer/03-sqflite-cache.md) |

## Not in this repo

- **Runnable Flutter/Dart app** (by design)—you create projects on your machine.
- **Firebase** end-to-end track—use official [FlutterFire](https://firebase.google.com/docs/flutter/setup) when your project needs it.

---

*To update this index when you add a lesson: bump the lesson count for that folder, add a row under “Topic → file” if it’s a major new theme, and mirror the change in that folder’s `README.md`.*
