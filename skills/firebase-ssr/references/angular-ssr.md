# Angular SSR Firebase Reference

When building with Angular SSR (`@angular/ssr` / Angular 19+), initialize a
per-request `FirebaseServerApp` using the `@angular/core` `REQUEST` token and
bridge state to the browser via `TransferState`.

## 1. Initializing the Server App

Inject `REQUEST` from `@angular/core` (`Request | null`, Web Standard Fetch
`Request`). Coerce `null` to `undefined` for `releaseOnDeref` so build-time
prerendering/SSG never passes `null` to `FinalizationRegistry.register`, and
call `getAuth(app)` plus `await auth.authStateReady()`.

> [!NOTE] Browsers do not attach `Authorization` or `x-firebase-appcheck`
> headers on standard page navigations unless a **Service Worker** intercepts
> fetches and appends fresh tokens—serve `/auth-service-worker.js` via `public/`
> (or `angular.json` `assets`) and register it inside an
> `isPlatformBrowser(platformId)` guard. See
> [token-transport.md](token-transport.md) for the complete Service Worker
> registration, interceptor, and `onIdTokenChanged` cookie alternative (parsing
> from the `Cookie` header with `SameSite=Lax`/`Strict` and CSRF validation on
> mutations—never pass Firebase Admin session cookies into `authIdToken`).

```typescript
import { Injectable, REQUEST, inject } from "@angular/core";
import { initializeServerApp } from "firebase/app";
import { getAuth } from "firebase/auth";
import { getFirestore } from "firebase/firestore";

@Injectable({ providedIn: "root" })
export class FirebaseSSRService {
  private request = inject(REQUEST, { optional: true });

  public async initializeApp() {
    const firebaseConfig = {
      apiKey: "...",
      authDomain: "...",
      projectId: "...",
      // ...
    };

    const authHeader = this.request?.headers.get("authorization");
    const authIdToken = authHeader?.match(/^Bearer\s+(.+)$/i)?.[1];
    const appCheckToken =
      this.request?.headers.get("x-firebase-appcheck") ?? undefined;

    const app = initializeServerApp(firebaseConfig, {
      authIdToken,
      appCheckToken,
      releaseOnDeref: this.request ?? undefined,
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
}
```

## 2. Firestore Serialization

When bridging Firestore data to the browser via Angular `TransferState`, raw
`DocumentSnapshot`, `QuerySnapshot`, `Timestamp`, `GeoPoint`, and
`DocumentReference` instances fail JSON serialization. Store `snapshot.toJSON()`
in `TransferState` on the server and restore it in the browser with
`documentSnapshotFromJSON` or `querySnapshotFromJSON` (`firebase@11.10.0+`). For
static reads without snapshot methods or live updates, map fields to plain
primitives to keep the transferred payload smaller. Use `isPlatformServer` from
`@angular/common` to branch between the request-scoped `FirebaseSSRService` and
the client `FirebaseApp`.

Because Angular services import `./firebase.client` during SSR, keep
browser-only APIs (`initializeAppCheck`, `getAnalytics`, persistent cache)
behind `typeof window !== "undefined"` (or `isPlatformBrowser(platformId)` in
`provideAppInitializer`), and use `clientApp` only in browser branches, never
for server reads or writes.

