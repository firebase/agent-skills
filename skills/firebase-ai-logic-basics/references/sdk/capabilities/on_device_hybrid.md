# On-Device & Hybrid Inference

Hybrid inference lets an app run an on-device model when available and fall back
to a cloud-hosted Gemini model (or the reverse) depending on availability:

- **Android (`com.google.firebase:firebase-ai` +
  `com.google.firebase:firebase-ai-ondevice`)**: uses AICore / ML Kit GenAI
  Prompt (Gemini Nano) on supported Android devices.
- **Web (`firebase/ai`)**: uses Chrome's built-in `LanguageModel` Prompt API
  (Gemini Nano) on Chrome on Desktop (v139+).
- **iOS (`FirebaseAILogic` via Swift Package Manager)**:
  `ai.geminiLanguageModel(name:)` (Public Preview since `firebase-ios-sdk`
  v12.19.0; iOS 27+ / macOS 27+, Xcode 27) conforms to Apple's
  `FoundationModels.LanguageModel` protocol so apps can route between Apple's
  on-device `SystemLanguageModel.default` and cloud Gemini models with
  `LanguageModelSession`. Use v13.0.0+, which removed the interim
  `GenerativeModelSession` / `HybridModel` APIs (v12.11.0–12.x); ignore docs or
  samples that still use them.
- **Flutter (`firebase_ai`)**: not available via Firebase AI Logic (always calls
  the cloud-hosted Gemini API).

Reach for hybrid inference when a feature benefits from on-device execution
(enhanced privacy, local context, inference at no cost, offline use) while still
reaching every user through the cloud fallback.

## Configuration

> [!WARNING] **Pre-GA on Android and iOS.** Hybrid inference on Android is
> Experimental (`@PublicPreviewAPI` in `firebase-ai` + `firebase-ai-ondevice`;
> the ML Kit Prompt API is in beta) and the iOS Foundation Models integration is
> in Public Preview; both may change in backwards-incompatible ways. Web hybrid
> inference is GA in the SDK (`@firebase/ai` 2.13.0+) and needs Chrome on
> Desktop v139+.

### Inference modes

Set `mode` (Web) or `OnDeviceConfig(mode = ...)` (Android) when creating the
model. Both platforms share the same four `InferenceMode` constants:

| Mode               | Behavior                                                                            |
| ------------------ | ----------------------------------------------------------------------------------- |
| `PREFER_ON_DEVICE` | Use the on-device model if it's available; otherwise fall back to the cloud model.  |
| `ONLY_ON_DEVICE`   | Use the on-device model if it's available; otherwise throw an exception.            |
| `PREFER_IN_CLOUD`  | Use the cloud-hosted model if it's available; otherwise fall back to the on-device. |
| `ONLY_IN_CLOUD`    | Use the cloud-hosted model if it's available; otherwise throw an exception.         |

On Android, `PREFER_IN_CLOUD` falls back to on-device only when the device is
offline; other cloud errors throw. On Web, if the browser doesn't expose the
`LanguageModel` API, requests currently run in the cloud in every mode
(including `ONLY_ON_DEVICE`), so check `inferenceSource`.

- **Inspecting which path ran**: read `response.inferenceSource` (Android) or
  `result.response.inferenceSource` (Web) and compare it with
  `InferenceSource.ON_DEVICE` / `InferenceSource.IN_CLOUD`.
- **Model lifecycle**:
  - **Android**: inspect `model.onDeviceExtension?.checkStatus()`
    (`OnDeviceModelStatus.AVAILABLE`, `DOWNLOADABLE`, `DOWNLOADING`,
    `UNAVAILABLE`) and trigger downloads with
    `model.onDeviceExtension?.download()` (returns `Flow<DownloadStatus>`).
  - **Web**: call `await hybridModel.initializeDeviceModel(onDownloadProgress?)`
    on or after an end-user interaction (such as a button click) to trigger and
    await the Gemini Nano download in Chrome. If `initializeDeviceModel()` has
    not been called and the model is still `"downloadable"`, `PREFER_ON_DEVICE`
    falls back to the cloud without starting a download.
- **Cloud fallback configuration**:
  - **Android**: pass `modelName`, `generationConfig`, and `safetySettings`
    directly to `generativeModel(..., onDeviceConfig = OnDeviceConfig(...))`.
    (`systemInstruction` for on-device and hybrid modes is in the `firebase-ai`
    changelog but not yet in a released SDK.)
  - **Web**: pass cloud settings in `inCloudParams` (`model`,
    `generationConfig`, etc.). If you omit `inCloudParams` entirely, the SDK
    defaults the cloud model to `gemini-3.5-flash-lite` (`@firebase/ai@3.0.0` /
    `firebase@13.0.0+`; `gemini-2.5-flash-lite` from `@firebase/ai@2.7.0` /
    `firebase@12.8.0`). If you pass `inCloudParams` you must include `model`,
    otherwise `getGenerativeModel()` throws `NO_MODEL`. Chrome Prompt API
    options go in `onDeviceParams` (`createOptions`,
    `promptOptions.responseConstraint`). Note that `createOptions.temperature`
    and `topK` were removed in `firebase@13.0.0` (`@firebase/ai@3.0.0`).

