# xNotify iOS Push SDK (Staging)

Push notifications, in-app messages, inbox and on-device reminders for iOS apps, for the xNotify
**Staging** environment. This repository holds the Swift package for the prebuilt SDK.
Current version: **4.3.10**.

Event tracking is a separate package (`https://github.com/xnotify-org/xnotify-ios-events-staging`); add it only if your
plan includes it.

## Requirements

- **iOS 13.0 or later** (the app's deployment target, for the app and its notification service extension)
- **Xcode 26.1.1 or later.** This version was built with Xcode 26.1.1. Newer Xcode versions can use
  it; older ones cannot read its Swift interfaces and fail to build.

## Install

1. In Xcode, open **File → Add Package Dependencies…**
2. Paste `https://github.com/xnotify-org/xnotify-ios-push-staging` and choose **Dependency Rule: Up to Next Major Version** from `4.3.10`.
3. Add the `NotificationSDK` product to your **app** target and your **Notification Service Extension** target.

Xcode also adds the shared **XNotifyStore** package (`https://github.com/xnotify-org/xnotify-ios-store`, 1.10.1 or a
newer compatible version) for you. Do not add it yourself. Nothing else needs to be copied into the project.

4. In the app target, turn on **Push Notifications** and **Background Modes → Remote notifications**.
5. If you use an App Group (rich notifications, shared delivery data), add its id to the app's and the
   extension's `Info.plist`:

```xml
<key>XNotifyAppGroupId</key>
<string>group.your.bundle.id</string>
```

Then follow the integration guide your xNotify contact sent you to initialise the SDK.

## Updating

**File → Packages → Update to Latest Package Versions.** Versions follow semantic versioning:
updates inside the same major version need no code changes.

## Moving from the single xNotify package

If the app uses the earlier package that held every framework (`xnotify-ios-sdk-staging`), remove it
first: both contain XNotifyStore, and Xcode rejects two packages with the same framework.

1. Select the project, open **Package Dependencies** and remove `xnotify-ios-sdk-staging`.
2. Add this package as above (and the Events package if you use event tracking).
3. Clean the build folder (**Product → Clean Build Folder**) and build.

## Licenses

The SDK includes [Adhan](https://github.com/batoulapps/adhan-swift) (MIT) for prayer-time
reminders. See `LICENSE-THIRD-PARTY.md`.
