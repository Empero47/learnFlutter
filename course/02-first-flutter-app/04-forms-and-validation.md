# Forms and validation

## Outcomes

- Use `TextField` and `TextFormField`.
- Wrap fields in `Form` with a `GlobalKey<FormState>`.
- Write **validators** and trigger `save`/validation on submit.

## Prerequisites

- [03-material-theme-m3.md](03-material-theme-m3.md)

## Theory

- **`TextField`** — lower-level, good for simple cases.
- **`TextFormField`** — integrates with **`Form`** validation and `onSaved`.

**Pattern:** keep a `GlobalKey<FormState>`; on button press call `_formKey.currentState?.validate()`. Use `AutovalidateMode` carefully (can be noisy UX if always on).

## Code

**Version note:** Flutter 3.x.

```dart
import 'package:flutter/material.dart';

class LoginFormDemo extends StatefulWidget {
  const LoginFormDemo({super.key});

  @override
  State<LoginFormDemo> createState() => _LoginFormDemoState();
}

class _LoginFormDemoState extends State<LoginFormDemo> {
  final _formKey = GlobalKey<FormState>();
  String _email = '';
  String _password = '';

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Sign in')),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Form(
          key: _formKey,
          child: Column(
            children: [
              TextFormField(
                decoration: const InputDecoration(labelText: 'Email'),
                keyboardType: TextInputType.emailAddress,
                validator: (value) {
                  final v = value?.trim() ?? '';
                  if (v.isEmpty) return 'Enter email';
                  if (!v.contains('@')) return 'Looks invalid';
                  return null;
                },
                onSaved: (v) => _email = v?.trim() ?? '',
              ),
              TextFormField(
                decoration: const InputDecoration(labelText: 'Password'),
                obscureText: true,
                validator: (v) => (v == null || v.length < 8) ? 'Min 8 chars' : null,
                onSaved: (v) => _password = v ?? '',
              ),
              const SizedBox(height: 16),
              FilledButton(
                onPressed: () {
                  final ok = _formKey.currentState?.validate() ?? false;
                  if (!ok) return;
                  _formKey.currentState?.save();
                  ScaffoldMessenger.of(context).showSnackBar(
                    SnackBar(content: Text('OK: $_email')),
                  );
                },
                child: const Text('Submit'),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

## Common mistakes

- Forgetting `Form` key—validators never run cohesively.
- Not calling `save()` after successful `validate()` when relying on `onSaved`.

## Exercises

### Easy

1. Add a `TextFormField` for “display name” with non-empty validation.

### Medium

1. Disable submit while “processing”: toggle `bool loading` and show a `CircularProgressIndicator` on the button slot.

### Stretch

1. Read [`FocusNode`](https://api.flutter.dev/flutter/widgets/FocusNode-class.html) and move focus from email to password on “next” action.

## Further reading

- [Build a form](https://docs.flutter.dev/cookbook/forms/validation)
- [TextFormField](https://api.flutter.dev/flutter/material/TextFormField-class.html)
