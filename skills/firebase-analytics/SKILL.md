---
name: firebase-analytics
description: >-
  Comprehensive guide for Google Analytics for Firebase (GA4F), including base
  setup, SDK initialization, screen tracking, and event logging on Android. Use
  this skill when setting up Google Analytics, adding the SDK, or logging
  analytics events. Don't use for standalone CLI login or project/config file
  downloads without Analytics (use firebase-basics), or for Crashlytics, Remote
  Config, Auth, Firestore, or Data Connect.
compatibility: >-
  This skill is best used with the Firebase CLI, but does not require it.
  Firebase CLI can be accessed through `npx -y firebase-tools@latest`.
version: 1.0.0
metadata:
  author: Google LLC
  category: CloudObservabilityAndMonitoring
---

# Firebase Analytics

This skill provides a complete guide for getting started with Google Analytics
for Firebase (GA4F) on Android. It covers base dependency setup,
configuration file placement, initialization, screen tracking, and real-time
event verification.

## Prerequisites

An active Firebase project
[linked to a Google Analytics property](https://support.google.com/analytics/answer/9289234).
See the `firebase-basics` skill for references on project initialization, CLI
login, and downloading app configuration files (`google-services.json`).

## SDK Setup

To learn how to set up Google Analytics for Firebase in your Android application
code and verify events in real time with DebugView, see:

*   **Android**: [android_setup.md](references/android_setup.md)

## SDK Usage

Google Analytics for Firebase automatically logs some events and user
properties; you can also define custom events and properties.

*   [Log events (custom or recommended)](https://firebase.google.com/docs/analytics/events)
*   [Set user properties](https://firebase.google.com/docs/analytics/user-properties)
*   Track screens: [android_screen_views.md](references/android_screen_views.md)
*   [Configure data collection and consent mode](https://firebase.google.com/docs/analytics/configure-data-collection)

To learn how to customize event logging and configure advanced behaviors,
consult the Android documentation:

- [Get started with Google Analytics for Android](https://firebase.google.com/docs/analytics/android/get-started)
- **Google Analytics for Firebase Official Documentation**
  - **Documentation index (`llms.txt`)**: Use your web-fetching tooling to read [https://firebase.google.com/docs/analytics/llms.txt](https://firebase.google.com/docs/analytics/llms.txt).
  - **Markdown versions of each page (`*.md`)**: Append `.md` to any documentation page URL to retrieve clean Markdown (for example, [https://firebase.google.com/docs/analytics/get-started.md](https://firebase.google.com/docs/analytics/get-started.md)).
