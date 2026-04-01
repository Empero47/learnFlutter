# Widget and golden tests

## Outcomes

- Write **`widget_test`** pumping `MaterialApp` with a small subtree.
- Understand **golden** PNG baselines for pixel regression (optional in CI).

## Prerequisites

- Widget tree basics.

## Theory

**Widget tests** use `testWidgets` + `WidgetTester` (`pumpWidget`, `tap`, `pumpAndSettle`).

**Goldens** compare rasterized output to committed PNGs—flaky across **different GPUs/fonts/OS**—run on consistent CI containers or locally only.

## Code

```dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';

void main() {
  testWidgets('shows title', (tester) async {
    await tester.pumpWidget(
      const MaterialApp(
        home: Scaffold(
          body: Text('Catalog'),
        ),
      ),
    );

    expect(find.text('Catalog'), findsOneWidget);
  });
}
```

**Golden sketch**

```dart
await expectLater(find.byType(MyScreen), matchesGoldenFile('goldens/my_screen.png'));
```

Run `flutter test --update-goldens` once to create baselines.

## Common mistakes

- Forgetting **`await tester.pump()`** after `tap` when animations/timer involved.
- Goldens on developer laptops vs CI producing diffs—pin font bundle or use `material` overloads consistently.

## Exercises

### Easy

1. Widget test: tap `FloatingActionButton`, `expect` counter text changes.

### Medium

1. Wrap widget under test with **`BlocProvider`** supplying mock bloc—`when` listenable states.

### Stretch

1. Generate one golden for your `CatalogCard` with stable theme.

## Further reading

- [Widget testing](https://docs.flutter.dev/cookbook/testing/widget/introduction)
- [Golden testing](https://docs.flutter.dev/testing/overview#golden-tests)
