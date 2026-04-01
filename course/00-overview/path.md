# Learning path

This page is the map. Follow the folders numerically. Rough time estimates assume focused study; adjust to your life.

## Visual overview

```mermaid
flowchart TB
  subgraph learn [Learning path]
    Env[Setup and mindset]
    Dart[Dart fundamentals]
    Widgets[Flutter widgets and layout]
    Nav[Navigation]
    State[State management]
    Data[Networking and persistence]
    Arch[Clean Architecture and DDD]
    AdvUI[Advanced UI and animations]
    Test[Testing and tooling]
    Ship[Platform and shipping]
    Capstone[Capstone project]
    Next[Next steps]
  end
  Env --> Dart --> Widgets --> Nav
  Widgets --> AdvUI
  Nav --> State --> Data --> Arch --> Test --> Ship --> Capstone --> Next
```

## Modules and time guidance

| Order | Folder | Focus | Rough time |
|------:|--------|--------|------------|
| 0 | [`00-overview`](.) | Setup, how to study | 2–4 h |
| 1 | [`../01-dart-fundamentals/`](../01-dart-fundamentals/README.md) | Language before UI (core 01–08; full 01–22) | 15–25 h core · 35–55 h full |
| 2 | [`../02-first-flutter-app/`](../02-first-flutter-app/README.md) | Widgets, layout, themes | 12–20 h |
| 3 | [`../03-navigation/`](../03-navigation/README.md) | `go_router`, structure | 8–12 h |
| 4 | [`../04-state-management/`](../04-state-management/README.md) | Provider, Bloc | 15–25 h |
| 5 | [`../05-data-layer/`](../05-data-layer/README.md) | JSON, HTTP, storage | 12–20 h |
| 6 | [`../06-architecture-ddd/`](../06-architecture-ddd/README.md) | Layers, use cases, DDD | 15–25 h |
| 7 | [`../07-advanced-ui/`](../07-advanced-ui/README.md) | Composition, animation | 10–18 h |
| 8 | [`../08-testing-tooling/`](../08-testing-tooling/README.md) | Tests, analyze, CI | 10–18 h |
| 9 | [`../09-platform-shipping/`](../09-platform-shipping/README.md) | Permissions, flavors, stores | 6–10 h |
| 10 | [`../10-capstone/`](../10-capstone/README.md) | Spec and rubric | 40–80 h project |
| 11 | [`../11-next-steps/`](../11-next-steps/README.md) | Deeper topics | ongoing |

**Total guided reading + exercises (excluding capstone):** roughly **130–230 hours** depending on whether you finish the **full** Dart track (01–22) and all stretch exercises. The capstone is where everything solidifies.

## Vertical slice narrative

From **module 5 onward**, the lessons refer to a **shop catalog** domain (products, optional cart, orders) so you see the same ideas in networking, repositories, architecture, UI polish, and tests. You are not required to implement every feature in every lesson—follow the exercises—but the story stays consistent.

## Study habits that work

1. **Never only read.** Type every snippet; break it on purpose; fix it.
2. **One main project folder** on your machine for experiments; use git from early on.
3. **When stuck for more than 20 minutes**, note the exact error text, then search the official docs linked at the bottom of each lesson.
4. **Spaced repetition:** after finishing state management, skim Dart fundamentals again—you will see functions and types with new eyes.

## Where to start

- New to programming entirely? Start with [`setup-and-mindset.md`](setup-and-mindset.md), then [`../01-dart-fundamentals/README.md`](../01-dart-fundamentals/README.md).
- Already fluent in another language? Skim Dart fundamentals quickly but **do not skip null safety, async, or classes**—Dart’s defaults differ from JavaScript or Python.
