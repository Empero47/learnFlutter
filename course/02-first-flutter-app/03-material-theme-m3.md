# Material 3 and theming

## Outcomes

- Enable Material 3 with `useMaterial3: true`.
- Theme with `ColorScheme.fromSeed` or custom `ColorScheme`.
- Use **`TextTheme`** names (`titleLarge`, `bodyMedium`, …), not deprecated Material 2 names.

## Prerequisites

- [02-layout-and-constraints.md](02-layout-and-constraints.md)

## Theory

**Material 3** updates typography roles, shapes, and color roles. Flutter aligns with M3 when you set `theme: ThemeData(useMaterial3: true, ...)`.

Avoid legacy names such as `subtitle1`, `bodyText2` in new code. Prefer:

| Role (examples) | Property on `TextTheme` |
|-----------------|-------------------------|
| Large titles    | `displaySmall`, `headlineMedium` |
| Screen titles   | `titleLarge` |
| Body            | `bodyLarge`, `bodyMedium` |
| Labels          | `labelLarge`, `labelMedium` |

Use **`Theme.of(context)`** in widgets; avoid hard-coded colors unless intentional.

## Code

**Version note:** Flutter 3.16+ recommended for latest M3 defaults.

```dart
import 'package:flutter/material.dart';

class ThemedCatalogScaffold extends StatelessWidget {
  const ThemedCatalogScaffold({super.key});

  @override
  Widget build(BuildContext context) {
    final scheme = Theme.of(context).colorScheme;
    return Scaffold(
      appBar: AppBar(
        title: Text('Shop', style: Theme.of(context).textTheme.titleLarge),
        backgroundColor: scheme.surfaceContainer,
        foregroundColor: scheme.onSurface,
      ),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Text(
          'Welcome to the catalog.',
          style: Theme.of(context).textTheme.bodyLarge?.copyWith(color: scheme.onSurfaceVariant),
        ),
      ),
    );
  }
}

ThemeData buildAppTheme() {
  final scheme = ColorScheme.fromSeed(seedColor: const Color(0xFF386641));
  return ThemeData(
    useMaterial3: true,
    colorScheme: scheme,
    textTheme: const TextTheme(
      titleLarge: TextStyle(fontWeight: FontWeight.w600),
    ),
  );
}
```

## Common mistakes

- Copying old tutorials using `headline6`—update to M3 roles.
- Setting `primarySwatch` only; M3 prefers `colorScheme`.

## Exercises

### Easy

1. Create `ThemeData` from a seed color you like; wrap your practice app.

### Medium

1. Add **dark** theme via `theme` + `darkTheme` + `themeMode: ThemeMode.system` on `MaterialApp`.

### Stretch

1. Read [Material 3 in Flutter](https://docs.flutter.dev/ui/design/material) and customize `NavigationBar` to match your scheme on one screen.

## Further reading

- [Use themes](https://docs.flutter.dev/cookbook/design/themes)
- [ColorScheme](https://api.flutter.dev/flutter/material/ColorScheme-class.html)