### Supported on-device vs cloud

Supported for on-device inference:

- Single-turn content generation, streaming (`generateContentStream`) and
  non-streaming (`generateContent`)
- Text from text-only input (up to 4096 tokens on iOS)
- Text from text-and-image input (single `Bitmap` + text on Android with a
  4000-token request limit; JPEG/PNG on Web with a 9216-token limit)
- Structured output (via `generateObject` / `@Generable` KSP on Android, or
  `onDeviceParams.promptOptions.responseConstraint` on Web)
- `countTokens` is supported on Android on-device, but throws on Web
  `ONLY_ON_DEVICE` (and calls the cloud in hybrid modes). Avoid relying on
  `countTokens` to decide hybrid fallback thresholds because token counts differ
  between cloud-hosted and on-device models.

Not supported on-device. What happens when a request uses one of these differs
by platform and feature: the SDK may fall back to the cloud, silently drop the
field (for example `tools` on Android and Web), or fail. If a feature needs any
of these, use `ONLY_IN_CLOUD` (as the Android docs recommend) and check
`inferenceSource`:

- Audio, video, and document (PDF) inputs, or file URLs (`gs://`)
- Image generation
- Multi-turn chat (`startChat`) and bidirectional Live API streaming
- Tools (function calling, Google Search grounding); exception: iOS supports
  function calling and structured output on-device
- AI monitoring in the Firebase console for on-device requests

## Android (Kotlin)

> [!IMPORTANT] **[AGENT] RESOLVING THE SDK VERSION DETERMINISTICALLY** Before
> adding dependencies, query the latest available versions directly from the
> Google Maven Repository:
>
> ```bash
> # Find the latest Firebase Android BoM version
> curl -s https://dl.google.com/dl/android/maven2/com/google/firebase/firebase-bom/maven-metadata.xml | grep -oE '<latest>[^<]+' | cut -d'>' -f2
>
> # Find the latest firebase-ai-ondevice version (not yet managed by the BoM)
> curl -s https://dl.google.com/dl/android/maven2/com/google/firebase/firebase-ai-ondevice/maven-metadata.xml | grep -oE '<latest>[^<]+' | cut -d'>' -f2
> ```

Add `com.google.firebase:firebase-ai-ondevice` alongside
`com.google.firebase:firebase-ai` in `app/build.gradle.kts` (`minSdk = 26` is
required by `firebase-ai-ondevice`):

```kotlin
dependencies {
    // [AGENT] Fetch the latest resolved versions using the gMaven commands above
    implementation(platform("com.google.firebase:firebase-bom:<latest_bom_version>"))
    implementation("com.google.firebase:firebase-ai")
    implementation("com.google.firebase:firebase-ai-ondevice:<latest_firebase_ai_ondevice_version>")
}
```

Opt in to `@PublicPreviewAPI`, configure
`OnDeviceConfig(mode = InferenceMode.PREFER_ON_DEVICE)`, optionally ensure the
on-device model is downloaded via `model.onDeviceExtension`, and check
`response.inferenceSource`:

```kotlin
import com.google.firebase.Firebase
import com.google.firebase.ai.DownloadStatus
import com.google.firebase.ai.InferenceMode
import com.google.firebase.ai.InferenceSource
import com.google.firebase.ai.OnDeviceConfig
import com.google.firebase.ai.OnDeviceModelStatus
import com.google.firebase.ai.ai
import com.google.firebase.ai.type.GenerativeBackend
import com.google.firebase.ai.type.PublicPreviewAPI

@OptIn(PublicPreviewAPI::class)
suspend fun runHybridGeneration() {
    // [AGENT] Replace "<latest_supported_model>" with the latest model applicable for the use case from https://firebase.google.com/docs/ai-logic/models.md.txt (do not use deprecated models)
    val model = Firebase.ai(backend = GenerativeBackend.googleAI()).generativeModel(
        modelName = "<latest_supported_model>",
        onDeviceConfig = OnDeviceConfig(
            mode = InferenceMode.PREFER_ON_DEVICE,
            maxOutputTokens = 256
        )
    )

    // Optional: check on-device status and download if needed
    val extension = model.onDeviceExtension
    if (extension?.checkStatus() == OnDeviceModelStatus.DOWNLOADABLE) {
        extension.download().collect { status ->
            when (status) {
                is DownloadStatus.DownloadStarted ->
                    Log.d(TAG, "Downloading ${status.bytesToDownload} bytes")
                is DownloadStatus.DownloadInProgress ->
                    Log.d(TAG, "Downloaded ${status.totalBytesDownloaded} bytes")
                is DownloadStatus.DownloadCompleted ->
                    Log.d(TAG, "On-device model ready")
                is DownloadStatus.DownloadFailed ->
                    Log.w(TAG, "On-device download failed", status.exception)
            }
        }
    }

    val response = model.generateContent("Write a haiku about offline-first apps.")
    val usedOnDevice = response.inferenceSource == InferenceSource.ON_DEVICE
    Log.d(TAG, "Source: ${response.inferenceSource} (onDevice=$usedOnDevice): ${response.text}")
}
```

