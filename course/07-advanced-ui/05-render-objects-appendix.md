# Appendix: Custom render objects (read-only deep dive)

This course does **not** require you to implement custom `RenderObject` subclasses.

When performance or layout needs cannot be met with composition, read:

- [How Flutter’s rendering pipeline works — community guide linked from docs](https://docs.flutter.dev/resources/inside-flutter)
- API: [`CustomPaint`](https://api.flutter.dev/flutter/widgets/CustomPaint-class.html) often suffices before dropping to `RenderBox`.

**Exercise (optional reading):** Skim `CustomPaint` and implement a simple progress ring for catalog loading.
