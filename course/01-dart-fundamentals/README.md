# Dart fundamentals

Complete these lessons **before** diving deep into Flutter. Flutter is Dart-first; time here pays off everywhere later (especially null safety, async, generics, and sealed state types).

You may follow **two rhythms**:

1. **Core path (01–08)** — fastest route to start Flutter; revisit **09–22** in parallel or after your first app.
2. **Full language path (01–22)** — recommended if you want near-complete Dart coverage before UI work.

## Lesson order

### Core track (first pass)

| # | Lesson | Topics |
|---|--------|--------|
| 1 | [01-hello-dart.md](01-hello-dart.md) | Programs, `main`, `print`, comments |
| 2 | [02-types-and-variables.md](02-types-and-variables.md) | `var`, types, `final`, `const` |
| 3 | [03-null-safety.md](03-null-safety.md) | Nullable types, `?`, `!`, promotion |
| 4 | [04-collections-and-control-flow.md](04-collections-and-control-flow.md) | Lists, maps, loops, `if`/`switch` |
| 5 | [05-functions.md](05-functions.md) | Parameters, arrows, higher-order |
| 6 | [06-classes-and-oop.md](06-classes-and-oop.md) | Classes, constructors, composition |
| 7 | [07-async-and-streams.md](07-async-and-streams.md) | `Future`, `async`/`await`, Stream intro |
| 8 | [08-errors-and-packages.md](08-errors-and-packages.md) | Exceptions, `pub.dev`, imports |

### Extended track (comprehensive Dart 3)

| # | Lesson | Topics |
|---|--------|--------|
| 9 | [09-enums-and-enhanced-enums.md](09-enums-and-enhanced-enums.md) | Enhanced enums, exhaustive `switch` |
| 10 | [10-records-and-patterns.md](10-records-and-patterns.md) | Records, destructuring, patterns |
| 11 | [11-generics.md](11-generics.md) | Type parameters, bounds, variance intuition |
| 12 | [12-inheritance-abstract-interfaces.md](12-inheritance-abstract-interfaces.md) | `extends`, `implements`, `abstract` |
| 13 | [13-mixins.md](13-mixins.md) | `mixin`, `with`, `on`, `mixin class` |
| 14 | [14-extensions.md](14-extensions.md) | Extension methods, extension types |
| 15 | [15-operators-callable-typedefs.md](15-operators-callable-typedefs.md) | Operators, `call`, typedefs |
| 16 | [16-class-modifiers-sealed.md](16-class-modifiers-sealed.md) | `sealed`, `final`, `base`, `interface` |
| 17 | [17-iterables-and-generators.md](17-iterables-and-generators.md) | `sync*`, `async*`, `yield` |
| 18 | [18-concurrency-isolates-and-the-event-loop.md](18-concurrency-isolates-and-the-event-loop.md) | Event loop, `Isolate.run` |
| 19 | [19-metadata-and-documentation.md](19-metadata-and-documentation.md) | `///`, annotations, `dart doc` |
| 20 | [20-factories-and-advanced-constructors.md](20-factories-and-advanced-constructors.md) | Factory, redirecting, tear-offs |
| 21 | [21-libraries-imports-and-exports.md](21-libraries-imports-and-exports.md) | `export`, privacy, `part` |
| 22 | [22-types-casts-and-type-test.md](22-types-casts-and-type-test.md) | `is`/`as`, `cast<T>()`, avoid `dynamic` |

### Milestone

| — | [exercises-milestone-dart.md](exercises-milestone-dart.md) | Console shop (core + optional advanced tiers) |

Then continue to [`../02-first-flutter-app/README.md`](../02-first-flutter-app/README.md).

## Version note

Lessons assume **Dart 3** with **sound null safety**. Use `dart --version` to confirm.

## What is intentionally light or out of scope here

- **Macro / codegen** authoring (`build_runner` is mentioned elsewhere; not macro API design).
- **`dart:ffi`** details (see [`../11-next-steps/01-plugins-ffi-isolates.md`](../11-next-steps/01-plugins-ffi-isolates.md)).
- **dart:mirrors** (unsupported in Flutter release).

For the authoritative language reference, keep [dart.dev/language](https://dart.dev/language) open alongside this module.
