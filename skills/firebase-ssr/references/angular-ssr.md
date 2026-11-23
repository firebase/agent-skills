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
> `isPlatformBrowser(platformId)` guard:
> `navigator.serviceWorker?.register("/auth-service-worker.js")`. See
> [token-transport.md](token-transport.md) for the complete Service Worker
> interceptor and the `onIdTokenChanged` cookie alternative (parsing from the
> `Cookie` header with `SameSite=Lax`/`Strict` and CSRF validation on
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

When bridging server state to the browser via Angular `TransferState` or
Signals, convert complex instances (`Timestamp`, `GeoPoint`,
`DocumentReference`) to primitive JS types. Use `isPlatformServer` from
`@angular/common` to branch between the request-scoped `FirebaseSSRService` and
the client `FirebaseApp`.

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
import { doc, getDoc, getFirestore } from "firebase/firestore";
import { app as clientApp } from "./firebase.client";
import { FirebaseSSRService } from "./firebase-ssr.service";

interface UserData {
  id: string;
  name: string;
  createdAt: string | null;
  updatedAt: string | null;
}

const USER_DATA_KEY = makeStateKey<UserData | null>("user_data_SSR");

@Injectable({ providedIn: "root" })
export class UserService {
  private transferState = inject(TransferState);
  private platformId = inject(PLATFORM_ID);
  private ssrContext = inject(FirebaseSSRService);

  // Initialize signal synchronously with server-transferred state if available
  readonly userData = signal<UserData | null>(
    this.transferState.get(USER_DATA_KEY, null)
  );

  async fetchUser(userId: string) {
    if (isPlatformServer(this.platformId)) {
      const { db } = await this.ssrContext.initializeApp();
      const docSnap = await getDoc(doc(db, "users", userId));
      const data = docSnap.data();

      if (data) {
        const serializableData: UserData = {
          id: docSnap.id,
          name: data["name"] as string,
          createdAt: data["createdAt"]?.toDate().toISOString() ?? null,
          updatedAt: data["updatedAt"]?.toDate().toISOString() ?? null,
        };

        this.transferState.set(USER_DATA_KEY, serializableData);
        this.userData.set(serializableData);
      }
    } else if (!this.userData()) {
      // Client navigation fallback when not already in TransferState
      const db = getFirestore(clientApp);
      const docSnap = await getDoc(doc(db, "users", userId));
      const data = docSnap.data();

      if (data) {
        this.userData.set({
          id: docSnap.id,
          name: data["name"] as string,
          createdAt: data["createdAt"]?.toDate().toISOString() ?? null,
          updatedAt: data["updatedAt"]?.toDate().toISOString() ?? null,
        });
      }
    }
  }
}
```

## 3. Firebase SQL Connect Serialization

Firebase SQL Connect (aka Firebase Data Connect) returns plain JSON primitives
over GraphQL, so responses need no manual conversion before entering Signals or
`TransferState`. Branch on `isPlatformServer` so the server uses a `DataConnect`
instance bound to `FirebaseServerApp` and the browser uses `clientApp`.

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

Available in **Firebase JS SDK `v11.10.0+`**. Store both plain initial posts (so
SSR renders populated HTML without layout shift) and `snapshot.toJSON()` in
`TransferState`, then call `onSnapshotResume` in the browser.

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
  collection,
  query,
  getDocs,
} from "firebase/firestore";
import { app as clientApp } from "./firebase.client";
import { FirebaseSSRService } from "./firebase-ssr.service";

interface Post {
  id: string;
  title: string;
}

const INITIAL_POSTS_KEY = makeStateKey<Post[]>("firestore_initial_posts");
const SNAPSHOT_KEY = makeStateKey<Record<string, unknown> | null>(
  "firestore_snapshot"
);

@Injectable({ providedIn: "root" })
export class PostService {
  private destroyRef = inject(DestroyRef);
  private transferState = inject(TransferState);
  private platformId = inject(PLATFORM_ID);
  private ssrContext = inject(FirebaseSSRService);
  private unsubscribePosts?: () => void;

  readonly posts = signal<Post[]>(
    this.transferState.get(INITIAL_POSTS_KEY, [])
  );

  constructor() {
    this.destroyRef.onDestroy(() => this.stopListening());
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
      const initialPosts: Post[] = snapshot.docs.map((doc) => ({
        id: doc.id,
        title: doc.data()["title"] as string,
      }));

      this.transferState.set(INITIAL_POSTS_KEY, initialPosts);
      this.transferState.set(
        SNAPSHOT_KEY,
        snapshot.toJSON() as Record<string, unknown>
      );
      this.posts.set(initialPosts);
    } else {
      const serializedSnapshot = this.transferState.get(SNAPSHOT_KEY, null);
      if (serializedSnapshot) {
        this.stopListening();
        const db = getFirestore(clientApp);
        this.unsubscribePosts = onSnapshotResume(
          db,
          serializedSnapshot,
          (snapshot) => {
            this.posts.set(
              snapshot.docs.map((doc) => ({
                id: doc.id,
                title: doc.data()["title"] as string,
              }))
            );
          },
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