## iOS (Swift)

Official documentation:
[Access Gemini models using Apple's Foundation Models framework](https://firebase.google.com/docs/ai-logic/apple-foundation-models-framework/get-started.md.txt)

Apple platforms do not ship Gemini Nano; instead, local inference uses Apple's
on-device `FoundationModels` framework on Apple Intelligence–enabled devices.

In `firebase-ios-sdk` v13.0.0+ (iOS 27+ / macOS 27+), use
`ai.geminiLanguageModel(name:)`, which conforms to Apple's
`FoundationModels.LanguageModel` protocol so you can route between Apple's
on-device `SystemLanguageModel.default` and a cloud Gemini model with the same
`LanguageModelSession` API. **Requires Xcode 27** (the API is only compiled
under `#if compiler(>=6.4) && canImport(FoundationModels)`) and is marked
`@available(iOS 27.0, macOS 27.0, *)`, so apps with an earlier deployment target
must wrap the call site in `if #available(...)`:

```swift
import FirebaseAILogic
import FoundationModels

let ai = FirebaseAI.firebaseAI(backend: .googleAI())

// [AGENT] Replace "<latest_supported_model>" with the latest model applicable for the use case from https://firebase.google.com/docs/ai-logic/models.md.txt (do not use deprecated models)
if #available(iOS 27.0, macOS 27.0, *) {
    let cloudModel = ai.geminiLanguageModel(name: "<latest_supported_model>")

    // Route to Apple's on-device model when available, or fall back to cloud Gemini:
    let session: LanguageModelSession
    if SystemLanguageModel.default.isAvailable {
        session = LanguageModelSession(model: SystemLanguageModel.default)
    } else {
        session = LanguageModelSession(model: cloudModel)
    }
    let response = try await session.respond(to: "Write a haiku about offline-first apps.")
    print(response.content)
} else {
    // Earlier OS versions: use the standard cloud model directly.
    let model = ai.generativeModel(modelName: "<latest_supported_model>")
    let response = try await model.generateContent("Write a haiku about offline-first apps.")
    print(response.text ?? "No text in response.")
}
```

> [!WARNING] **`HybridModel` and `GenerativeModelSession` were removed in
> `firebase-ios-sdk` v13.0.0.** Do **not** use `HybridModel`,
> `GenerativeModelSession`, or `FirebaseAI.SystemLanguageModel`—ignore older
> samples or docs (such as `hybrid/ios/get-started`) that still reference them,
> and use `ai.geminiLanguageModel(name:)` above instead.

## Flutter (Dart)

Hybrid on-device inference is not available via Firebase AI Logic on Flutter
(including Flutter web); the `firebase_ai` package always calls the cloud-hosted
Gemini API. See https://firebase.google.com/docs/ai-logic/hybrid.md.txt.

## Web (JavaScript)

Official documentation:
[Get started with hybrid inference on Web](https://firebase.google.com/docs/ai-logic/hybrid/web/get-started.md.txt)

On Web, on-device inference uses Chrome's built-in
[Prompt API](https://developer.chrome.com/docs/ai/prompt-api) on Chrome on
Desktop (see the official guide above for current Chrome version and hardware
requirements). For local development, enable
`chrome://flags/#prompt-api-for-gemini-nano-multimodal-input` and restart
Chrome.

Create the hybrid model with `mode: InferenceMode.PREFER_ON_DEVICE`, call
`initializeDeviceModel()` on or after an end-user interaction (and before the
first request) to download and initialize Gemini Nano, then call
`generateContent` and inspect `result.response.inferenceSource`. Downloading the
on-device model can take several minutes; while a download is in progress,
`PREFER_ON_DEVICE` requests fall back to the cloud-hosted model and
`ONLY_ON_DEVICE` requests wait for the download to finish (if
`initializeDeviceModel()` has not been called yet when a download is needed,
`ONLY_ON_DEVICE` throws `AIError` with `DEVICE_MODEL_NOT_INITIALIZED`, and
unsupported browsers or Node throw `API_NOT_ENABLED`):

```javascript
import { getAI, getGenerativeModel, GoogleAIBackend, InferenceMode, InferenceSource } from "firebase/ai";

// Initialize the Gemini Developer API backend service.
const ai = getAI(app, { backend: new GoogleAIBackend() });

const hybridModel = getGenerativeModel(ai, {
  mode: InferenceMode.PREFER_ON_DEVICE,
});

// Call initializeDeviceModel() on or after an end-user interaction (e.g. button click)
document.querySelector("#generate").addEventListener("click", async () => {
  await hybridModel.initializeDeviceModel((progress) => {
    console.log(`On-device model download progress: ${Math.round(progress * 100)}%`);
  });

  const prompt = "Write a story about a magic backpack.";
  const result = await hybridModel.generateContent(prompt);

  // Compare with InferenceSource.ON_DEVICE ("on_device") or InferenceSource.IN_CLOUD ("in_cloud")
  const usedOnDevice = result.response.inferenceSource === InferenceSource.ON_DEVICE;
  console.log(`Source: ${result.response.inferenceSource} (onDevice=${usedOnDevice})`);
  console.log(result.response.text());
});
```

To override the SDK's default cloud-hosted fallback model or request structured
output from both paths, configure `inCloudParams` and `onDeviceParams` together
(when you pass `inCloudParams`, you must also set its `model`; otherwise the SDK
throws a `NO_MODEL` error):

```javascript
import { getGenerativeModel, InferenceMode, Schema } from "firebase/ai";

const jsonSchema = Schema.object({
  properties: { name: Schema.string(), species: Schema.string() },
});

// [AGENT] Replace "<latest_supported_model>" with the latest model applicable for the use case from https://firebase.google.com/docs/ai-logic/models.md.txt (do not use deprecated models)
const hybridModel = getGenerativeModel(ai, {
  mode: InferenceMode.PREFER_ON_DEVICE,
  // Cloud-hosted model settings (overrides the SDK's default cloud model)
  inCloudParams: {
    model: "<latest_supported_model>",
    generationConfig: {
      responseMimeType: "application/json",
      responseSchema: jsonSchema,
    },
  },
  // On-device model settings (Chrome Prompt API options)
  onDeviceParams: {
    promptOptions: { responseConstraint: jsonSchema },
  },
});
```

For enum output use `Schema.enumString({ enum: [...] })` with
`responseMimeType: "text/x.enum"` in `inCloudParams` and the same schema as the
`responseConstraint`.

## Troubleshooting

- **Web: requests always fall back to the cloud when Gemini Nano is
  `"downloadable"`**: call `await hybridModel.initializeDeviceModel()` inside a
  user gesture handler (or pre-download with `await LanguageModel.create()` in
  Chrome DevTools) — `generateContent` does not trigger a new model download on
  its own.
- **Android: `OnDeviceModelStatus.UNAVAILABLE`**: the device does not support
  AICore / Gemini Nano; with `PREFER_ON_DEVICE`, requests automatically fall
  back to the cloud model. If `model.onDeviceExtension` is `null` instead,
  `com.google.firebase:firebase-ai-ondevice` is missing from `dependencies`.
- **`ONLY_ON_DEVICE` throws**: the on-device model is unavailable, or the
  request includes input the on-device model can't take (for example audio,
  video, PDF, or `gs://` file URLs). It is not a reliable check for other
  unsupported features: `tools` and some config fields are dropped silently,
  multi-turn chat may run on-device, and on Web without the `LanguageModel` API
  requests run in the cloud. Use `ONLY_IN_CLOUD` for features that need the
  cloud, or `PREFER_ON_DEVICE` if a cloud fallback is acceptable.
- **Requests unexpectedly run in the cloud**: `PREFER_ON_DEVICE` silently falls
  back for unsupported features or when Gemini Nano is unavailable. Check
  `response.inferenceSource` / `result.response.inferenceSource`.
- **`countTokens` throws on Web or differs from on-device**: token counting
  throws on Web in `ONLY_ON_DEVICE` mode (and queries the cloud model in
  `PREFER_ON_DEVICE` / `PREFER_IN_CLOUD`). Even on Android (where on-device
  `countTokens` is supported), token counts differ between cloud-hosted and
  on-device models, so do not rely on `countTokens` for fallback decisions.
- **Web: works locally but not for some end users**: on-device inference needs
  Chrome on Desktop v139+ with Gemini Nano available; before the Prompt API
  shipped for web pages (Chrome 148), pages also needed a Chrome Origin Trial
  token. Check `inferenceSource` to see where requests ran.

See the official hybrid on-device inference guide:
https://firebase.google.com/docs/ai-logic/hybrid.md.txt
