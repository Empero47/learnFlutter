# Permissions and platform channels (overview)

## Outcomes

- Know **why** mobile OSes gate camera, location, notifications.
- Recognize **plugins** as Dart wrappers over native SDKs.
- Understand **platform channels** as the escape hatch when no plugin exists.

## Prerequisites

- Flutter app running on device.

## Theory

**Permissions** are declared in **AndroidManifest.xml** (Android) and **Info.plist** (iOS) and often requested at runtime with plugin APIs (`permission_handler`, camera plugins, etc.).

**Federated plugins** split Android/iOS/web implementations behind one Dart API.

**Platform channel:** Dart sends messages to host code (Kotlin/Swift) you write when you need bespoke native behavior.

## Practical guidance

- Use **maintained plugins** on pub.dev; check scores, version recency, and open issues.
- Read each plugin’s setup steps—**iOS Podfile**, **Android minSdk**, **ProGuard** rules.

## Exercises

### Easy

1. List two features in your capstone needing permissions (camera, notifications, etc.).

### Medium

1. Add a read-only plugin (e.g. **`url_launcher`**) to a toy app and open a docs URL.

## Further reading

- [Using packages](https://docs.flutter.dev/packages-and-plugins/using-packages)
- [Write platform-specific code](https://docs.flutter.dev/platform-integration/platform-channels)
