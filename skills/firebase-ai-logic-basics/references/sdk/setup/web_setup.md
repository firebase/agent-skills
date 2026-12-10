# Firebase AI Logic on Web (JavaScript)

Official documentation:
[Get started with Firebase AI Logic on Web](https://firebase.google.com/docs/ai-logic/get-started.md.txt)

## Installation

The library is part of the standard Firebase Web SDK (`firebase@13.0.0+`
requires Node.js `>=24.12.0`):

```bash
npm install firebase@latest
```

> [!NOTE] **Renamed SDK.** Firebase AI Logic was formerly "Vertex AI in
> Firebase". The current entry point is `firebase/ai` (`getAI`,
> `getGenerativeModel`, `GoogleAIBackend`, `AgentPlatformBackend`). If the app
> still imports from `firebase/vertexai`, calls `getVertexAI`, or uses
> `VertexAIBackend` (removed in `firebase@13.0.0` / `@firebase/ai@3.0.0`),
> migrate it; do not generate new code against the old entry point. See the
> [migration guide](https://firebase.google.com/docs/ai-logic/migrate-to-latest-sdk.md.txt).

## Initialization Pattern

First, ensure you have initialized the Firebase App (see `firebase-basics`
skill). Then, initialize the AI Logic service as below:

```javascript
import { initializeApp } from "firebase/app";
import { getAI, getGenerativeModel, GoogleAIBackend } from "firebase/ai";


// If running in Firebase App Hosting, you can skip Firebase Config and instead use:
// const app = initializeApp();

const firebaseConfig = {
  // ... your firebase config
};

const app = initializeApp(firebaseConfig);

// Initialize the Gemini Developer API backend service.
// Limited-use App Check tokens are recommended (and required if you enforce
// replay protection in the Firebase console):
const ai = getAI(app, {
  backend: new GoogleAIBackend(),
  useLimitedUseAppCheckTokens: true,
});

// [AGENT] Replace "<latest_supported_model>" with the latest model applicable for the use case from https://firebase.google.com/docs/ai-logic/models.md.txt (do not use deprecated models)
const model = getGenerativeModel(ai, { model: "<latest_supported_model>" });
```

`new GoogleAIBackend()` sends requests via the Gemini Developer API (the
default). To send requests via the Agent Platform Gemini API instead, use
`backend: new AgentPlatformBackend()` (optionally pass a
[supported location](https://firebase.google.com/docs/ai-logic/locations?api=vertex)
such as `new AgentPlatformBackend("us-central1")`; `"global"` is the default
location, and `VertexAIBackend` was removed in `firebase@13.0.0`).

### App Check Enforcement and Replay Protection

Firebase AI Logic requires Firebase App Check to be enforced (learn about
[using App Check to help protect Firebase AI Logic](https://firebase.google.com/docs/ai-logic/app-check.md.txt)).
If App Check is not configured in your app and enforced in the Firebase console,
requests fail with `HTTP 403`.

In addition, when **replay protection** is enforced in App Check, pass
`useLimitedUseAppCheckTokens: true` on the **first** `getAI()` call for that
`(app, backend)` (as of `@firebase/ai@3.1.0`, `getAI()` caches instances per
`(app, backend)` and throws `AIError` (`already-initialized`) if a later call
passes a different `useLimitedUseAppCheckTokens` value; omitting the option on
later calls reuses the existing instance):

```javascript
const ai = getAI(app, {
  backend: new GoogleAIBackend(),
  useLimitedUseAppCheckTokens: true,
});
```

This instructs the SDK to fetch fresh limited-use App Check tokens for requests
rather than reusing standard cached App Check tokens.

## Core Capabilities

### Text-Only Generation

```javascript
async function generateText(prompt) {
  const result = await model.generateContent(prompt);
  // `result.response` is a plain object for generateContent (only the
  // generateContentStream result's `.response` is a Promise).
  const response = result.response;
  return response.text();
}
```

## App Check Debug Provider

For production builds, configure the official reCAPTCHA Enterprise attestation
provider. Learn more about
[using App Check to help protect Firebase AI Logic](https://firebase.google.com/docs/ai-logic/app-check.md.txt).

App Check debug tokens for local development and CI/CD:

- **Local development**: Set `self.FIREBASE_APPCHECK_DEBUG_TOKEN = true;` before
  initializing App Check (generates a token in the browser console; do not
  hardcode secret strings in client code).
- **CI/CD**: Pass the pre-provisioned token from the environment instead (e.g.
  `self.FIREBASE_APPCHECK_DEBUG_TOKEN = process.env.APP_CHECK_DEBUG_TOKEN`).

### Debug Token Persistence

When testing AI Logic on Web with App Check, clearing site data, using
incognito/private windows, or switching browsers generates a new debug token
when `self.FIREBASE_APPCHECK_DEBUG_TOKEN = true` is used. To avoid this debug
token churn without leaking secrets into client bundles, keep stable debug
tokens in a gitignored `.env.development.local` file (skipped in production
builds; never use `.env.local`, which both Next.js and Vite load during
production builds) and guard debug activation with a dev-mode check so bundlers
dead-code-eliminate it in production:

> [!WARNING] **CRITICAL: Never Hardcode or Commit Debug Tokens** Never hardcode
> debug token strings in web source code. Always load them from a local,
> gitignored `.env.development.local` file gated behind a dev-mode check.

```javascript
import { initializeAppCheck, ReCaptchaEnterpriseProvider } from "firebase/app-check";

// Browser only: reCAPTCHA (and `self`) are unavailable during server rendering.
if (typeof window !== "undefined") {
  // Next.js: put NEXT_PUBLIC_APP_CHECK_DEBUG_TOKEN in gitignored .env.development.local
  if (
    typeof process !== "undefined" &&
    process.env.NODE_ENV === "development"
  ) {
    self.FIREBASE_APPCHECK_DEBUG_TOKEN =
      process.env.NEXT_PUBLIC_APP_CHECK_DEBUG_TOKEN || true;
  }
  // Vite (ESM): put VITE_APP_CHECK_DEBUG_TOKEN in .env.development.local instead and use:
  // if (import.meta.env.DEV) {
  //   self.FIREBASE_APPCHECK_DEBUG_TOKEN = import.meta.env.VITE_APP_CHECK_DEBUG_TOKEN || true;
  // }

  initializeAppCheck(app, {
    provider: new ReCaptchaEnterpriseProvider("/* reCAPTCHA site key */"),
    isTokenAutoRefreshEnabled: true,
  });
}
```

> [!IMPORTANT] **Server rendering (Next.js, SvelteKit, etc.):**
> `initializeAppCheck` and the reCAPTCHA provider only work in the browser. Run
> the block above from client-side code only (for example a `"use client"`
> component or inside `useEffect`), never during SSR. If server-rendered code
> must call Firebase AI Logic, use
> [`initializeServerApp`](https://firebase.google.com/docs/web/ssr-apps.md.txt)
> and pass it the App Check token obtained on the client.
