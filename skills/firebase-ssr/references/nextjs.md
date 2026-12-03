# Next.js (App Router) Firebase SSR Reference

When building with Next.js App Router, use React Server Components (RSCs) and
Server Actions alongside `initializeServerApp` to isolate requests and pass
serializable data to Client Components.

## Cache Components

If the user is using Next.js v16+, setting `cacheComponents: false` in
`next.config.ts` is recommended for authenticated Firebase SSR routes. With
`cacheComponents: true`, Next.js prerenders routes into a shared static HTML
shell by default, which causes two common failure modes:

- Uncached Server Components that read `await headers()`, `await cookies()`, or
  per-request Firebase state fail static shell prerendering unless wrapped in a
  `<Suspense>` boundary.
- Calling `setupFirebaseSSR()` inside a shared `"use cache"` scope caches one
  user's authenticated data (or `serializedSnapshot` / `SerializedRef` payloads)
  and leaks it across subsequent users' requests.

If your app keeps `cacheComponents: true`, always wrap user-scoped Firebase
Server Components in `<Suspense>`, never call `setupFirebaseSSR()`, `headers()`,
or `cookies()` inside a shared `"use cache"` boundary, and restrict shared
`"use cache"` functions to public, unauthenticated queries (or use
`"use cache: private"` when user-specific caching is intentional).

## 1. Initializing the Server App

Use Next.js `headers()` (or `cookies()`) to extract the user's Firebase Auth ID
token and optional App Check token per request, call `getAuth(app)` and
`await auth.authStateReady()`, and bind `releaseOnDeref` to the request headers
object.

> [!NOTE] Browsers do not send `Authorization` or `x-firebase-appcheck` headers
> on standard page navigations unless a **Service Worker** intercepts fetches
> and appends fresh tokens—register `/auth-service-worker.js` from `public/` in
> a `"use client"` `useEffect` (e.g., `ClientAuthProvider`). See
> [token-transport.md](token-transport.md) for the complete Service Worker
> registration, interceptor, and `onIdTokenChanged` cookie alternative (using
> `await cookies()` with `SameSite=Lax`/`Strict` and CSRF validation on
> mutations—never pass Firebase Admin session cookies into `authIdToken`).

```tsx
import { initializeServerApp } from "firebase/app";
import { getAuth } from "firebase/auth";
import { getFirestore } from "firebase/firestore";
import { headers } from "next/headers";

export async function setupFirebaseSSR() {
  const firebaseConfig = {
    apiKey: "...",
    authDomain: "...",
    projectId: "...",
    // ...
  };

  const reqHeaders = await headers();
  const authHeader = reqHeaders.get("authorization");
  const authIdToken = authHeader?.match(/^Bearer\s+(.+)$/i)?.[1];
  const appCheckToken = reqHeaders.get("x-firebase-appcheck") ?? undefined;

  const app = initializeServerApp(firebaseConfig, {
    authIdToken,
    appCheckToken,
    releaseOnDeref: reqHeaders,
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

When passing Firestore data from Server Components to Client Components
(`"use client"`), props must be plain JSON. Raw `DocumentSnapshot`,
`QuerySnapshot`, `Timestamp`, `GeoPoint`, and `DocumentReference` instances fail
RSC serialization.

Call `snapshot.toJSON()` on the server and restore the snapshot on the client
with `documentSnapshotFromJSON` or `querySnapshotFromJSON`
(`firebase@11.10.0+`). For static reads without snapshot methods or live
updates, render directly in a Server Component or map fields to plain primitives
to keep the payload smaller.

Because `"use client"` components also pre-render on the server, guard
`firebaseClient` with `getApps().length ? getApp() : initializeApp(...)`, keep
browser-only APIs (`initializeAppCheck`, `getAnalytics`, persistent cache)
behind `typeof window !== "undefined"`, and use `firebaseClient` only for
stateless deserialization and client listeners, never for server reads or
writes.

```tsx
// app/page.tsx (Server Component)
import { doc, getDoc } from "firebase/firestore";
import ClientComponent from "./ClientComponent";

export default async function Page() {
  const { db } = await setupFirebaseSSR();
  const docSnap = await getDoc(doc(db, "users", "123"));

  if (!docSnap.exists()) return null;

  return <ClientComponent serializedDoc={docSnap.toJSON()} />;
}
```

```tsx
// app/ClientComponent.tsx (Client Component)
"use client";
import { documentSnapshotFromJSON, getFirestore } from "firebase/firestore";
import { app } from "./firebaseClient";

