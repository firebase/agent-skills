---
name: firebase-crashlytics
description: Comprehensive guide for Firebase Crashlytics on Android, including provisioning, SDK setup, and crash/error monitoring. Use this skill when the user asks about Crashlytics, adding crash reporting, error observability, client telemetry, client observability, symbol uploads, or using the Crashlytics SDK in their Android application.
compatibility: This skill is best used with the Firebase CLI, but does not require it. Firebase CLI can be accessed through `npx -y firebase-tools@latest`.
metadata:
  author: Google LLC
  category: CloudObservabilityAndMonitoring
---

# Crashlytics

This skill provides a complete guide for getting started with Crashlytics on
Android. Crash data collected from client applications can be read directly
using the Firebase CLI (`crashlytics:reports:list`, `crashlytics:reports:get`,
`crashlytics:issues:get`, `crashlytics:events:list`, `crashlytics:events:get`)
or using the MCP server in the Firebase CLI.

## Prerequisites

Provisioning Crashlytics requires both a Firebase project and an Android
Firebase app. To read Crashlytics data from your terminal or agent, use the
Firebase CLI directly (`npx -y firebase-tools@latest`) or install the MCP server
in the Firebase CLI. See the `firebase-basics` skill for references.

## SDK Setup

To learn how to setup Crashlytics in your Android application code, see:

- **Android**: [android_setup.md](references/android_setup.md)

## SDK Usage

The SDK provides a number of features to make crash reports more actionable.

- Add custom keys
- Add custom logs
- Set user identifiers
- Report non-fatal exceptions

To learn how to customize crash reports and add additional debugging data,
consult the Android documentation:

- **Android**:
  [Customize Crash Reports for Android](https://firebase.google.com/docs/crashlytics/android/customize-crash-reports.md)
- **Firebase Crashlytics Official Documentation**
  - **Documentation index (`llms.txt`)**: Use your web-fetching tooling to read [https://firebase.google.com/docs/crashlytics/llms.txt](https://firebase.google.com/docs/crashlytics/llms.txt).
  - **Markdown versions of each page (`*.md`)**: Append `.md` to any documentation page URL to retrieve clean Markdown (for example, [https://firebase.google.com/docs/crashlytics/get-started.md](https://firebase.google.com/docs/crashlytics/get-started.md)).
