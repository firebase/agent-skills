# React Router (Framework Mode) Firebase SSR Reference

When building with React Router in Framework Mode (the successor to Remix v2,
distinct from the non-React Remix 3), use `loader` and `action` functions with
`initializeServerApp` to isolate Firebase per request and pass serializable data
to route components.

## Client-Side Auth and Hybrid Loading with `clientLoader`

Prefer keeping authentication on the client when initial SSR HTML does not need
user-specific data. On auth-gated routes, export a `clientLoader` that awaits
`auth.authStateReady()` and pair it with `HydrateFallback` to prevent a flash of
unauthenticated UI without Service Worker or cookie token transport:

```tsx
// app/routes/dashboard.tsx
import { redirect } from "react-router";
import type { Route } from "./+types/dashboard";
import { getAuth } from "firebase/auth";
import { app } from "~/firebaseClient";

export async function clientLoader() {
  const auth = getAuth(app);
  await auth.authStateReady();

  const user = auth.currentUser;
  if (!user) {
    throw redirect("/login");
  }

  return { user };
}

export function HydrateFallback() {
  return <p>Loading...</p>;
}

export default function Dashboard({ loaderData }: Route.ComponentProps) {
  return <h1>Welcome, {loaderData.user.displayName ?? "friend"}</h1>;
}
```

On public routes, you can also pair a server `loader` (for initial SSR HTML and
CDN caching) with a `clientLoader` so follow-up client navigations query
Firebase directly from the browser instead of hitting the SSR server.

## 1. Initializing the Server App

Extract the user's Firebase Auth ID token and optional App Check token from the
`request` argument injected by React Router, bind `releaseOnDeref: request`, and
call `getAuth(app)` plus `await auth.authStateReady()`. Place this helper in a
`.server.ts` file so React Router keeps server-only code out of client bundles.

> [!NOTE] Browsers do not attach `Authorization` or `x-firebase-appcheck`
> headers on standard document requests unless a **Service Worker** intercepts
> fetches and adds fresh tokens—serve `/auth-service-worker.js` from `public/`
> and register it inside `useEffect` in `app/root.tsx`. See
> [token-transport.md](token-transport.md) for the complete Service Worker
> registration, interceptor, and `onIdTokenChanged` cookie alternative (parsing
> from the `Cookie` header with `SameSite=Lax`/`Strict` and CSRF validation on
> mutations—never pass Firebase Admin session cookies into `authIdToken`).

```ts
// app/firebase.server.ts
import { initializeServerApp } from "firebase/app";
import { getAuth } from "firebase/auth";
import { getFirestore } from "firebase/firestore";

export async function setupFirebaseSSR(request: Request) {
  const firebaseConfig = {
    apiKey: "...",
    authDomain: "...",
    projectId: "...",
    // ...
  };

  const authHeader = request.headers.get("Authorization");
  const authIdToken = authHeader?.match(/^Bearer\s+(.+)$/i)?.[1];
  const appCheckToken = request.headers.get("x-firebase-appcheck") ?? undefined;

  const app = initializeServerApp(firebaseConfig, {
    authIdToken,
    appCheckToken,
    releaseOnDeref: request,
  });

  // Always initialize Auth and await authStateReady() before reading
  // auth.currentUser or calling authenticated Firebase services
  const auth = getAuth(app);
  await auth.authStateReady();

  return {
    app,
    auth,
    db: getFirestore(app),
  };
}
```

## 2. Firestore Serialization

React Router's Single Fetch serialization handles standard JavaScript types, not
Firestore class instances (`DocumentSnapshot`, `QuerySnapshot`, `Timestamp`,
`GeoPoint`, `DocumentReference`). Return `snapshot.toJSON()` from the `loader`
and restore it in the route component with `documentSnapshotFromJSON` or
`querySnapshotFromJSON` (`firebase@11.10.0+`). For static reads without snapshot
methods or live updates, return plain primitives to keep payloads smaller.

Keep `~/firebaseClient` as a regular module (not `.client.ts`), since
`.client.ts` exports evaluate to `undefined` on the server and break SSR
deserialization. Guard `initializeApp` with
`getApps().length ? getApp() : initializeApp(...)`, keep browser-only APIs
(`initializeAppCheck`, `getAnalytics`, persistent cache) behind
`typeof window !== "undefined"`, and use `~/firebaseClient` only for stateless
deserialization and client listeners, never for server reads or writes.

```tsx
// app/routes/post.tsx
import type { Route } from "./+types/post";
import {
  doc,
  documentSnapshotFromJSON,
  getDoc,
  getFirestore,
} from "firebase/firestore";
import { setupFirebaseSSR } from "~/firebase.server";
import { app } from "~/firebaseClient";

export async function loader({ request }: Route.LoaderArgs) {
  const { db } = await setupFirebaseSSR(request);
  const docSnap = await getDoc(doc(db, "posts", "some_id"));

  if (!docSnap.exists()) throw new Response("Not Found", { status: 404 });

  return { serializedDoc: docSnap.toJSON() };
}

export default function PostRoute({ loaderData }: Route.ComponentProps) {
  const clientDb = getFirestore(app);
  const docSnap = documentSnapshotFromJSON(clientDb, loaderData.serializedDoc);
  const data = docSnap.data();

  return (
    <article>
      <h1>{data?.title}</h1>
      {data?.createdAt && (
        <p>
          Created on:{" "}
          {data.createdAt
            .toDate()
            .toLocaleDateString("en-US", { timeZone: "UTC" })}
        </p>
      )}
    </article>
  );
}
```

