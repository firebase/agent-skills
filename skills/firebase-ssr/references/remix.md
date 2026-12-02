# Remix Firebase SSR Reference

When building with Remix, use `loader` and `action` functions alongside
`initializeServerApp` to isolate Firebase per request and pass serializable
state to Route Components.

## 1. Initializing the Server App

Extract the user's Firebase Auth ID token and optional App Check token from the
`request` argument injected by Remix, bind `releaseOnDeref: request`, and call
`getAuth(app)` plus `await auth.authStateReady()`.

> [!NOTE] Browsers do not attach `Authorization` or `x-firebase-appcheck`
> headers on standard document requests unless a **Service Worker** intercepts
> fetches and adds fresh tokens—serve `/auth-service-worker.js` from `public/`
> and register it in `app/root.tsx` inside `useEffect`:
> `navigator.serviceWorker?.register("/auth-service-worker.js")`. See
> [token-transport.md](token-transport.md) for the complete Service Worker
> interceptor and the `onIdTokenChanged` cookie alternative (parsing from the
> `Cookie` header with `SameSite=Lax`/`Strict` and CSRF validation on
> mutations—never pass Firebase Admin session cookies into `authIdToken`).

```tsx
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

When using `json()` loader responses to pass Firestore data to Remix Route
Components, convert non-serializable types like `Timestamp` and `GeoPoint` into
JSON primitives.

```tsx
import { json, type LoaderFunctionArgs } from "@remix-run/node";
import { doc, getDoc } from "firebase/firestore";
import { useLoaderData } from "@remix-run/react";

export async function loader({ request }: LoaderFunctionArgs) {
  const { db } = await setupFirebaseSSR(request);
  const docSnap = await getDoc(doc(db, "posts", "some_id"));
  const data = docSnap.data();

  if (!data) throw new Response("Not Found", { status: 404 });

  // Map non-serializable fields to primitives
  const post = {
    id: docSnap.id,
    title: data.title as string,
    createdAt: data.createdAt?.toDate().toISOString() ?? null,
    updatedAt: data.updatedAt?.toDate().toISOString() ?? null,
  };

  return json({ post });
}

export default function PostRoute() {
  const { post } = useLoaderData<typeof loader>();

  return (
    <article>
      <h1>{post.title}</h1>
      {post.createdAt && (
        <p>Created on: {new Date(post.createdAt).toLocaleDateString()}</p>
      )}
    </article>
  );
}
```

## 3. Firebase SQL Connect Serialization

Firebase SQL Connect (aka Firebase Data Connect) returns plain JSON primitives
over GraphQL, so `timestamps` and nested objects require no manual conversion.
Always pass a `DataConnect` instance bound to the request-scoped
`FirebaseServerApp`.

```tsx
import { json, type LoaderFunctionArgs } from "@remix-run/node";
import { useLoaderData } from "@remix-run/react";
import { getDataConnect } from "firebase/data-connect";
import { connectorConfig, listAllMenuItems } from "@dataconnect/generated";

export async function loader({ request }: LoaderFunctionArgs) {
  const { app } = await setupFirebaseSSR(request);
  const dc = getDataConnect(app, connectorConfig);
  const response = await listAllMenuItems(dc);

  // SQL Connect responses are inherently serializable!
  return json({ menuItems: response.data.menuItems });
}