const db = getFirestore(app);

export default function ClientComponent({
  serializedDoc,
}: {
  serializedDoc: object;
}) {
  const docSnap = documentSnapshotFromJSON(db, serializedDoc);
  const data = docSnap.data();

  return <p>{data?.name}</p>;
}
```

## 3. Firebase SQL Connect Serialization

Firebase SQL Connect (formerly known as Firebase Data Connect) returns plain
JSON primitives over GraphQL, so responses require no manual field mapping.
Always pass a `DataConnect` instance bound to the request-scoped
`FirebaseServerApp`.

```tsx
// app/menu/page.tsx (Server Component)
import { getDataConnect } from "firebase/data-connect";
import { connectorConfig, listAllMenuItems } from "@dataconnect/generated";
import { MenuList } from "./client-components/MenuList";

export default async function MenuPage() {
  const { app } = await setupFirebaseSSR();
  const dc = getDataConnect(app, connectorConfig);
  const response = await listAllMenuItems(dc);

  // 'response.data.menuItems' is already primitive JSON!
  return (
    <main>
      <h1>Menu</h1>
      <MenuList items={response.data.menuItems} />
    </main>
  );
}
```

## 4. Realtime Database (RTDB)

Realtime Database snapshots are natively JSON-serializable, making them
straightforward to pass to Client Components without type mapping.

```tsx
// app/rtdb/page.tsx (Server Component)
import { getDatabase, ref, get } from "firebase/database";
import ClientComponent from "./ClientComponent";

export default async function RealtimeDataPage() {
  const { app } = await setupFirebaseSSR();
  const db = getDatabase(app);

  const snapshot = await get(ref(db, "leaderboard"));
  const data = snapshot.val(); // Fully serializable JSON

  return <ClientComponent leaderboardData={data} />;
}
```

## 5. Cloud Storage for Firebase

Retrieve signed download URLs for Storage objects on the server using the
request-isolated `FirebaseServerApp`.

```tsx
// app/storage/page.tsx (Server Component)
import { getStorage, ref, getDownloadURL } from "firebase/storage";
import Image from "next/image";

export default async function StorageImagePage() {
  const { app } = await setupFirebaseSSR();
  const storage = getStorage(app);

  const fileRef = ref(storage, "users/me/avatar.png");
  const url = await getDownloadURL(fileRef);

  return <Image src={url} alt="User Avatar" width={100} height={100} />;
}
```

## 6. Cloud Functions

Invoke state-mutating Firebase HTTP Callable functions from **Server Actions**
(`"use server"`) or `POST` Route Handlers rather than `GET` Server Component
renders (which Next.js `<Link>` prefetching can trigger unexpectedly). Read-only
callables can run in Server Components.

Calling a callable from the server loses native App Check context: the server
cannot run browser attestation or mint limited-use tokens. Invoke App
Check-enforced callables from the client when possible (mandatory for
replay-protected callables using `consumeAppCheckToken: true`), or forward a
standard `appCheckToken` to `initializeServerApp`.

```tsx
// app/actions/subscription.ts
"use server";
import { getFunctions, httpsCallable } from "firebase/functions";

export async function checkoutTier(plan: string) {
  const { app } = await setupFirebaseSSR();
  const functions = getFunctions(app);

  const createSubscription = httpsCallable<
    { plan: string },
    { id: string; status: string }
  >(functions, "createSubscription");
  const result = await createSubscription({ plan });

  return result.data;
}
```

## 7. Resuming Server Context in the Client

To avoid client-side layout shifts and redundant network requests, pass plain
serialized state to Client Components and resume listeners on the client.

### Firebase Auth Hydration

Extract a plain serializable user object on the server after
`await auth.authStateReady()`—never pass the `firebase/auth` `User` class
instance as an RSC prop, because RSC serialization rejects class instances with
methods.

```tsx
// app/authTypes.ts
import type { User } from "firebase/auth";

export type SerializableUser = Pick<
  User,
  "uid" | "email" | "displayName" | "photoURL"
>;

