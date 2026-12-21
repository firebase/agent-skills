# Image Generation (Nano Banana)

See the
[Generate and edit images using Gemini](https://firebase.google.com/docs/ai-logic/generate-images-gemini.md.txt)
guide for full details.

Gemini Nano Banana (image-generation) models generate and edit images directly
from the client. Use this capability when an app needs to create a picture from
a text prompt, render text inside an image, produce interleaved text-and-image
output (for example an illustrated recipe), edit a user-supplied image, or
refine an image over several chat turns. Image generation works only with
dedicated Gemini Nano Banana models (never the general-purpose text models), and
requires the Firebase project to be on the pay-as-you-go Blaze pricing plan
regardless of the Gemini API provider.

## Configuration

> [!WARNING] **Blaze plan required.** Image generation requires the Firebase
> project to be on the pay-as-you-go Blaze pricing plan regardless of your
> Gemini API provider. Always check the
> [Firebase AI Logic Models documentation](https://firebase.google.com/docs/ai-logic/models.md.txt)
> for the currently supported Gemini Nano Banana model names.

- **Model**: Use a dedicated Gemini Nano Banana model. General-use Gemini models
  do not generate images. Do NOT use Imagen models (they are all shut down).
  [Migrate any Imagen code to use Gemini Nano Banana models.](https://firebase.google.com/docs/ai-logic/imagen-models-migration.md.txt)
  Every snippet below uses the placeholder `<latest_supported_image_model>`;
  replace it with an applicable Gemini Nano Banana model from the models page.
- **Response modality (required)**: The model must be configured with
  `responseModalities` in `generationConfig` that include `IMAGE`. Add `TEXT`
  only when you want interleaved text and images in the same response (the model
  then returns text parts and image parts in order); for image-only output
  request `IMAGE` alone.
- **Reading the result**: Generated images come back as inline data parts (PNG).
  Kotlin exposes them as `ImagePart` (a `Bitmap`) in
  `candidates.first().content.parts`.
- **Output size**: Set `imageConfig` inside `generationConfig` to choose an
  aspect ratio and image size. See
  [Configure image generation](https://firebase.google.com/docs/ai-logic/generate-images-gemini#configure-image-generation)
  for supported options and SDK syntax.
- **Input**: All Gemini Nano Banana models accept image input (for editing, and
  as reference images for objects, characters, or style). See
  [Use reference images](https://firebase.google.com/docs/ai-logic/generate-images-gemini#reference-images)
  for supported input options and limits.
- **Editing and iteration**: Pass the source image together with the text
  prompt. For iterative edits, use a chat session (`startChat()` /
  `sendMessage()`) with the same model configuration; follow-up turns do not
  need to resend the image.
- **Images are not guaranteed**: The model may answer with text only
  (`FinishReason` `NO_IMAGE`), especially for ambiguous prompts, or refuse an
  unsafe prompt (`FinishReason` `STOP`). On Android, `NO_IMAGE` throws
  `ResponseStoppedException` from `generateContent`. Ask for images explicitly
  ("generate an image", "update the image") and handle the no-image case in the
  UI.
- Grounding with Google Search and structured output are supported on some
  Gemini Nano Banana models; check the
  [official image generation guide](https://firebase.google.com/docs/ai-logic/generate-images-gemini.md.txt)
  for feature support.

## Android (Kotlin)

### Generate an image from text

Create the model with `ResponseModality.IMAGE`, call `generateContent` from a
coroutine (for example `lifecycleScope.launch`), and pick the `ImagePart` out of
the first candidate:

```kotlin
import android.graphics.Bitmap
import com.google.firebase.Firebase
import com.google.firebase.ai.ai
import com.google.firebase.ai.type.GenerativeBackend
import com.google.firebase.ai.type.ImagePart
import com.google.firebase.ai.type.ResponseModality
import com.google.firebase.ai.type.generationConfig

// Create a `GenerativeModel` instance with a Gemini model that supports image output.
// [AGENT] Replace "<latest_supported_image_model>" with the latest Nano Banana model from https://firebase.google.com/docs/ai-logic/models.md.txt (do not use deprecated models)
val model = Firebase.ai(backend = GenerativeBackend.googleAI()).generativeModel(
    modelName = "<latest_supported_image_model>",
    // Configure the model to respond with images only.
    generationConfig = generationConfig {
        responseModalities = listOf(ResponseModality.IMAGE)
    }
)

// Provide a text prompt instructing the model to generate an image
val prompt = "Generate an image of the Eiffel tower with fireworks in the background."

// To generate image output, call `generateContent` with the text input
val generatedImageAsBitmap: Bitmap? = model.generateContent(prompt)
    // Handle the generated image
    .candidates.firstOrNull()?.content?.parts?.filterIsInstance<ImagePart>()?.firstOrNull()?.image
```

### Edit an image

Send the source bitmap and the instruction in one `content { }` block, using the
same image-generation-capable `model`:

```kotlin
import android.graphics.BitmapFactory
import com.google.firebase.ai.type.content

// Provide an image for the model to edit
val bitmap = BitmapFactory.decodeResource(context.resources, R.drawable.scones)

// Provide a text prompt instructing the model to edit the image
val prompt = content {
    image(bitmap)
    text("Edit this image to make it look like a cartoon")
}

// To edit the image, call `generateContent` with the prompt (image and text input)
val generatedImageAsBitmap = model.generateContent(prompt)
    // Handle the generated image
    .candidates.firstOrNull()?.content?.parts?.filterIsInstance<ImagePart>()?.firstOrNull()?.image
```

## Troubleshooting

- **Response contains text but no image, or throws `NO_IMAGE`** (`FinishReason`
  is `NO_IMAGE`; throws `ResponseStoppedException` on Android): the prompt was
  ambiguous. Ask for image output explicitly ("generate an image", "provide
  images as you go along", "update the image") or retry.
- **Model refuses and returns only text** (`FinishReason` is `STOP`): the prompt
  was judged potentially unsafe; the model will not create the image.
- **No image parts and the model is a general-use Gemini model**: image
  generation is only supported by Gemini Nano Banana (image-generation) models.
  Pick an image model from the models page.
- **Billing or permission errors**: the Firebase project must be on the
  pay-as-you-go Blaze pricing plan for image generation, even with the Gemini
  Developer API.
- **`imageConfig` rejected or fails to compile**: Android uses strongly-typed
  constants (`AspectRatio`, `ImageSize`) rather than raw strings (see
  [Configure image generation](https://firebase.google.com/docs/ai-logic/generate-images-gemini#configure-image-generation)).
- **HTTP 413 when editing**: inline request data exceeded the request size
  limit; resize or compress the input image before sending it.
- **Generated text appears inside the image instead of as text**: ask for text
  output explicitly ("generate narrative text along with illustrations"). When
  an image must contain text, generate the text first, then the image.