```typescript
// user.service.ts
import {
  Injectable,
  TransferState,
  makeStateKey,
  PLATFORM_ID,
  inject,
  signal,
} from "@angular/core";
import { isPlatformServer } from "@angular/common";
import {
  doc,
  documentSnapshotFromJSON,
  getDoc,
  getFirestore,
  type DocumentSnapshot,
} from "firebase/firestore";
import { app as clientApp } from "./firebase.client";
import { FirebaseSSRService } from "./firebase-ssr.service";

const USER_SNAP_KEY = makeStateKey<object | null>("user_snap_ssr");

@Injectable({ providedIn: "root" })
export class UserService {
  private transferState = inject(TransferState);
  private platformId = inject(PLATFORM_ID);
  private ssrContext = inject(FirebaseSSRService);

  // Rehydrate synchronously from TransferState when present in the browser
  readonly userSnap = signal<DocumentSnapshot | null>(
    this.restoreFromTransferState()
  );

  private restoreFromTransferState(): DocumentSnapshot | null {
    const serialized = this.transferState.get(USER_SNAP_KEY, null);
    if (!serialized) return null;
    this.transferState.remove(USER_SNAP_KEY);
    return documentSnapshotFromJSON(getFirestore(clientApp), serialized);
  }

  async fetchUser(userId: string) {
    if (isPlatformServer(this.platformId)) {
      const { db } = await this.ssrContext.initializeApp();
      const docSnap = await getDoc(doc(db, "users", userId));

      if (docSnap.exists()) {
        this.transferState.set(USER_SNAP_KEY, docSnap.toJSON());
        this.userSnap.set(docSnap);
      }
    } else if (this.userSnap()?.id !== userId) {
      // Client navigation fallback when not already in TransferState
      const docSnap = await getDoc(
        doc(getFirestore(clientApp), "users", userId)
      );
      this.userSnap.set(docSnap.exists() ? docSnap : null);
    }
  }
}
```

## 3. Firebase SQL Connect Serialization

Firebase SQL Connect (formerly known as Firebase Data Connect) returns plain
JSON primitives over GraphQL, so responses need no manual conversion before
entering Signals or `TransferState`. Branch on `isPlatformServer` so the server
uses a `DataConnect` instance bound to `FirebaseServerApp` and the browser uses
`clientApp`.

```typescript
import {
  Injectable,
  TransferState,
  makeStateKey,
  PLATFORM_ID,
  inject,
  signal,
} from "@angular/core";
import { isPlatformServer } from "@angular/common";
import { getDataConnect } from "firebase/data-connect";
import { connectorConfig, listAllMenuItems } from "@dataconnect/generated";
import { app as clientApp } from "./firebase.client";
import { FirebaseSSRService } from "./firebase-ssr.service";

interface MenuItem {
  id: string;
  title: string;
  url: string;
}

const MENU_KEY = makeStateKey<MenuItem[]>("menu_ssr_state");

@Injectable({ providedIn: "root" })
export class MenuService {
  private transferState = inject(TransferState);
  private platformId = inject(PLATFORM_ID);
  private ssrContext = inject(FirebaseSSRService);

  readonly menuItems = signal<MenuItem[]>(
    this.transferState.get(MENU_KEY, [])
  );

  async fetchMenuFromSQLConnect() {
    if (isPlatformServer(this.platformId)) {
      const { app } = await this.ssrContext.initializeApp();
      const dc = getDataConnect(app, connectorConfig);
      const response = await listAllMenuItems(dc);

      // 'response.data.menuItems' is already primitive JSON!
      this.transferState.set(MENU_KEY, response.data.menuItems);
      this.menuItems.set(response.data.menuItems);
    } else if (!this.transferState.hasKey(MENU_KEY)) {
      const dc = getDataConnect(clientApp, connectorConfig);
      const response = await listAllMenuItems(dc);
      this.menuItems.set(response.data.menuItems);
    }
  }
}
```

## 4. Realtime Database (RTDB)

Realtime Database snapshots are natively JSON-serializable and can be pushed
directly into `TransferState`, with a `clientApp` fallback on browser
navigations.

```typescript
import {
  Injectable,
  TransferState,
  makeStateKey,
  PLATFORM_ID,
  inject,
  signal,
} from "@angular/core";
import { isPlatformServer } from "@angular/common";
import { getDatabase, ref, get } from "firebase/database";
import { app as clientApp } from "./firebase.client";
import { FirebaseSSRService } from "./firebase-ssr.service";

interface ConfigState {
  featureFlag: boolean;
  version: string;
}

const RTDB_KEY = makeStateKey<ConfigState | null>("rtdb_state");

@Injectable({ providedIn: "root" })
export class RealtimeService {
  private transferState = inject(TransferState);
  private platformId = inject(PLATFORM_ID);
  private ssrContext = inject(FirebaseSSRService);

  readonly leaderboard = signal<ConfigState | null>(
    this.transferState.get(RTDB_KEY, null)
  );

  async fetchLeaderboard() {
    if (isPlatformServer(this.platformId)) {
      const { app } = await this.ssrContext.initializeApp();
      const db = getDatabase(app);

      const snapshot = await get(ref(db, "leaderboard"));
      const data = snapshot.val() as ConfigState | null; // Fully serializable JSON

      this.transferState.set(RTDB_KEY, data);
      this.leaderboard.set(data);
    } else if (!this.transferState.hasKey(RTDB_KEY)) {
      const db = getDatabase(clientApp);
      const snapshot = await get(ref(db, "leaderboard"));
      this.leaderboard.set(snapshot.val() as ConfigState | null);
    }
  }
}
```

