# Firebase Crashlytics - Web Setup Guide

This guide details the setup and configuration of Firebase Crashlytics for web
applications (**Public Preview**).

Important references:

- Refer to `skills/firebase-basics/references/web_setup.md` for project
  creation and registering a web app (note the Dual-Package Hazard warning below
  regarding `@firebase/app` vs. `firebase/app` imports).
- Refer to the
  [Get started with Firebase Crashlytics for Web](https://firebase.google.com/docs/crashlytics/web/get-started)
  guide for detailed configuration, architecture, and framework documentation.

> [!IMPORTANT] **Scope & Architecture (Client-Side Browser JS Only)**
>
> - Crashlytics for Web captures **client-side browser JavaScript errors only**.
>   It does **not** capture server-side backend errors (such as Python, Node.js,
>   or Go exceptions on Cloud Run, App Hosting SSR, or Cloud Functions). For
>   server-side errors, pair Crashlytics Web with **Google Cloud Error
>   Reporting** and Cloud Logging.
> - Initialize Crashlytics in the **top-level browser document context**. Do
>   **not** inject the SDK inside sandboxed iframes (such as Streamlit
>   `st.components.v1.html`), where sandbox/cross-origin boundaries prevent
>   capturing host-page errors.

## Prerequisites

- Ensure the Firebase project and web app are created (see
  `skills/firebase-basics/references/web_setup.md`).
- **Firebase JS SDK**: Requires **`firebase` v13.2.0 or later** (first Public
  Preview release). If `package.json` pins an older version (e.g., `^12.x`),
  upgrade to `firebase@latest` (`>= 13.2.0`) before importing Crashlytics.
- **Firebase CLI**: Requires version **v15.35.0** or later, authenticated
  (`firebase login`), and project set (`firebase use <PROJECT_ID>`).
- **Permissions & Billing**: Cloud project **Owner** permissions (required to
  enable APIs and IAM roles) and **Blaze (pay-as-you-go)** billing enabled.

______________________________________________________________________

## 1. Configure Firebase / Cloud Project

> [!IMPORTANT] **[AGENT] MANDATORY PROVISIONING GATE**
>
> Do **not** declare Crashlytics for Web configured or active based on SDK code
> edits alone. Before claiming Crashlytics is active, you MUST either:
>
> 1. Run `firebase crashlytics:setup` below and verify it succeeds, **or**
> 1. Obtain explicit confirmation from the user that they completed Web
>    Crashlytics provisioning in the Firebase Console (**DevOps & Engagement >
>    Crashlytics > Set up Crashlytics**) with **Blaze** billing enabled.

Web Crashlytics uses Cloud Logging (with Log Analytics), Error Reporting, and
Cloud Storage under the hood. Run the Firebase CLI to provision your project and
web app:

```bash
npx -y firebase-tools@latest crashlytics:setup \
  --app <YOUR_FIREBASE_APP_ID> \
  --project <YOUR_FIREBASE_PROJECT_ID>
```

This command verifies Blaze billing, enables required APIs
(`firebasetelemetry.googleapis.com`, `firebasetelemetryadmin.googleapis.com`,
`firebasecrashlytics.googleapis.com`, and `clienttelemetry.googleapis.com`),
updates restricted web API key allowlists for `clienttelemetry.googleapis.com`,
provisions Cloud Logging with Log Analytics, and configures Crashlytics
telemetry settings. (Pass `--location <LOCATION_ID>` if using a non-`global`
Cloud Logging region.)

______________________________________________________________________

## 2. Install Packages, Core Exports & Initialize SDK

Install or upgrade the Firebase JS SDK (**minimum `firebase@13.2.0`**):

```bash
npm install firebase@latest
```

### Core Public Preview Exports (`@firebase/crashlytics`)

- `getCrashlytics(app?: FirebaseApp, options?: CrashlyticsOptions): Crashlytics`
  — returns/initializes the Crashlytics instance and automatically registers
  global browser `error` and `unhandledrejection` listeners
  (`captureUnhandledErrors` defaults to `true`).
- `recordError(crashlytics, error, attributes?)` (`error: unknown`,
  `attributes?: Attributes`): manually queues a handled exception with optional
  key/value attributes.
- `flush(crashlytics: Crashlytics): Promise<void>` — immediately uploads all
  queued telemetry records.
- Key `CrashlyticsOptions` fields: `appVersion?: string`,
  `captureUnhandledErrors?: boolean` (default `true`),
  `customAttributes?: Attributes`, `region?: string` (default `'global'`).

> [!IMPORTANT] **Consistent `CrashlyticsOptions` / Shared Instance**
>
> Once Crashlytics is initialized with `CrashlyticsOptions` (such as
> `appVersion`), calling bare `getCrashlytics(app)` later without matching
> options throws `getCrashlytics() cannot be called with different options` at
> runtime. Export a shared `crashlyticsOptions` object (or an initialized
> `crashlytics` singleton from `src/lib/firebase.ts`) and reuse it everywhere.

### Initialize `FirebaseApp` Singleton

Create a shared initialization module using the scoped `@firebase/app`
namespace:

```ts
// src/lib/firebase.ts
import { initializeApp, getApps, getApp } from '@firebase/app';

const firebaseConfig = {
  apiKey: '<API_KEY>',
  authDomain: '<AUTH_DOMAIN>',
  projectId: '<PROJECT_ID>',
  storageBucket: '<STORAGE_BUCKET>',
  messagingSenderId: '<MESSAGING_SENDER_ID>',
  appId: '<FIREBASE_APP_ID>',
};

// Guarantee singleton initialization across renders or module refreshes
export const app = getApps().length === 0
  ? initializeApp(firebaseConfig)
  : getApp();
```

> [!WARNING] **Dual-Package Hazard: Never Mix `firebase/app` with
> `@firebase/crashlytics`**
>
> Importing `initializeApp` from unscoped `firebase/app` (such as snippets
> copied from the Firebase Console or
> `skills/firebase-basics/references/web_setup.md`) while importing from
> `@firebase/crashlytics` causes bundlers to load two separate internal
> registries, throwing `Component crashlytics has not been registered yet` at
> runtime.
>
> 1. Standardize **all** Firebase imports in the project to the scoped
>    `@firebase/*` namespace (`@firebase/app`, `@firebase/crashlytics`,
>    `@firebase/crashlytics/react`, etc.), converting any existing
>    `firebase/app` imports.
> 1. In **Vite**, explicitly deduplicate `@firebase/app` in `vite.config.ts`:
>    ```ts
>    resolve: {
>      dedupe: ['@firebase/app'],
>    }
>    ```

**TypeScript `verbatimModuleSyntax` tip**: When `tsconfig.json` enables
`"verbatimModuleSyntax": true` (common in Vite and Angular templates), import
interfaces with explicit `type` imports:

```ts
import { initializeApp, type FirebaseApp } from '@firebase/app';
import { getCrashlytics, type Crashlytics } from '@firebase/crashlytics';
```

______________________________________________________________________

## 3. Configure Automatic Error Capturing (Frameworks & Vanilla JS)

Choose the setup matching your app's architecture. All snippets reuse the shared
`app` export initialized with `@firebase/app`.

### React / Vite (without React Router)

Entry point: `@firebase/crashlytics/react`
Signature: `FirebaseCrashlytics({ firebaseApp, crashlyticsOptions? }): null`

Render `<FirebaseCrashlytics>` near the root of your app (such as `src/App.tsx`
or `src/main.tsx`):

```tsx
// src/App.tsx
import React from 'react';
import { FirebaseCrashlytics } from '@firebase/crashlytics/react';
import { app } from './lib/firebase';

export default function App() {
  return (
    <>
      <FirebaseCrashlytics firebaseApp={app} />
      {/* Your app components */}
    </>
  );
}
```

Note: `<FirebaseCrashlytics>` only captures uncaught errors. To report errors
caught by a React Error Boundary, call `recordError(crashlytics, error)` in the
boundary's error handler using your shared `crashlytics` instance (or
`getCrashlytics(app, crashlyticsOptions)` with the same options passed to
`<FirebaseCrashlytics>`).

