# Multimodal Input

Official documentation:
[Supported input files and requirements](https://firebase.google.com/docs/ai-logic/input-file-requirements.md.txt)

Multimodal input lets you send images, audio, video, and documents (PDF or plain
text) together with a text prompt in a single request, so the model can caption,
classify, answer questions about, transcribe, or summarize them. Multimodal
input works with both `generateContent` and `generateContentStream`. Reach for
it whenever the user's request involves *understanding* a file rather than
producing one (generating images is a separate capability). It works with the
general-purpose Gemini models listed in the
[models documentation](https://firebase.google.com/docs/ai-logic/models.md.txt).

## Configuration

- **Inline data with a MIME type**: pass every non-text part as inline data (the
  raw file bytes, which the SDK base64-encodes in transit) together with its
  MIME type.
- **Platform-native images**: the Android SDK also accepts `Bitmap` without a
  MIME type and converts it to JPEG client-side. Pass an explicit inline-data
  part with a MIME type instead when you need PNG transparency or exact control
  over the encoding.

> [!WARNING] **File size and URL limits:**
>
> - Large inline requests can fail with **HTTP 413**. For large files, use Cloud
>   Storage for Firebase `gs://` URLs instead.
> - Cloud Storage URLs are only accepted by the Agent Platform Gemini API
>   provider (requires the Blaze plan); see
>   [Include large files using Cloud Storage](https://firebase.google.com/docs/ai-logic/solutions/cloud-storage.md.txt).
> - The Gemini Developer API (this skill's default) only accepts YouTube video
>   URLs as URL input.

For supported MIME types, size and count limits, and best practices, always
consult the official guides:
[Analyze images](https://firebase.google.com/docs/ai-logic/analyze-images.md.txt),
[Analyze audio](https://firebase.google.com/docs/ai-logic/analyze-audio.md.txt),
[Analyze video](https://firebase.google.com/docs/ai-logic/analyze-video.md.txt),
and
[Analyze documents (like PDFs)](https://firebase.google.com/docs/ai-logic/analyze-documents.md.txt).

Prompting tips: place a single file *before* the text prompt, and when sending
several images give each an index in the prompt (`image 1`, `image 2`, ...) so
you and the model can refer to them.

## Android (Kotlin)

Pass bitmap data along with text prompts. `image()` takes a `Bitmap` directly,
so no MIME type is needed:

```kotlin
import android.graphics.Bitmap
import com.google.firebase.Firebase
import com.google.firebase.ai.ai
import com.google.firebase.ai.type.GenerativeBackend
import com.google.firebase.ai.type.content

// [AGENT] Replace "<latest_supported_model>" with the latest model applicable for the use case from https://firebase.google.com/docs/ai-logic/models.md.txt (do not use deprecated models)
val model = Firebase.ai(backend = GenerativeBackend.googleAI()).generativeModel("<latest_supported_model>")

val image1: Bitmap = ... // Load your bitmap
val image2: Bitmap = ...

val response = model.generateContent(
    content {
        image(image1)
        image(image2)
        text("Analyze these images for me. Compare these two items.")
    }
)
Log.d(TAG, response.text ?: "")
```

For any other media type (or for full control over image encoding), pass the raw
bytes with `inlineData(bytes, mimeType)` instead of `image()`. The MIME type is
the only thing that changes between a PDF, an audio clip, or a video:

```kotlin
// pdfUri is a content:// Uri, e.g. from the system file picker
val bytes = applicationContext.contentResolver.openInputStream(pdfUri)!!.use { it.readBytes() }
val response = model.generateContent(
    content {
        inlineData(bytes, "application/pdf") // or "audio/mpeg", "video/mp4", "image/png"
        text("Summarize the important results in this report.")
    }
)
Log.d(TAG, response.text ?: "")
```

Cloud Storage for Firebase URL (Agent Platform Gemini API provider only): use
`fileData(uri = "gs://bucket-name/path/image.jpg", mimeType = "image/jpeg")` in
place of `inlineData(...)` inside the same `content { }` block.

See the documentation to learn about required setup and permissions for
[including large files in requests using Cloud Storage](https://firebase.google.com/docs/ai-logic/solutions/cloud-storage.md.txt).

## Troubleshooting

- **HTTP 413 (request too large)**: the inline request exceeded the size limit.
  Compress or downscale images, trim audio/video, split long PDFs, or upload the
  file to Cloud Storage for Firebase and pass its `gs://` URL (Agent Platform
  Gemini API provider only; see
  [Include large files using Cloud Storage](https://firebase.google.com/docs/ai-logic/solutions/cloud-storage.md.txt)).
- **Unsupported MIME type / file format errors**: check the supported MIME types
  and per-request limits in
  [Supported input files and requirements](https://firebase.google.com/docs/ai-logic/input-file-requirements.md.txt)
  (for example, convert HEIC or GIF images to a supported format before
  sending).