## 5. Cloud Storage for Firebase

Retrieve download URLs for Storage objects by passing `FirebaseServerApp` to
`getStorage` on the server and falling back to `clientApp` in the browser.

```typescript
import {
  Injectable,
  TransferState,
  makeStateKey,
  PLATFORM_ID,
  inject,
  signal,
} from "@angular/core";
import { isPlatformServer } from "@angular/common";
import { getStorage, ref, getDownloadURL } from "firebase/storage";
import { app as clientApp } from "./firebase.client";
import { FirebaseSSRService } from "./firebase-ssr.service";

const AVATAR_KEY = makeStateKey<string>("avatar_url_state");

@Injectable({ providedIn: "root" })
export class StorageService {
  private transferState = inject(TransferState);
  private platformId = inject(PLATFORM_ID);
  private ssrContext = inject(FirebaseSSRService);

  readonly avatarUrl = signal<string>(this.transferState.get(AVATAR_KEY, ""));

  async fetchUserAvatar() {
    if (isPlatformServer(this.platformId)) {
      const { app } = await this.ssrContext.initializeApp();
      const url = await getDownloadURL(ref(getStorage(app), "users/me/avatar.png"));

      this.transferState.set(AVATAR_KEY, url);
      this.avatarUrl.set(url);
    } else if (!this.transferState.hasKey(AVATAR_KEY)) {
      const url = await getDownloadURL(
        ref(getStorage(clientApp), "users/me/avatar.png")
      );
      this.avatarUrl.set(url);
    }
  }
}
```

## 6. Cloud Functions

For read-only SSR data fetched via Firebase Callable functions, branch with
`isPlatformServer` and transfer the plain result through `TransferState`.
Trigger state-mutating callables from explicit user actions rather than `GET`
SSR renders, using `clientApp` in the browser.

Calling a callable from the server loses native App Check context: the server
cannot run browser attestation or mint limited-use tokens. Invoke App
Check-enforced callables from the client when possible (mandatory for
replay-protected callables using `consumeAppCheckToken: true`), or forward a
standard `appCheckToken` to `initializeServerApp`.

```typescript
import {
  Injectable,
  TransferState,
  makeStateKey,
  PLATFORM_ID,
  inject,
  signal,
} from "@angular/core";
import { isPlatformServer } from "@angular/common";
import { getFunctions, httpsCallable } from "firebase/functions";
import { app as clientApp } from "./firebase.client";
import { FirebaseSSRService } from "./firebase-ssr.service";

interface SubscriptionStatus {
  tier: string;
  active: boolean;
}

interface SubscriptionResult {
  id: string;
  status: string;
}

const SUB_STATUS_KEY = makeStateKey<SubscriptionStatus | null>(
  "sub_status_state"
);

@Injectable({ providedIn: "root" })
export class SubscriptionService {
  private transferState = inject(TransferState);
  private platformId = inject(PLATFORM_ID);
  private ssrContext = inject(FirebaseSSRService);

  readonly subscriptionStatus = signal<SubscriptionStatus | null>(
    this.transferState.get(SUB_STATUS_KEY, null)
  );

  async loadSubscriptionStatus() {
    if (isPlatformServer(this.platformId)) {
      const { app } = await this.ssrContext.initializeApp();
      const getStatus = httpsCallable<void, SubscriptionStatus>(
        getFunctions(app),
        "getSubscriptionStatus"
      );
      const result = await getStatus();

      this.transferState.set(SUB_STATUS_KEY, result.data);
      this.subscriptionStatus.set(result.data);
    } else if (!this.transferState.hasKey(SUB_STATUS_KEY)) {
      const getStatus = httpsCallable<void, SubscriptionStatus>(
        getFunctions(clientApp),
        "getSubscriptionStatus"
      );
      const result = await getStatus();
      this.subscriptionStatus.set(result.data);
    }
  }

  async checkoutTier(plan: string): Promise<SubscriptionResult> {
    // User-triggered mutations normally execute in the browser against clientApp;
    // guard with isPlatformServer so initializeServerApp never runs client-side.
    const app = isPlatformServer(this.platformId)
      ? (await this.ssrContext.initializeApp()).app
      : clientApp;
    const createSubscription = httpsCallable<
      { plan: string },
      SubscriptionResult
    >(getFunctions(app), "createSubscription");
    const result = await createSubscription({ plan });
    return result.data;
  }
}
```

