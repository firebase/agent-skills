# Client-to-Server Token Transport for Firebase SSR

Server middleware cannot read browser IndexedDB (where Firebase Auth persists
tokens), and client framework interceptors (such as Angular's `HttpInterceptor`
or `fetch` wrappers) miss top-level browser document navigations (`GET` page
loads and reloads). To pass the signed-in user's credentials to
`initializeServerApp`, attach tokens at the browser/origin level using either a
**Service Worker** (recommended) or **client cookie syncing**.

> [!NOTE] Prefer keeping authentication on the client. The Firebase Auth JS SDK
> is built for client-side sessions, and auth-restricted views rarely benefit
> from SSR caching. Render public data on the server with `initializeServerApp`
> (omitting `authIdToken`) and load authenticated views in the browser. Add
> token transport only when initial SSR HTML must include user-specific data.

**CDN caching**: Shared CDNs (including Cloud CDN behind Firebase App Hosting)
cache `GET` requests carrying `Authorization` headers or request cookies if the
response sets explicit cache directives (such as `public`, `max-age`, or
`s-maxage`; only response `Set-Cookie` prevents caching, not request `Cookie`).
Send `Cache-Control: private, no-store` (or `private, no-cache`) on every
authenticated SSR response.

## 1. Service Worker Request Interception (Recommended)

A Service Worker sits between the browser and the network, so it intercepts
same-origin document navigations, Next.js RSC fetches, React Router loader and
action requests, and Server Actions before framework JS boots. Because it has
access to Firebase Auth's IndexedDB state, it can silently refresh expired
1-hour ID tokens via `getIdToken()` before forwarding requests. **Only** attach
tokens to safe `GET`/`HEAD` navigations and to non-navigation requests
originating from a controlled same-origin client (`event.clientId` verified via
`clients.get()`), so cross-site `POST` form navigations or third-party
subresource requests are never promoted to authenticated `same-origin` requests
(preventing CSRF).

> [!NOTE] Bundle the Service Worker (with Vite, esbuild, or Webpack) into your
> framework's static assets directory (such as `public/auth-service-worker.js`)
> when using ES module imports from `firebase/app` and `firebase/auth`.

```typescript
// auth-service-worker.ts (bundled to public/auth-service-worker.js)
/// <reference lib="webworker" />
import { initializeApp } from "firebase/app";
import { getAuth, getIdToken } from "firebase/auth";

declare const self: ServiceWorkerGlobalScope;

const serializedConfig = new URL(self.location.href).searchParams.get(
  "firebaseConfig"
);
if (!serializedConfig) {
  throw new Error("Missing firebaseConfig query parameter.");
}

const app = initializeApp(JSON.parse(serializedConfig));
const auth = getAuth(app);

// Optional: cached App Check token forwarded from the main thread via postMessage
let latestAppCheckToken: string | undefined;

self.addEventListener("activate", (event) => {
  event.waitUntil(self.clients.claim());
});

self.addEventListener("message", (event) => {
  if (
    event.data?.type === "SET_APP_CHECK_TOKEN" &&
    typeof event.data.token === "string"
  ) {
    latestAppCheckToken = event.data.token;
  }
});

async function getFreshIdToken(): Promise<string | null> {
  await auth.authStateReady();
  if (!auth.currentUser) return null;
  try {
    return await getIdToken(auth.currentUser);
  } catch {
    return null;
  }
}

async function fetchWithFirebaseTokens(
  req: Request,
  clientId: string
): Promise<Response> {
  // For non-navigation requests, verify the initiator is a controlled
  // same-origin client before attaching credentials.
  if (req.mode !== "navigate") {
    const client = clientId ? await self.clients.get(clientId) : undefined;
    if (!client) {
      return fetch(req);
    }
  }

  const idToken = await getFreshIdToken();
  if (!idToken && !latestAppCheckToken) {
    return fetch(req);
  }

  const headers = new Headers(req.headers);
  if (idToken) {
    headers.set("Authorization", `Bearer ${idToken}`);
  }
  if (latestAppCheckToken) {
    headers.set("x-firebase-appcheck", latestAppCheckToken);
  }

  // Clone before reading req.arrayBuffer() so fallbackReq stays unconsumed if
  // reconstructing the Request throws.
  const fallbackReq = req.clone();
  let authedRequest: Request;
  try {
    const body =
      req.method !== "GET" && req.method !== "HEAD"
        ? await req.arrayBuffer()
        : undefined;

    // Construct from req.url with mode: "same-origin" because browsers reject
    // cloning mode: "navigate" Requests directly into new Request(req, ...).
    authedRequest = new Request(req.url, {
      method: req.method,
      headers,
      mode: "same-origin",
      credentials: req.credentials,
      cache: req.cache === "only-if-cached" ? "default" : req.cache,
      redirect: req.redirect,
      referrer: req.referrer,
      ...(body !== undefined ? { body } : {}),
    });
  } catch {
    return fetch(fallbackReq);
  }

  return fetch(authedRequest);
}

self.addEventListener("fetch", (event) => {
  const req = event.request;
  const url = new URL(req.url);
  const isSameOrigin = url.origin === self.location.origin;
  const isSecureContext =
    self.location.protocol === "https:" ||
    self.location.hostname === "localhost";

  if (!isSameOrigin || !isSecureContext) {
    return;
  }

  // Never attach tokens to cross-site-triggerable POST navigations or no-cors
  // subresource requests; non-navigation requests must originate from a client.
  if (req.mode === "navigate") {
    if (req.method !== "GET" && req.method !== "HEAD") {
      return;
    }
  } else if (req.mode === "no-cors" || !event.clientId) {
    return;
  }

  event.respondWith(fetchWithFirebaseTokens(req, event.clientId));
});
```