## 3. Firebase SQL Connect Serialization

Firebase SQL Connect (formerly known as Firebase Data Connect) returns plain
JSON primitives over GraphQL, so timestamps and nested objects require no manual
conversion. Always pass a `DataConnect` instance bound to the request-scoped
`FirebaseServerApp`.

```tsx
// app/routes/menu.tsx
import type { Route } from "./+types/menu";
import { getDataConnect } from "firebase/data-connect";
import { connectorConfig, listAllMenuItems } from "@dataconnect/generated";
import { setupFirebaseSSR } from "~/firebase.server";

export async function loader({ request }: Route.LoaderArgs) {
  const { app } = await setupFirebaseSSR(request);
  const dc = getDataConnect(app, connectorConfig);
  const response = await listAllMenuItems(dc);

  // SQL Connect responses are inherently serializable!
  return { menuItems: response.data.menuItems };
}

export default function MenuRoute({ loaderData }: Route.ComponentProps) {
  const { menuItems } = loaderData;

  return (
    <ul>
      {menuItems.map((item) => (
        <li key={item.id}>{item.name}</li>
      ))}
    </ul>
  );
}
```

## 4. Realtime Database (RTDB)

Realtime Database snapshots are natively JSON-serializable and can be returned
directly from React Router loaders.

```tsx
// app/routes/leaderboard.tsx
import type { Route } from "./+types/leaderboard";
import { getDatabase, ref, get } from "firebase/database";
import { setupFirebaseSSR } from "~/firebase.server";

export async function loader({ request }: Route.LoaderArgs) {
  const { app } = await setupFirebaseSSR(request);
  const db = getDatabase(app);

  const snapshot = await get(ref(db, "leaderboard"));
  const data = snapshot.val(); // Fully serializable JSON

  return { leaderboardData: data };
}

export default function RealtimeDataRoute({
  loaderData,
}: Route.ComponentProps) {
  return <pre>{JSON.stringify(loaderData.leaderboardData, null, 2)}</pre>;
}
```

## 5. Cloud Storage for Firebase

Retrieve signed download URLs for Storage objects inside a `loader` using the
request-isolated `FirebaseServerApp`.

```tsx
// app/routes/avatar.tsx
import type { Route } from "./+types/avatar";
import { getStorage, ref, getDownloadURL } from "firebase/storage";
import { setupFirebaseSSR } from "~/firebase.server";

export async function loader({ request }: Route.LoaderArgs) {
  const { app } = await setupFirebaseSSR(request);
  const storage = getStorage(app);

  const fileRef = ref(storage, "users/me/avatar.png");
  const url = await getDownloadURL(fileRef);

  return { avatarUrl: url };
}

export default function StorageRoute({ loaderData }: Route.ComponentProps) {
  return <img src={loaderData.avatarUrl} alt="User Avatar" />;
}
```

## 6. Cloud Functions

Invoke Firebase HTTP Callable functions on the server during an `action` (for
mutations) or `loader` (for read-only operations).

Calling a callable from the server loses native App Check context: the server
cannot run browser attestation or mint limited-use tokens. Invoke App
Check-enforced callables from the client when possible (mandatory for
replay-protected callables using `consumeAppCheckToken: true`), or forward a
standard `appCheckToken` to `initializeServerApp`.

```tsx
// app/routes/subscribe.tsx
import type { Route } from "./+types/subscribe";
import { getFunctions, httpsCallable } from "firebase/functions";
import { setupFirebaseSSR } from "~/firebase.server";

export async function action({ request }: Route.ActionArgs) {
  const { app } = await setupFirebaseSSR(request);
  const functions = getFunctions(app);

  const formData = await request.formData();
  const plan = String(formData.get("plan") ?? "");

  const createSubscription = httpsCallable<
    { plan: string },
    { id: string; status: string }
  >(functions, "createSubscription");
  const result = await createSubscription({ plan });

  return { subscriptionResult: result.data };
}
```

## 7. Resuming Server Context in the Client

To avoid client-side layout shifts and redundant network requests, pass plain
serialized state through `loaderData` and resume listeners on the client.

### Firebase Auth Hydration

Extract a plain serializable user object in the root `loader` after
`await auth.authStateReady()`, and type the client state with
`SerializableUser | null` so `loaderData` matches cleanly under strict
TypeScript.