export function toSerializableUser(
  user: User | null
): SerializableUser | null {
  if (!user) return null;
  return {
    uid: user.uid,
    email: user.email,
    displayName: user.displayName,
    photoURL: user.photoURL,
  };
}
```

```tsx
// app/layout.tsx (Server Component)
import { ClientAuthProvider } from "./ClientAuthProvider";
import { toSerializableUser } from "./authTypes";

export default async function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  const { auth } = await setupFirebaseSSR();
  const initialUser = toSerializableUser(auth.currentUser);

  return (
    <html lang="en">
      <body>
        <ClientAuthProvider initialUser={initialUser}>
          {children}
        </ClientAuthProvider>
      </body>
    </html>
  );
}
```

```tsx
// app/ClientAuthProvider.tsx (Client Component)
"use client";
import { useEffect, useState } from "react";
import { getAuth, onAuthStateChanged } from "firebase/auth";
import { app } from "./firebaseClient"; // standard initializeApp setup
import { type SerializableUser, toSerializableUser } from "./authTypes";

export function ClientAuthProvider({
  initialUser,
  children,
}: {
  initialUser: SerializableUser | null;
  children: React.ReactNode;
}) {
  const [user, setUser] = useState<SerializableUser | null>(initialUser);

  useEffect(() => {
    const auth = getAuth(app);
    return onAuthStateChanged(auth, (firebaseUser) => {
      setUser(toSerializableUser(firebaseUser));
    });
  }, []);

  return <AuthContext.Provider value={user}>{children}</AuthContext.Provider>;
}
```

### Firestore `onSnapshotResume`

Available in **Firebase JS SDK `v11.10.0+`**. Pass `snapshot.toJSON()` from the
Server Component, restore initial render state synchronously with
`querySnapshotFromJSON` (or `documentSnapshotFromJSON`), and call
`onSnapshotResume` to receive live updates without re-fetching the initial
snapshot.

```tsx
// app/posts/page.tsx (Server Component)
import { getFirestore, collection, getDocs, query } from "firebase/firestore";
import PostList from "./PostList";

export default async function Page() {
  const { app } = await setupFirebaseSSR();
  const db = getFirestore(app);

  const q = query(collection(db, "posts"));
  const snapshot = await getDocs(q);

  return <PostList serializedSnapshot={snapshot.toJSON()} />;
}
```

```tsx
// app/posts/PostList.tsx (Client Component)
"use client";
import { useEffect, useState } from "react";
import {
  getFirestore,
  onSnapshotResume,
  querySnapshotFromJSON,
  type QuerySnapshot,
} from "firebase/firestore";
import { app } from "./firebaseClient";

const db = getFirestore(app);

export default function PostList({
  serializedSnapshot,
}: {
  serializedSnapshot: object;
}) {
  const [snapshot, setSnapshot] = useState<QuerySnapshot>(() =>
    querySnapshotFromJSON(db, serializedSnapshot)
  );

  useEffect(() => {
    // Resume the listener from the server's snapshot state seamlessly
    return onSnapshotResume(
      db,
      serializedSnapshot,
      (nextSnapshot: QuerySnapshot) => setSnapshot(nextSnapshot),
      (err) => console.error("Firestore resume error:", err)
    );
  }, [serializedSnapshot]);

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

Pass a request-scoped `DataConnect` instance on the server, serialize the result
with `.toJSON()`, seed initial state from `serializedQuery.data`, and ensure the
client default app is initialized before calling
`subscribe(serializedQuery, { onNext, onErr })`.

```tsx
// app/movies/page.tsx (Server Component)
import { getDataConnect } from "firebase/data-connect";
import { connectorConfig, listMovies } from "@dataconnect/generated";
import MoviesList from "./MoviesList";

export default async function MoviesPage() {
  const { app } = await setupFirebaseSSR();
  const dc = getDataConnect(app, connectorConfig);
  const result = await listMovies(dc, { genre: "sci-fi" });

  return <MoviesList serializedQuery={result.toJSON()} />;
}
```

```tsx
// app/movies/MoviesList.tsx (Client Component)
"use client";
import { useEffect, useState } from "react";
import { subscribe, type SerializedRef } from "firebase/data-connect";
import type { ListMoviesData, ListMoviesVariables } from "@dataconnect/generated";
import "./firebaseClient"; // Initializes the default client FirebaseApp required by subscribe()

export default function MoviesList({
  serializedQuery,
}: {
  serializedQuery: SerializedRef<ListMoviesData, ListMoviesVariables>;
}) {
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