## 7. Resuming Server Context in the Client

To avoid client-side layout shifts and redundant network requests, populate
`TransferState` with plain serializable state on the server and resume listeners
in the browser.

### Firebase Auth Hydration

Extract a plain `SerializableUser` from `auth.currentUser` after
`await auth.authStateReady()` and store it in `TransferState` (e.g., from a
route resolver or `provideAppInitializer`). Never store the raw `firebase/auth`
`User` class instance in `TransferState`.

```typescript
// auth.service.ts
import {
  Injectable,
  TransferState,
  makeStateKey,
  PLATFORM_ID,
  inject,
  signal,
} from "@angular/core";
import { isPlatformServer } from "@angular/common";
import { getAuth, onAuthStateChanged, type User } from "firebase/auth";
import { app as clientApp } from "./firebase.client"; // Standard initializeApp
import { FirebaseSSRService } from "./firebase-ssr.service";

export type SerializableUser = Pick<
  User,
  "uid" | "email" | "displayName" | "photoURL"
>;

const USER_STATE_KEY = makeStateKey<SerializableUser | null>("auth_user_state");

function toSerializableUser(user: User | null): SerializableUser | null {
  if (!user) return null;
  return {
    uid: user.uid,
    email: user.email,
    displayName: user.displayName,
    photoURL: user.photoURL,
  };
}

@Injectable({ providedIn: "root" })
export class AuthService {
  private transferState = inject(TransferState);
  private platformId = inject(PLATFORM_ID);
  private ssrContext = inject(FirebaseSSRService);

  // Initialize signal synchronously with server-transferred state if available
  readonly currentUser = signal<SerializableUser | null>(
    this.transferState.get(USER_STATE_KEY, null)
  );

  async init() {
    if (isPlatformServer(this.platformId)) {
      const { auth } = await this.ssrContext.initializeApp();
      const serializableUser = toSerializableUser(auth.currentUser);
      this.transferState.set(USER_STATE_KEY, serializableUser);
      this.currentUser.set(serializableUser);
    } else {
      const auth = getAuth(clientApp);
      onAuthStateChanged(auth, (firebaseUser) => {
        this.currentUser.set(toSerializableUser(firebaseUser));
      });
    }
  }
}
```

### Firestore `onSnapshotResume`

Available in **Firebase JS SDK `v11.10.0+`**. Store `snapshot.toJSON()` in
`TransferState` on the server, restore initial render state synchronously in the
browser with `querySnapshotFromJSON` (or `documentSnapshotFromJSON`), and call
`onSnapshotResume` to receive live updates without re-fetching the initial
snapshot.

