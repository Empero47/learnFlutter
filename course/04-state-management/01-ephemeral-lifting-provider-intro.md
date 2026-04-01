# Ephemeral state, lifting state, and why Provider

## Outcomes

- Define **ephemeral** vs **app state**.
- Lift state to the lowest **common ancestor** when sharing between siblings.
- Understand **dependency injection** of services via `Provider` (next lesson).

## Prerequisites

- Stateful widgets and navigation.

## Theory

**Ephemeral state** — UI control state: current page index, animation toggles, `TextField` controllers local to one screen.

**App state** — shared across many widgets: cart contents, logged-in user, catalog cache.

**Lifting state** — move `State` up until all readers share one ancestor. Simple and correct for small trees.

As apps grow, passing callbacks through 6 layers hurts readability. **`Provider`** (by Rémi Rousselet) wraps `InheritedWidget` so descendants **`watch`**, **`read`**, or **`select`** values without manual drilling.

**When Provider alone is enough:** CRUD screens, moderate complexity, team prefers ChangeNotifier patterns.

**When Bloc shines:** complex event streams, exhaustive states, heavy test focus on business logic transitions.

## Code

**Version note:** Flutter 3.x.

No new package yet—classic lift:

```dart
class Parent extends StatefulWidget {
  const Parent({super.key, required this.child});
  final Widget child;

  @override
  State<Parent> createState() => _ParentState();
}

class _ParentState extends State<Parent> {
  int count = 0;

  void increment() => setState(() => count++);

  @override
  Widget build(BuildContext context) {
    return _ParentScope(count: count, increment: increment, child: widget.child);
  }
}

class _ParentScope extends InheritedWidget {
  const _ParentScope({
    required this.count,
    required this.increment,
    required super.child,
  });

  final int count;
  final VoidCallback increment;

  static _ParentScope of(BuildContext context) {
    final scope = context.dependOnInheritedWidgetOfExactType<_ParentScope>();
    assert(scope != null, 'No ParentScope');
    return scope!;
  }

  @override
  bool updateShouldNotify(covariant _ParentScope oldWidget) => oldWidget.count != count;
}
```

(This mirrors what `Provider` automates.)

## Common mistakes

- Putting **everything** in global state—keep UI-local state local.
- Calling `watch` inside callbacks—prefer `read` for one-shot actions.

## Exercises

### Easy

1. Lift a `bool darkMode` from a child toggle to `MaterialApp` theme.

### Medium

1. Implement the tiny `InheritedWidget` example above and consume `count` two levels deep.

### Stretch

1. Read [Listenable](https://api.flutter.dev/flutter/foundation/Listenable-class.html) docs—why `ChangeNotifier` extends `Listenable`.

## Further reading

- [State management intro](https://docs.flutter.dev/data-and-backend/state-mgmt/intro)
- [Provider package](https://pub.dev/packages/provider)
