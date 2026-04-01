# Appendix: Riverpod (optional alternative to Provider)

## Outcomes

- Compare **Provider** and **Riverpod** at a high level.
- Run a tiny **`ConsumerWidget`** with `ProviderScope` and `ref.watch`.
- Know when this course still recommends **Bloc** for complex event flows.

## Prerequisites

- [02-provider-change-notifier.md](02-provider-change-notifier.md)
- [03-bloc-counter-and-events.md](03-bloc-counter-and-events.md)

## Theory

**Riverpod** is a reactive DI and state library (often described as a successor to Provider). It addresses some pain points:

- **Compile-safe** providers (less “wrong context” at runtime when patterns are followed).
- **`ref`** explicitly wires dependencies instead of only `BuildContext`.
- **Provider overrides** in tests without fragile `InheritedWidget` trees.

This course’s **mainline** remains **Provider → Bloc** so beginners meet one familiar pattern in most Flutter jobs. Riverpod is a strong second tool—learn it when you want stricter composition or team standard.

**Coexistence:** teams sometimes use **Riverpod for DI** (repositories, use cases) and **Bloc/Cubit for feature state**. Pick one primary approach per layer to avoid chaos.

## Dependencies

Pin versions on [pub.dev](https://pub.dev/packages/flutter_riverpod) for your SDK.

```yaml
dependencies:
  flutter_riverpod: ^2.6.1
```

## Code sketch

**`main.dart`**

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

final counterProvider = StateProvider<int>((ref) => 0);

void main() {
  runApp(const ProviderScope(child: CounterRiverpodApp()));
}

class CounterRiverpodApp extends StatelessWidget {
  const CounterRiverpodApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      theme: ThemeData(useMaterial3: true, colorScheme: ColorScheme.fromSeed(seedColor: Colors.teal)),
      home: const CounterRiverpodPage(),
    );
  }
}

class CounterRiverpodPage extends ConsumerWidget {
  const CounterRiverpodPage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final count = ref.watch(counterProvider);
    return Scaffold(
      appBar: AppBar(title: const Text('Riverpod')),
      body: Center(child: Text('$count', style: Theme.of(context).textTheme.titleLarge)),
      floatingActionButton: FloatingActionButton(
        onPressed: () => ref.read(counterProvider.notifier).state++,
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

`StateProvider` is the smallest demo only. Real apps use **`Notifier`**, **`AsyncNotifier`**, or **`StreamProvider`** for async and side effects—read the official docs.

## Common mistakes

- Mixing **`context.watch`** (Provider package) with **`ref.watch`** (Riverpod) in the same feature without clear rules.
- Putting **network I/O** directly in providers without cancellation or error policy—mirror the same discipline you use in Bloc.

## Exercises

### Easy

1. Replace `StateProvider` with a **`Notifier`** class that exposes `increment()` (Riverpod 2.x API).

### Medium

1. **Override** `counterProvider` inside a `ProviderScope` for a widget test and assert the initial value.

### Stretch

1. Read [Reading a provider](https://riverpod.dev/docs/concepts/reading) and sketch how **`ref.watch`** on a repository-scoped provider could feed an async notifier that loads products (same responsibility as a catalog **Bloc**).

## Further reading

- [Riverpod documentation](https://riverpod.dev/)
- [flutter_riverpod](https://pub.dev/packages/flutter_riverpod)