### React Router (v6+)

Entry point: `@firebase/crashlytics/react-router`
Props: `firebaseApp: FirebaseApp`, `crashlyticsOptions?: CrashlyticsOptions`,
plus standard React Router `RoutesProps` (`children`, etc.).

Replace React Router's `<Routes>` container with `<CrashlyticsRoutes>` to map
route error boundaries and track parameterized route paths (e.g.,
`/profile/:userId`):

```tsx
// src/App.tsx
import React from 'react';
import { BrowserRouter, Route } from 'react-router-dom';
import { CrashlyticsRoutes } from '@firebase/crashlytics/react-router';
import { app } from './lib/firebase';
import Home from './pages/Home';
import Profile from './pages/Profile';

export default function App() {
  return (
    <BrowserRouter>
      <CrashlyticsRoutes firebaseApp={app}>
        <Route path="/" element={<Home />} />
        <Route path="/profile/:userId" element={<Profile />} />
      </CrashlyticsRoutes>
    </BrowserRouter>
  );
}
```

### Next.js

**Next.js 15.3+ (recommended): Client instrumentation
(`instrumentation-client.ts`)**

Create `src/instrumentation-client.ts` (or `instrumentation-client.ts` at the
project root if not using `src/`). Next.js executes this file in the browser
before React hydration with zero changes to `layout.tsx`:

```ts
// src/instrumentation-client.ts
import { getCrashlytics } from '@firebase/crashlytics';
import { app } from './lib/firebase';

getCrashlytics(app);
```

**Next.js < 15.3: Client Component provider in App Router**

Because `layout.tsx` is a Server Component and `FirebaseApp` is
non-serializable, wrap `<FirebaseCrashlytics>` in a `'use client'` provider:

```tsx
// src/components/CrashlyticsProvider.tsx
'use client';

import React from 'react';
import { FirebaseCrashlytics } from '@firebase/crashlytics/react';
import { app } from '../lib/firebase';

export function CrashlyticsProvider({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <>
      <FirebaseCrashlytics firebaseApp={app} />
      {children}
    </>
  );
}
```

Then wrap your root layout (`src/app/layout.tsx`) with `<CrashlyticsProvider>`.

### TanStack Router

Initialize `getCrashlytics(app)` and bind `recordError` inside `defaultOnCatch`:

```ts
import { recordError, getCrashlytics } from '@firebase/crashlytics';
import { app } from './lib/firebase';
import { createRouter } from '@tanstack/react-router';
import { routeTree } from './routeTree.gen';

const crashlytics = getCrashlytics(app);

const router = createRouter({
  routeTree,
  defaultOnCatch: (error, errorInfo) => {
    recordError(crashlytics, error, errorInfo);
  },
});
```

### Angular

Entry point: `@firebase/crashlytics/angular`
Signature: `provideCrashlytics(getAppFn, options?)` where `getAppFn` returns a
`FirebaseApp` and `options` is an optional `CrashlyticsOptions`.

Add `provideCrashlytics(() => app)` to `providers` in `src/app/app.config.ts`:

```ts
// src/app/app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideRouter } from '@angular/router';
import { provideCrashlytics } from '@firebase/crashlytics/angular';
import { app } from '../lib/firebase';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes),
    provideCrashlytics(() => app),
  ],
};
```

### Vanilla JS / Non-Framework Apps

Call `getCrashlytics(app)` once during client startup:

```ts
// src/main.ts
import { getCrashlytics } from '@firebase/crashlytics';
import { app } from './lib/firebase';

export const crashlytics = getCrashlytics(app);
```

Note: Calling `getCrashlytics(app)` **automatically registers global `error` and
`unhandledrejection` window listeners** (`captureUnhandledErrors` defaults to
`true`). Do **not** wire duplicate manual
`window.addEventListener('error', ...)` or
`window.addEventListener('unhandledrejection', ...)` handlers unless you
explicitly pass `{ captureUnhandledErrors: false }`.

______________________________________________________________________

## 4. Stack Trace De-obfuscation (Source Map Generation & Upload)

### Step 1: Enable Production Source Maps in Your Bundler

- **Vite (`vite.config.ts`)** (outputs to `dist`; also includes `@firebase/app`
  deduplication):

  ```ts
  // vite.config.ts
  import { defineConfig } from 'vite';
  import react from '@vitejs/plugin-react';

  export default defineConfig({
    plugins: [react()],
    resolve: {
      dedupe: ['@firebase/app'],
    },
    build: {
      sourcemap: true, // or 'hidden' to omit sourceMappingURL comments
    },
  });
  ```

- **Next.js (`next.config.ts`)** (outputs to `.next`):

  ```ts
  // next.config.ts
  import type { NextConfig } from 'next';

  const nextConfig: NextConfig = {
    productionBrowserSourceMaps: true,
  };

  export default nextConfig;
  ```

- **Angular (`angular.json`)** (outputs to `dist`; ensure content-hashed
  filenames via `"outputHashing": "all"`):

  ```json
  "options": {
    "sourceMap": true,
    "outputHashing": "all"
  }
  ```

### Step 2: Upload Source Maps via Firebase CLI

After building production bundles, upload `.js.map` files using the Firebase
CLI:

```bash
npx -y firebase-tools@latest crashlytics:sourcemap:upload \
  --project <YOUR_FIREBASE_PROJECT_ID> \
  --app <YOUR_FIREBASE_APP_ID> \
  --debug <BUILD_OUTPUT_DIRECTORY>
```