```typescript
// posts.service.ts
import {
  DestroyRef,
  Injectable,
  TransferState,
  makeStateKey,
  PLATFORM_ID,
  inject,
  signal,
} from "@angular/core";
import { isPlatformServer } from "@angular/common";
import {
  getFirestore,
  onSnapshotResume,
  querySnapshotFromJSON,
  collection,
  query,
  getDocs,
  type QuerySnapshot,
} from "firebase/firestore";
import { app as clientApp } from "./firebase.client";
import { FirebaseSSRService } from "./firebase-ssr.service";

const SNAPSHOT_KEY = makeStateKey<object | null>("firestore_snapshot");

@Injectable({ providedIn: "root" })
export class PostService {
  private destroyRef = inject(DestroyRef);
  private transferState = inject(TransferState);
  private platformId = inject(PLATFORM_ID);
  private ssrContext = inject(FirebaseSSRService);
  private unsubscribePosts?: () => void;

  readonly postsSnap = signal<QuerySnapshot | null>(
    this.restoreFromTransferState()
  );

  constructor() {
    this.destroyRef.onDestroy(() => this.stopListening());
  }

  private restoreFromTransferState(): QuerySnapshot | null {
    const serialized = this.transferState.get(SNAPSHOT_KEY, null);
    return serialized
      ? querySnapshotFromJSON(getFirestore(clientApp), serialized)
      : null;
  }

  stopListening() {
    this.unsubscribePosts?.();
    this.unsubscribePosts = undefined;
  }

  async fetchAndListenPosts(): Promise<(() => void) | undefined> {
    if (isPlatformServer(this.platformId)) {
      const { db } = await this.ssrContext.initializeApp();
      const q = query(collection(db, "posts"));
      const snapshot = await getDocs(q);

      this.transferState.set(SNAPSHOT_KEY, snapshot.toJSON());
      this.postsSnap.set(snapshot);
    } else {
      const serializedSnapshot = this.transferState.get(SNAPSHOT_KEY, null);
      if (serializedSnapshot) {
        this.stopListening();
        const db = getFirestore(clientApp);
        this.unsubscribePosts = onSnapshotResume(
          db,
          serializedSnapshot,
          (snapshot: QuerySnapshot) => this.postsSnap.set(snapshot),
          (err) => console.error("Firestore resume error:", err)
        );
        return () => this.stopListening();
      }
    }
    return undefined;
  }
}
```

### Firebase SQL Connect `subscribe` Resumption

Bind `DataConnect` to the request-scoped `FirebaseServerApp` on the server, set
both the signal and `TransferState` via `result.toJSON()` so SSR HTML renders
immediately, and ensure the client default app is initialized before calling
`subscribe(serializedQuery, { onNext, onErr })`. Always store the `unsubscribe`
callback returned by `subscribe()` and tear it down via `DestroyRef.onDestroy()`
(in the service or calling component) so route changes do not leak callbacks or
WebSocket listeners.

```typescript
// movies.service.ts
import {
  DestroyRef,
  Injectable,
  TransferState,
  makeStateKey,
  PLATFORM_ID,
  inject,
  signal,
} from "@angular/core";
import { isPlatformServer } from "@angular/common";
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
import "./firebase.client"; // Initializes the default client FirebaseApp required by subscribe()
import { FirebaseSSRService } from "./firebase-ssr.service";

const QUERY_KEY = makeStateKey<SerializedRef<
  ListMoviesData,
  ListMoviesVariables
> | null>("dataconnect_query_snapshot");

@Injectable({ providedIn: "root" })
export class MoviesService {
  private destroyRef = inject(DestroyRef);
  private transferState = inject(TransferState);
  private platformId = inject(PLATFORM_ID);
  private ssrContext = inject(FirebaseSSRService);
  private unsubscribeMovies?: () => void;

  // Use the extracted raw data as initial state for zero layout shift
  readonly movies = signal<ListMoviesData["movies"]>(
    this.transferState.get(QUERY_KEY, null)?.data?.movies ?? []
  );

  constructor() {
    this.destroyRef.onDestroy(() => this.stopListening());
  }

  stopListening() {
    this.unsubscribeMovies?.();
    this.unsubscribeMovies = undefined;
  }

  async fetchAndListenMovies(): Promise<(() => void) | undefined> {
    if (isPlatformServer(this.platformId)) {
      const { app } = await this.ssrContext.initializeApp();
      const dc = getDataConnect(app, connectorConfig);
      const result = await listMovies(dc, { genre: "sci-fi" });

      this.movies.set(result.data.movies);
      this.transferState.set(QUERY_KEY, result.toJSON());
    } else {
      const serializedQuery = this.transferState.get(QUERY_KEY, null);
      if (serializedQuery) {
        this.stopListening();
        this.unsubscribeMovies = subscribe(serializedQuery, {
          onNext: (res) => this.movies.set(res.data.movies),
          onErr: (err) => console.error("SQL Connect subscribe error:", err),
        });
        return () => this.stopListening();
      }
    }
    return undefined;
  }
}
```
