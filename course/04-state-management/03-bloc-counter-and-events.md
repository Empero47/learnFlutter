# Bloc: events, states, and UI wiring

## Outcomes

- Define **events** and **states** for a `Bloc<Event, State>`.
- Provide a bloc with `BlocProvider` and rebuild with `BlocBuilder`.
- Dispatch events with `context.read<Bloc>().add(...)`.

## Prerequisites

- Provider lesson (for contrast) and async Dart.

## Theory

**Bloc library** ([bloclibrary.dev](https://bloclibrary.dev), primarily Felix Angelov and contributors) formalizes:

- **Events** — inputs (`Increment`, `LoadProductsRequested`).
- **States** — outputs the UI renders.
- **Bloc** maps events → emitted states via `emit` (`on<Event>` handlers in `bloc` v8+).

Benefits:

- Business rules live in one class.
- Easy to **unit test** by feeding events and expecting states.

## Code

**Version note:** `flutter_bloc` 8.x, Dart 3.

```dart
import 'package:bloc/bloc.dart';
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';

sealed class CounterEvent {}

final class CounterIncrement extends CounterEvent {}

final class CounterDecrement extends CounterEvent {}

class CounterBloc extends Bloc<CounterEvent, int> {
  CounterBloc() : super(0) {
    on<CounterIncrement>((event, emit) => emit(state + 1));
    on<CounterDecrement>((event, emit) => emit(state - 1));
  }
}

class CounterPage extends StatelessWidget {
  const CounterPage({super.key});

  @override
  Widget build(BuildContext context) {
    return BlocProvider(
      create: (_) => CounterBloc(),
      child: Builder(
        builder: (context) {
          return Scaffold(
            appBar: AppBar(title: const Text('Counter')),
            body: Center(
              child: BlocBuilder<CounterBloc, int>(
                builder: (context, count) {
                  return Text(
                    'Count: $count',
                    style: Theme.of(context).textTheme.titleLarge,
                  );
                },
              ),
            ),
            floatingActionButton: Column(
              mainAxisSize: MainAxisSize.min,
              children: [
                FloatingActionButton(
                  heroTag: 'inc',
                  onPressed: () => context.read<CounterBloc>().add(CounterIncrement()),
                  child: const Icon(Icons.add),
                ),
                const SizedBox(height: 12),
                FloatingActionButton(
                  heroTag: 'dec',
                  onPressed: () => context.read<CounterBloc>().add(CounterDecrement()),
                  child: const Icon(Icons.remove),
                ),
              ],
            ),
          );
        },
      ),
    );
  }
}
```

`sealed class` for events gives exhaustive `switch` in Dart 3—nice for complex state machines later.

## Common mistakes

- Putting **Flutter imports** in the **domain** layer (don’t). The **`CounterBloc`** class needs only `package:bloc/bloc.dart`; keep it in `lib/presentation/...` or a `lib/application/...` file, not next to entities.
- Putting **`Material`/`BuildContext`** code inside the bloc (don’t)—keep UI in widgets.

## Exercises

### Easy

1. Add `CounterReset` event.

### Medium

1. Replace `int` state with a small `CounterState` class holding `count` and `lastUpdated` (`DateTime`).

### Stretch

1. Write a **unit test** for `CounterBloc` using `bloc_test` package (preview Part 8).

## Further reading

- [bloclibrary.dev — getting started](https://bloclibrary.dev/getting-started/)
- [flutter_bloc](https://pub.dev/packages/flutter_bloc)