> [!CAUTION] Ensure `.map` files are deleted or are not publicly accessible in
> your hosted app to avoid leaking source code.

Pass `--clean` to delete local `.js.map` files immediately after uploading. You
can automate this in `package.json`:

```json
"scripts": {
  "build": "vite build && npx -y firebase-tools@latest crashlytics:sourcemap:upload --project <YOUR_FIREBASE_PROJECT_ID> --app <YOUR_FIREBASE_APP_ID> --clean --debug dist"
}
```

(Replace `vite build` / `dist` with `next build` / `.next` for Next.js or
`ng build` / `dist` for Angular.)

Reference:
[Get readable crash reports (Web)](https://firebase.google.com/docs/crashlytics/web/get-deobfuscated-reports).

______________________________________________________________________

## 5. Force a Test Crash, Verify & Troubleshoot

1. Add a temporary on-demand crash trigger inside a user action handler (e.g., a
   button click):
   ```tsx
   <button onClick={() => { throw new Error("Test Crash"); }}>Trigger Test Crash</button>
   ```
   Or, to verify end-to-end transmission immediately without waiting for
   batching or page unload, call `recordError` followed by `await flush`:
   ```ts
   import { recordError, flush, getCrashlytics } from '@firebase/crashlytics';
   import { app, crashlyticsOptions } from './lib/firebase';

   async function triggerImmediateTestCrash() {
     // Reuse the same crashlyticsOptions used at init (or import a shared
     // crashlytics singleton) to avoid an options-mismatch runtime error.
     const crashlytics = getCrashlytics(app, crashlyticsOptions);
     recordError(crashlytics, new Error('Crashlytics Web SDK Test Error'), {
       priority: 'IMMEDIATE',
       testEvent: true,
     });
     await flush(crashlytics);
   }
   ```
1. Trigger the test error in the running web application.
1. Verify in the Firebase Console:
   - Navigate to
     `https://console.firebase.google.com/u/0/project/<YOUR_FIREBASE_PROJECT_ID>/crashlytics/app/web:<YOUR_FIREBASE_APP_ID>/issues`
   - Alternatively, verify using the `crashlytics_get_report` MCP tool (if the
     Firebase MCP server is installed) or directly via the Firebase CLI
     (`npx -y firebase-tools@latest crashlytics:reports:get`).
1. Remove the temporary test crash code once verified.

### Verification & Troubleshooting Checklist

Unit tests or an HTTP 200 response from the deployed app do **not** prove
Crashlytics telemetry is ingesting. Before declaring setup verified:

- **Provisioning confirmed**: Step 1 (`firebase crashlytics:setup` or Firebase
  Console setup + **Blaze** billing) completed cleanly.
- **No HTTP 403 on telemetry upload**: Open browser DevTools **Network** tab
  while triggering/flushing the test error and check requests to
  `clienttelemetry.googleapis.com`. An **HTTP 403 (Forbidden)** typically means
  the `firebaseConfig.apiKey` has API restrictions in Cloud Console
  **Credentials** — add **Cloud Client Telemetry API**
  (`clienttelemetry.googleapis.com`) to the key's allowed APIs list (matching
  Step 1; if restricted, also allow **Firebase Telemetry API**
  `firebasetelemetry.googleapis.com` for `GetClientConfig` sampling fetches).
- **Required APIs & Log Analytics enabled**: Confirm
  `clienttelemetry.googleapis.com`, `firebasecrashlytics.googleapis.com`,
  `firebasetelemetry.googleapis.com`, `firebasetelemetryadmin.googleapis.com`,
  `logging.googleapis.com`, and `storage.googleapis.com` are enabled and **Log
  Analytics** is enabled in Cloud Console **Logs Storage**.
- **No registry mismatch**: Confirm the browser console does not show
  `Component crashlytics has not been registered yet` (fix mixed `firebase/app`
  imports and Vite `resolve.dedupe`).

