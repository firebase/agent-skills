---
name: firebase-crashlytics
description: Comprehensive guide for Firebase Crashlytics on Android, iOS, and Web (Public Preview), including provisioning, SDK setup, and crash/error monitoring. Use this skill when the user asks about Crashlytics, adding crash reporting, error observability, real user monitoring (RUM), client telemetry, client observability, browser or client-side error monitoring, unhandled JavaScript exceptions, source map or symbol uploads, or using the Crashlytics SDK in their application.
compatibility: This skill is best used with the Firebase CLI, but does not require it. Firebase CLI can be accessed through `npx -y firebase-tools@latest`.
metadata:
  author: Google LLC
  category: CloudObservabilityAndMonitoring
---

# Crashlytics

This skill provides a complete guide for getting started with Crashlytics on
Android, iOS, or Web (Public Preview). Crash data collected from client
applications can be read directly using the Firebase CLI
(`crashlytics:reports:list`, `crashlytics:reports:get`,
`crashlytics:issues:get`, `crashlytics:events:list`, `crashlytics:events:get`)
or using the MCP server in the Firebase CLI.

## Prerequisites

Provisioning Crashlytics requires both a Firebase project and a Firebase app
(Android, iOS, or Web). Web apps additionally require Blaze (pay-as-you-go)
billing and backend provisioning via `firebase crashlytics:setup` or the
Firebase Console. To read Crashlytics data from your terminal or agent, use the
Firebase CLI directly (`npx -y firebase-tools@latest`) or install the MCP server
in the Firebase CLI. See the `firebase-basics` skill for references.

## SDK Setup

To learn how to setup Crashlytics in your application code, choose your
platform:

- **Android**: [android_setup.md](references/android_setup.md)
- **iOS**: [ios_setup.md](references/ios_setup.md)
- **Web**: [web_setup.md](references/web_setup.md)

## SDK Usage

The SDK provides a number of features to make crash reports more actionable.

- Add custom keys
- Add custom logs
- Set user identifiers
- Report non-fatal exceptions

To learn how to customize crash reports and add additional debugging data,
consult the documentation for your platform.

- **Android**:
  [Customize Crash Reports for Android](https://firebase.google.com/docs/crashlytics/android/customize-crash-reports.md)
- **iOS**:
  [Customize Crash Reports for Apple Platforms](https://firebase.google.com/docs/crashlytics/ios/customize-crash-reports.md)
- **Web**:
  [Customize Crash Reports for Web](https://firebase.google.com/docs/crashlytics/web/customize-crash-reports.md)
- **Firebase Crashlytics Official Documentation**
  - **Documentation index (`llms.txt`)**: Use your web-fetching tooling to read [https://firebase.google.com/docs/crashlytics/llms.txt](https://firebase.google.com/docs/crashlytics/llms.txt).
  - **Markdown versions of each page (`*.md`)**: Append `.md` to any documentation page URL to retrieve clean Markdown (for example, [https://firebase.google.com/docs/crashlytics/get-started.md](https://firebase.google.com/docs/crashlytics/get-started.md)).