### Forwarding App Check Tokens (Optional)

`ReCaptchaV3Provider` and `ReCaptchaEnterpriseProvider` require the browser DOM,
so guard App Check initialization from running during SSR and forward tokens to
the active Service Worker. In React 19.3+, mark a Client Component browser-only
with [`use(browser(...))`](https://react.dev/reference/react-dom/browser) inside
a `<Suspense fallback={null}>` boundary (on React 18–19.2, omit `use(browser)`
and `<Suspense>`, since `useEffect` already runs only in the browser; in
Angular, use `isPlatformBrowser(platformId)`):

```tsx
// AppCheckForwarder.tsx (render inside <Suspense fallback={null}>)
"use client";
import { use, useEffect } from "react";
import { browser } from "react-dom";
import {
  initializeAppCheck,
  onTokenChanged,
  ReCaptchaV3Provider,
  type AppCheck,
} from "firebase/app-check";
import { app } from "./firebaseClient";

let appCheck: AppCheck | undefined;

export function AppCheckForwarder() {
  use(browser("App Check requires browser APIs."));

  useEffect(() => {
    appCheck ??= initializeAppCheck(app, {
      provider: new ReCaptchaV3Provider("RECAPTCHA_SITE_KEY"),
      isTokenAutoRefreshEnabled: true,
    });

    return onTokenChanged(appCheck, ({ token }) => {
      navigator.serviceWorker?.controller?.postMessage({
        type: "SET_APP_CHECK_TOKEN",
        token,
      });
    });
  }, []);

  return null;
}
```

### Registering the Service Worker

Pass your public `firebaseConfig` in the registration URL query string so the
Service Worker needs no hardcoded config:

```typescript
const swUrl = `/auth-service-worker.js?firebaseConfig=${encodeURIComponent(
  JSON.stringify(firebaseConfig)
)}`;
navigator.serviceWorker?.register(swUrl);
```

Run this registration in browser-only code (after hydration or on your sign-in
page):

- **Next.js**: Inside a `"use client"` component `useEffect` (e.g.,
  `ClientAuthProvider`).
- **React Router**: Inside `useEffect` in `app/root.tsx`.
- **Angular SSR**: Serve `/auth-service-worker.js` via `public/` (or
  `angular.json` `assets`) and register inside an
  `isPlatformBrowser(platformId)` guard (e.g., `provideAppInitializer` or root
  `AppComponent`).

## 2. Client Cookie Sync via `onIdTokenChanged` (Alternative)

If you want to avoid managing a Service Worker, subscribe to `onIdTokenChanged`
in client code and sync the fresh **Firebase Auth ID token** into a cookie that
the browser sends automatically on every SSR request:

```typescript
import { getAuth, onIdTokenChanged } from "firebase/auth";
import { app } from "./firebaseClient";

export function syncAuthTokenCookie() {
  const auth = getAuth(app);
  return onIdTokenChanged(auth, async (user) => {
    if (user) {
      const idToken = await user.getIdToken();
      document.cookie = `__session=${encodeURIComponent(idToken)}; Path=/; SameSite=Lax; Secure`;
    } else {
      document.cookie = "__session=; Path=/; Max-Age=0; SameSite=Lax; Secure";
    }
  });
}
```

Key trade-offs to account for when using cookie sync:

- **No `HttpOnly` protection**: Cookies written with `document.cookie` are
  readable by client-side JavaScript and vulnerable to XSS. Moving tokens into
  `HttpOnly` cookies reduces this exposure but requires server middleware to
  proxy Firebase Auth token exchanges, verify tokens, and handle refresh cycles.
- **1-hour token expiration**: Firebase Auth ID tokens expire after 1 hour. If a
  user returns after >1 hour, the first SSR request carries an expired cookie
  until client JS boots, refreshes the ID token, and updates the cookie (trigger
  a soft refresh if the SSR payload needs authenticated data immediately).
- **CSRF protection**: Because browsers attach cookies automatically, enforce
  `SameSite=Lax` or `Strict` and validate CSRF `Origin`/tokens on state-mutating
  endpoints (such as React Router `action`s or Next.js `POST` Route Handlers).
- **Do not use Admin session cookies**: Keep the raw client Firebase Auth ID
  token in the cookie—do not exchange it with
  `adminAuth.createSessionCookie(...)` if passing the value into
  `initializeServerApp({ authIdToken })`.
