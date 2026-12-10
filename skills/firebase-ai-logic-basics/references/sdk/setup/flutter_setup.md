# Flutter Setup for Firebase AI Logic

Official documentation:
[Get started with Firebase AI Logic on Flutter](https://firebase.google.com/docs/ai-logic/get-started.md.txt)

This guide covers how to integrate Firebase AI Logic (Gemini API) into your
Flutter applications.

> [!IMPORTANT] **Foundational Workflows & CLI-First Approach:**
>
> 1. **Review Foundation:** Before implementing platform-specific code, ALWAYS
>    review the foundational `firebase-basics` skill to ensure familiarity with
>    core workflows.
> 1. **Backend Provisioning via CLI:** Use the Firebase CLI for backend setup.
>    Running `npx firebase-tools init ailogic` is MANDATORY to provision the
>    service. `flutterfire configure` does NOT enable the AI service and will
>    result in `PERMISSION_DENIED` if skipped.
> 1. **Client Configuration:** Use `flutterfire configure` strictly for
>    generating `firebase_options.dart`. Avoid manual Console configuration.

> [!NOTE] **Renamed SDK.** Firebase AI Logic was formerly "Vertex AI in
> Firebase". The package `firebase_vertexai` has been replaced by `firebase_ai`.
> Always use `firebase_ai` for new projects (`FirebaseAI.googleAI()` for the
> Gemini Developer API or `FirebaseAI.agentPlatform()` for the Agent Platform
> Gemini API; `auth:` / `appCheck:` were deprecated in `firebase_ai` v3.12.0,
> `FirebaseAI.vertexAI()` in v3.15.0, and all three were removed in v5.0.0). See
> the
> [migration guide](https://firebase.google.com/docs/ai-logic/migrate-to-latest-sdk.md.txt).

## Installation

Add the necessary Firebase packages with `flutter pub add` so `pub` resolves the
latest compatible versions:

```bash
flutter pub add firebase_core firebase_app_check firebase_ai
```

Always add `firebase_app_check` alongside `firebase_ai`: the SDK picks up
`FirebaseAppCheck.instance` automatically from the `FirebaseApp`, and Firebase
AI Logic requires App Check to be enforced (see
[App Check Debug Provider](#app-check-debug-provider) below).

## Initialization

Initialize Firebase before using AI Logic.

```dart
import 'package:firebase_core/firebase_core.dart';
import 'package:flutter/material.dart';
import 'firebase_options.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform,
  );
  runApp(const MyApp());
}
```

## Usage

Use `FirebaseAI.googleAI` for the **Gemini Developer API**.

> [!IMPORTANT] **Model Selection:** Always actively fetch or read
> [Firebase AI Logic Models](https://firebase.google.com/docs/ai-logic/models.md.txt)
> to determine a currently supported model ID before writing code. Never guess a
> model name from memory, and do **NOT** use retired or deprecated models—always
> consult the official models documentation above.

### Text Generation

```dart
import 'package:firebase_ai/firebase_ai.dart';

Future<String> generateText(String prompt) async {
  // Limited-use App Check tokens are recommended (and required if you enforce
  // replay protection in the Firebase console):
  final googleAI = FirebaseAI.googleAI(
    useLimitedUseAppCheckTokens: true,
  );
  
  // [AGENT] Replace '<latest_supported_model>' with the latest model applicable for the use case from https://firebase.google.com/docs/ai-logic/models.md.txt (do not use deprecated models)
  final model = googleAI.generativeModel(model: '<latest_supported_model>');

  final response = await model.generateContent([Content.text(prompt)]);
  return response.text ?? 'No response';
}
```

`FirebaseAI.googleAI()` sends requests via the Gemini Developer API (the
default). To send requests via the Agent Platform Gemini API instead, use
`FirebaseAI.agentPlatform()` (optionally pass a
[supported location](https://firebase.google.com/docs/ai-logic/locations?api=vertex)
such as `FirebaseAI.agentPlatform(location: 'us-central1')`; `'global'` is the
default location, and `FirebaseAI.vertexAI()` was deprecated in `v3.15.0` and
removed in `v5.0.0`).

## App Check Debug Provider

For production builds, configure the official attestation providers (Play
Integrity, App Attest or DeviceCheck, and reCAPTCHA Enterprise). Learn more
about
[using App Check to help protect Firebase AI Logic](https://firebase.google.com/docs/ai-logic/app-check.md.txt).

For App Check debug tokens during local development and CI/CD, activate the
debug providers right after `Firebase.initializeApp()` (the `firebase_app_check`
plugin is already added in [Installation](#installation)):

```dart
import 'package:firebase_app_check/firebase_app_check.dart';
import 'package:flutter/foundation.dart';

// In main(), after `await Firebase.initializeApp(...)` and before calling
// `FirebaseAI.googleAI()` or `FirebaseAI.agentPlatform()`:
if (kDebugMode) {
  await FirebaseAppCheck.instance.activate(
    providerAndroid: const AndroidDebugProvider(),
    providerApple: const AppleDebugProvider(),
    providerWeb: WebDebugProvider(),
  );
}
```

- Use `providerAndroid`, `providerApple`, and `providerWeb`. The older
  `androidProvider`, `appleProvider`, and `webProvider` parameters
  (`AndroidProvider.debug`, `AppleProvider.debug`) still appear in many examples
  but were removed in `firebase_app_check` `0.5.0`.
- Only use the debug providers in debug builds, as gated by `kDebugMode` above.
- **App Check enforcement and replay protection**: Firebase AI Logic requires
  Firebase App Check to be enforced (learn about
  [using App Check to help protect Firebase AI Logic](https://firebase.google.com/docs/ai-logic/app-check.md.txt));
  if App Check is not configured in your app and enforced in the Firebase
  console, requests fail with `HTTP 403`. In addition, when **replay
  protection** is enforced, pass `useLimitedUseAppCheckTokens: true` to
  `FirebaseAI.googleAI(...)` (or `FirebaseAI.agentPlatform(...)`) so the SDK
  fetches limited-use tokens (on `firebase_ai` < 5.1.0, this must be passed on
  the very first call for a `FirebaseApp`).
- **CI/CD**: Pass the pre-provisioned token to all three debug providers, e.g.
  `debugToken: const String.fromEnvironment('APP_CHECK_DEBUG_TOKEN')`, and build
  with `--dart-define=APP_CHECK_DEBUG_TOKEN=<token>`.
- **Flutter web**: `providerWeb` is required on web; without it, `activate()`
  throws. `WebDebugProvider` turns on the web debug token itself, so
  `web/index.html` doesn't need `self.FIREBASE_APPCHECK_DEBUG_TOKEN`.
- If the app uses `firebase_ai` 3.11.0 or lower, also set the `appCheck`
  parameter of `FirebaseAI.googleAI(...)` to `FirebaseAppCheck.instance`. Newer
  versions retrieve `FirebaseAppCheck` and `FirebaseAuth` automatically from
  `FirebaseApp` (`appCheck:` and `auth:` were deprecated in `v3.12.0`, omitted
  on `FirebaseAI.agentPlatform()`, and removed in `v5.0.0`).