Reference:
[Test your implementation (Web)](https://firebase.google.com/docs/crashlytics/web/test-implementation).

______________________________________________________________________

## 6. Debugging with AI Agents

AI coding agents can assist with investigating web crashes:

- **Firebase CLI**: Query reports, issues, and sample crash events directly via
  `npx -y firebase-tools@latest` using `crashlytics:reports:list`,
  `crashlytics:reports:get`, `crashlytics:issues:get`,
  `crashlytics:events:list`, and `crashlytics:events:get`.
- **MCP Tools (`crashlytics:connect`)**: Guided workflow prompt to query issues,
  inspect de-obfuscated sourcemaps against local code, and draft fixes (see
  [Crashlytics AI assistance with MCP](https://firebase.google.com/docs/crashlytics/ai-assistance-mcp)).
- **REST API & Telemetry Metadata**: Programmatically query issues via the
  [Firebase Crashlytics REST API](https://firebase.google.com/docs/reference/crashlytics/rest)
  using web dimensions (`browser.platform`, `user_agent.*`). See
  [Web browser metadata](https://firebase.google.com/docs/crashlytics/cloud-logging-schema#browser-metadata).

______________________________________________________________________

## 7. Additional Configuration & References

### App Versioning (`CrashlyticsOptions.appVersion`)

Pass `appVersion` in `CrashlyticsOptions` (using a release string or build-time
environment variable) to isolate regressions by deployment. Export the shared
`crashlyticsOptions` object so any later `getCrashlytics(app, options)` call
passes identical options:

- **Vite (React, React Router, TanStack Router, Vanilla JS)**:
  ```tsx
  // src/lib/firebase.ts (shared options)
  export const crashlyticsOptions = {
    appVersion: import.meta.env.VITE_APP_VERSION,
  };

  // Vanilla JS / TanStack Router:
  getCrashlytics(app, crashlyticsOptions);

  // React / React Router:
  <FirebaseCrashlytics firebaseApp={app} crashlyticsOptions={crashlyticsOptions} />
  // Or: <CrashlyticsRoutes firebaseApp={app} crashlyticsOptions={crashlyticsOptions}>
  ```
- **Next.js** (use `process.env.NEXT_PUBLIC_APP_VERSION`; `import.meta.env` is
  Vite-only and fails in Next.js):
  ```tsx
  // src/lib/firebase.ts (shared options)
  export const crashlyticsOptions = {
    appVersion: process.env.NEXT_PUBLIC_APP_VERSION,
  };

  // Next.js 15.3+ (src/instrumentation-client.ts):
  getCrashlytics(app, crashlyticsOptions);

  // Next.js < 15.3 (src/components/CrashlyticsProvider.tsx):
  <FirebaseCrashlytics firebaseApp={app} crashlyticsOptions={crashlyticsOptions} />
  ```
- **Angular**:
  ```ts
  export const crashlyticsOptions = { appVersion: '1.0.0' };
  provideCrashlytics(() => app, crashlyticsOptions);
  ```

### Programmatic Error Capturing & Force Flushing

```ts
import { recordError, flush, getCrashlytics } from '@firebase/crashlytics';
import { app, crashlyticsOptions } from './lib/firebase';

// Reuse the same crashlyticsOptions used at initialization (or import an
// already-initialized crashlytics singleton).
const crashlytics = getCrashlytics(app, crashlyticsOptions);

async function submitPaymentForm() {
  try {
    await processTransaction();
  } catch (error) {
    recordError(crashlytics, error, {
      userTier: 'Premium Gold',
      checkoutStage: 'BillingAddressVerification',
    });
    // Optional: force immediate upload before a reload/navigation
    await flush(crashlytics);
  }
}
```

### Further Documentation

- **[Customize Crash Reports (Web)](https://firebase.google.com/docs/crashlytics/web/customize-crash-reports)**:
  - **[Alerting](https://firebase.google.com/docs/crashlytics/alerts-default)**:
    Configure email alerts for new and regressed issues via Firebase Console,
    CLI (`crashlyticsWebAlerts`), or Cloud Monitoring.
  - **[Sampling](https://firebase.google.com/docs/crashlytics/web/customize-crash-reports#configure-sampling)**:
    Control Cloud Logging volume and costs via Console sampling slider, Firebase
    Telemetry Admin API (`PATCH`), or Cloud Logging exclusion filters.
  - **[Force 100% Sampling for Debugging](https://firebase.google.com/docs/crashlytics/web/customize-crash-reports#configure-sampling)**:
    Override sampling locally during development via
    `self.FIREBASE_TELEMETRY_DEBUG = true`.
  - **[Enable/Disable Telemetry Collection](https://firebase.google.com/docs/crashlytics/web/customize-crash-reports#disable-or-enable-telemetry)**:
    Programmatically toggle collection with Telemetry Admin API `:enable` and
    `:disable` methods.
  - **[Log Schema](https://firebase.google.com/docs/crashlytics/cloud-logging-schema#log-schema)**:
    Field definitions and payload structures for Cloud Logging telemetry
    records.
  - **[Troubleshooting & Best Practices](https://firebase.google.com/docs/crashlytics/troubleshooting#platform-support-web)**:
    Dual-package hazards, `verbatimModuleSyntax`, and platform support notes.
