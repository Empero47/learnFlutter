# Widget basics

## Outcomes

- Describe Flutter’s **immutable widget configuration** vs **mutable element/render** machinery at a high level.
- Build UI with `StatelessWidget` and `StatefulWidget`.
- Trigger UI updates with `setState`.

## Prerequisites

- Dart fundamentals track complete.
- Flutter installed; `flutter create` succeeds.

## Theory

Everything visible is a **widget**. You compose small widgets into screens.

- **`StatelessWidget`** — configuration immutable; no internal state to mutate.
- **`StatefulWidget`** — pairs with a **`State`** object where you call **`setState`** to rebuild the subtree.

**`build` method** returns a widget tree. Keep `build` **pure** and cheap: no heavy I/O inside `build`.

## Code

**Version note:** Flutter 3.x, Dart 3, Material 3.

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.teal),
        useMaterial3: true,
      ),
      home: const CounterPage(),
    );
  }
}

class CounterPage extends StatefulWidget {
  const CounterPage({super.key});

  @override
  State<CounterPage> createState() => _CounterPageState();
}

class _CounterPageState extends State<CounterPage> {
  int _count = 0;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Counter')),
      body: Center(
        child: Text('Count: $_count', style: Theme.of(context).textTheme.titleLarge),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () => setState(() => _count += 1),
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

## Common mistakes

- Calling `setState` after the widget is **disposed** (common when a delayed `Future` completes after navigating away—cancel or check `mounted`).
- Putting async work directly inside `build`.

## Exercises

### Easy

1. Change the app bar title and seed color.
2. Add a second `Text` showing whether the count is even or odd.

### Medium

1. Add a “reset” `OutlinedButton` that sets count to `0`.
2. Extract the center `Column` into a private `StatelessWidget` in the same file with a `count` parameter.

### Stretch

1. Read [Widget lifecycle](https://docs.flutter.dev/ui/interactive#stateful-and-stateless-widgets) and add `initState` logging with `debugPrint`.

## Further reading

- [Introduction to widgets](https://docs.flutter.dev/ui/widgets-intro)
- [StatefulWidget](https://api.flutter.dev/flutter/widgets/StatefulWidget-class.html)