```tsx
// app/root.tsx
import { useEffect, useState } from "react";
import { Links, Meta, Outlet, Scripts, ScrollRestoration } from "react-router";
import type { Route } from "./+types/root";
import { getAuth, onAuthStateChanged, type User } from "firebase/auth";
import { setupFirebaseSSR } from "~/firebase.server";
import { app } from "~/firebaseClient"; // standard initializeApp setup

type SerializableUser = Pick<
  User,
  "uid" | "email" | "displayName" | "photoURL"
>;

function toSerializableUser(user: User | null): SerializableUser | null {
  if (!user) return null;
  return {
    uid: user.uid,
    email: user.email,
    displayName: user.displayName,
    photoURL: user.photoURL,
  };
}

export async function loader({ request }: Route.LoaderArgs) {
  const { auth } = await setupFirebaseSSR(request);
  return { initialUser: toSerializableUser(auth.currentUser) };
}

export function Layout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <head>
        <meta charSet="utf-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1" />
        <Meta />
        <Links />
      </head>
      <body>
        {children}
        <ScrollRestoration />
        <Scripts />
      </body>
    </html>
  );
}

export default function App({ loaderData }: Route.ComponentProps) {
  const [user, setUser] = useState<SerializableUser | null>(
    loaderData.initialUser
  );

  useEffect(() => {
    const auth = getAuth(app);
    return onAuthStateChanged(auth, (firebaseUser) => {
      setUser(toSerializableUser(firebaseUser));
    });
  }, []);

  return (
    <AuthContext.Provider value={user}>
      <Outlet />
    </AuthContext.Provider>
  );
}
```

### Firestore `onSnapshotResume`

Available in **Firebase JS SDK `v11.10.0+`**. Return `snapshot.toJSON()` from
your `loader`, restore initial render state synchronously with
`querySnapshotFromJSON` (or `documentSnapshotFromJSON`), and call
`onSnapshotResume` to receive live updates without re-fetching the initial
snapshot.

```tsx
// app/routes/posts.tsx
import { useEffect, useState } from "react";
import type { Route } from "./+types/posts";
import {
  getFirestore,
  collection,
  getDocs,
  query,
  querySnapshotFromJSON,
  onSnapshotResume,
  type QuerySnapshot,
} from "firebase/firestore";
import { setupFirebaseSSR } from "~/firebase.server";
import { app } from "~/firebaseClient";

export async function loader({ request }: Route.LoaderArgs) {
  const { db } = await setupFirebaseSSR(request);

  const q = query(collection(db, "posts"));
  const snapshot = await getDocs(q);

  return { serializedSnapshot: snapshot.toJSON() };
}

export default function PostsRoute({ loaderData }: Route.ComponentProps) {
  const { serializedSnapshot } = loaderData;
  const clientDb = getFirestore(app);
  const [snapshot, setSnapshot] = useState<QuerySnapshot>(() =>
    querySnapshotFromJSON(clientDb, serializedSnapshot)
  );

  useEffect(() => {
    // Resume the listener from the server's snapshot state seamlessly
    return onSnapshotResume(
      clientDb,
      serializedSnapshot,
      (nextSnapshot: QuerySnapshot) => setSnapshot(nextSnapshot),
      (err) => console.error("Firestore resume error:", err)
    );
  }, [clientDb, serializedSnapshot]);

  return (
    <div>
      {snapshot.docs.map((doc) => (
        <div key={doc.id}>{doc.data().title}</div>
      ))}
    </div>
  );
}
```

### Firebase SQL Connect `subscribe` Resumption

Pass a request-scoped `DataConnect` instance inside the `loader`, serialize with
`result.toJSON()`, seed initial state from `serializedQuery.data`, and ensure
the client default app is initialized before calling
`subscribe(serializedQuery, { onNext, onErr })`.

```tsx
// app/routes/movies.tsx
import { useEffect, useState } from "react";
import type { Route } from "./+types/movies";
import { getDataConnect, subscribe } from "firebase/data-connect";
import { connectorConfig, listMovies } from "@dataconnect/generated";
import { setupFirebaseSSR } from "~/firebase.server";
import "~/firebaseClient"; // Initializes the default client FirebaseApp required by subscribe()

export async function loader({ request }: Route.LoaderArgs) {
  const { app } = await setupFirebaseSSR(request);
  const dc = getDataConnect(app, connectorConfig);
  const result = await listMovies(dc, { genre: "sci-fi" });

  return { serializedQuery: result.toJSON() };
}

export default function MoviesRoute({ loaderData }: Route.ComponentProps) {
  const { serializedQuery } = loaderData;

  // Use the extracted raw data as initial state for zero layout shift
  const [movies, setMovies] = useState(serializedQuery.data.movies);

  useEffect(() => {
    const unsubscribe = subscribe(serializedQuery, {
      onNext: (res) => setMovies(res.data.movies),
      onErr: (err) => console.error("SQL Connect subscribe error:", err),
    });

    return unsubscribe;
  }, [serializedQuery]);

  return (
    <div>
      {movies.map((m) => (
        <div key={m.id}>{m.title}</div>
      ))}
    </div>
  );
}
```
