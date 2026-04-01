# Implicit and explicit animations

## Outcomes

- Use **implicit** animated widgets (`AnimatedContainer`, `AnimatedOpacity`).
- Build **explicit** animations with `AnimationController`, `Tween`, `AnimatedBuilder`, and `SingleTickerProviderStateMixin`.
- Dispose controllers in `dispose()` to avoid leaks.

## Prerequisites

- StatefulWidget lifecycle basics.

## Theory

**Implicit animations** auto-interpolate when properties change after `setState`. Less boilerplate.

**Explicit animations** give full control: durations, curves, chaining `AnimationController`s, listeners.

Always **`dispose`** controllers and listeners tied to `TickerProvider`.

## Code

### Implicit

```dart
class AnimatedBox extends StatefulWidget {
  const AnimatedBox({super.key});

  @override
  State<AnimatedBox> createState() => _AnimatedBoxState();
}

class _AnimatedBoxState extends State<AnimatedBox> {
  bool _big = false;

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: () => setState(() => _big = !_big),
      child: AnimatedContainer(
        duration: const Duration(milliseconds: 600),
        curve: Curves.easeInOut,
        width: _big ? 200 : 120,
        height: _big ? 200 : 120,
        decoration: BoxDecoration(
          color: _big ? Theme.of(context).colorScheme.primaryContainer : Theme.of(context).colorScheme.secondaryContainer,
          borderRadius: BorderRadius.circular(_big ? 28 : 12),
        ),
        alignment: Alignment.center,
        child: Text(
          'Tap',
          style: Theme.of(context).textTheme.labelLarge,
        ),
      ),
    );
  }
}
```

### Explicit (pulse opacity)

```dart
class PulseLogo extends StatefulWidget {
  const PulseLogo({super.key});

  @override
  State<PulseLogo> createState() => _PulseLogoState();
}

class _PulseLogoState extends State<PulseLogo> with SingleTickerProviderStateMixin {
  late final AnimationController _c = AnimationController(vsync: this, duration: const Duration(seconds: 1))..repeat(reverse: true);
  late final Animation<double> _opacity = Tween(begin: 0.35, end: 1.0).animate(CurvedAnimation(parent: _c, curve: Curves.easeInOut));

  @override
  void dispose() {
    _c.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return FadeTransition(
      opacity: _opacity,
      child: const FlutterLogo(size: 96),
    );
  }
}
```

## Common mistakes

- Starting controller **repeat** without stopping on `dispose`.
- Using `SingleTickerProviderStateMixin` on widgets that need **multiple** tickers—use `TickerProviderStateMixin`.

## Exercises

### Easy

1. Wrap `CatalogCard` in `AnimatedScale` toggling between 0.98 and 1.0 on press.

### Medium

1. Implement explicit **height** expand/collapse for a details panel under a list tile.

### Stretch

1. Read [`implicit_animations` catalog](https://api.flutter.dev/flutter/animation/ImplicitlyAnimatedWidget-class.html) and pick one widget you have not used yet in a demo.

## Further reading

- [Animation tutorial](https://docs.flutter.dev/ui/animation/tutorial)
- [Animation patterns](https://docs.flutter.dev/ui/animations)