export default function MenuRoute() {
  const { menuItems } = useLoaderData<typeof loader>();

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
directly from Remix `json()` loaders.

```tsx
import { json, type LoaderFunctionArgs } from "@remix-run/node";
import { getDatabase, ref, get } from "firebase/database";
import { useLoaderData } from "@remix-run/react";

export async function loader({ request }: LoaderFunctionArgs) {
  const { app } = await setupFirebaseSSR(request);
  const db = getDatabase(app);

  const snapshot = await get(ref(db, "leaderboard"));
  const data = snapshot.val(); // Fully serializable JSON

  return json({ leaderboardData: data });
}

export default function RealtimeDataRoute() {
  const { leaderboardData } = useLoaderData<typeof loader>();

  return <pre>{JSON.stringify(leaderboardData, null, 2)}</pre>;
}
```

## 5. Cloud Storage for Firebase

Retrieve signed download URLs for Storage objects inside a `loader` using the
request-isolated `FirebaseServerApp`.

```tsx
import { json, type LoaderFunctionArgs } from "@remix-run/node";
import { getStorage, ref, getDownloadURL } from "firebase/storage";
import { useLoaderData } from "@remix-run/react";

export async function loader({ request }: LoaderFunctionArgs) {
  const { app } = await setupFirebaseSSR(request);
  const storage = getStorage(app);

  const fileRef = ref(storage, "users/me/avatar.png");
  const url = await getDownloadURL(fileRef);

  return json({ avatarUrl: url });
}

export default function StorageRoute() {
  const { avatarUrl } = useLoaderData<typeof loader>();

  return <img src={avatarUrl} alt="User Avatar" />;
}
```

## 6. Cloud Functions

Invoke Firebase HTTP Callable functions on the server during an `action` (for
mutations) or `loader` (for read-only operations).

```tsx
import { json, type ActionFunctionArgs } from "@remix-run/node";
import { getFunctions, httpsCallable } from "firebase/functions";

export async function action({ request }: ActionFunctionArgs) {
  const { app } = await setupFirebaseSSR(request);
  const functions = getFunctions(app);

  const formData = await request.formData();
  const plan = String(formData.get("plan") ?? "");

  const createSubscription = httpsCallable(functions, "createSubscription");
  const result = await createSubscription({ plan });

  return json({ subscriptionResult: result.data });
}
```

## 7. Resuming Server Context in the Client

To avoid client-side layout shifts and redundant network requests, pass plain
serialized state through `useLoaderData` and resume listeners on the client.

### Firebase Auth Hydration

Extract a plain serializable user object in the root `loader` after
`await auth.authStateReady()`, and type the client state with
`SerializableUser | null` so `useLoaderData<typeof loader>()` matches cleanly
under strict TypeScript.

```tsx
import { useEffect, useState } from "react";
import { json, type LoaderFunctionArgs } from "@remix-run/node";
import { Outlet, useLoaderData } from "@remix-run/react";
import { getAuth, onAuthStateChanged, type User } from "firebase/auth";
import { app } from "~/firebaseClient"; // standard initializeApp setup

type SerializableUser = Pick<User, "uid" | "email" | "displayName" | "photoURL">;

function toSerializableUser(user: User | null): SerializableUser | null {
  if (!user) return null;
  return {
    uid: user.uid,
    email: user.email,
    displayName: user.displayName,
    photoURL: user.photoURL,
  };
}

export async function loader({ request }: LoaderFunctionArgs) {
  const { auth } = await setupFirebaseSSR(request);
  return json({ initialUser: toSerializableUser(auth.currentUser) });
}

export default function Root() {
  const { initialUser } = useLoaderData<typeof loader>();
  const [user, setUser] = useState<SerializableUser | null>(initialUser);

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

Available in **Firebase JS SDK `v11.10.0+`**. Return both plain `initialPosts`
(so SSR renders populated HTML immediately) and `snapshot.toJSON()` from your
`loader` so the client resumes real-time updates without re-fetching.

```tsx
import { json, type LoaderFunctionArgs } from "@remix-run/node";
import { useLoaderData } from "@remix-run/react";
import {
  getFirestore,
  collection,
  getDocs,
  query,
  onSnapshotResume,
} from "firebase/firestore";
import { useEffect, useState } from "react";
import { app } from "~/firebaseClient";

interface Post {
  id: string;
  title: string;
}

export async function loader({ request }: LoaderFunctionArgs) {
  const { app } = await setupFirebaseSSR(request);
  const db = getFirestore(app);

  const q = query(collection(db, "posts"));
  const snapshot = await getDocs(q);
  const initialPosts: Post[] = snapshot.docs.map((doc) => ({
    id: doc.id,
    title: doc.data().title as string,
  }));

  return json({
    initialPosts,
    serializedSnapshot: snapshot.toJSON(),
  });
}

export default function PostRoute() {
  const { initialPosts, serializedSnapshot } = useLoaderData<typeof loader>();
  const [docs, setDocs] = useState<Post[]>(initialPosts);

  useEffect(() => {
    const db = getFirestore(app);

    // Resume the listener from the server's snapshot state seamlessly
    const unsubscribe = onSnapshotResume(
      db,
      serializedSnapshot,
      (snapshot) => {
        setDocs(
          snapshot.docs.map((doc) => ({
            id: doc.id,
            title: doc.data().title as string,
          }))
        );
      },
      (err) => console.error("Firestore resume error:", err)
    );

    return unsubscribe;
  }, [serializedSnapshot]);

  return (
    <div>
      {docs.map((d) => (
        <div key={d.id}>{d.title}</div>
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
import { json, type LoaderFunctionArgs } from "@remix-run/node";
import { useLoaderData } from "@remix-run/react";
import { useEffect, useState } from "react";
import {
  getDataConnect,
  subscribe,
  type SerializedRef,
} from "firebase/data-connect";
import {
  connectorConfig,
  listMovies,
  type ListMoviesData,
  type ListMoviesVariables,
} from "@dataconnect/generated";
import "~/firebaseClient"; // Initializes the default client FirebaseApp required by subscribe()

export async function loader({ request }: LoaderFunctionArgs) {
  const { app } = await setupFirebaseSSR(request);
  const dc = getDataConnect(app, connectorConfig);
  const result = await listMovies(dc, { genre: "sci-fi" });

  return json({ serializedQuery: result.toJSON() });
}

export default function MoviesRoute() {
  const { serializedQuery } = useLoaderData<typeof loader>() as {
    serializedQuery: SerializedRef<ListMoviesData, ListMoviesVariables>;
  };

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
