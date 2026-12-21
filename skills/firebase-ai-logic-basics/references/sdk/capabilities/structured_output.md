# Structured Output (JSON)

See the
[Generate structured output (JSON and enums)](https://firebase.google.com/docs/ai-logic/generate-structured-output.md.txt)
guide for full details.

The Gemini API returns unstructured text by default. When your app needs to
parse the response (render it in a list, store it, hand it to another step),
define a *response schema* and set the response MIME type to `application/json`
so the model always returns JSON that conforms to the schema. This is sometimes
called "JSON mode" or "controlled generation". It works with text-only prompts
and with multimodal requests (images, audio, video, PDF input), and the same
mechanism with `text/x.enum` constrains classification tasks to a fixed set of
labels. Supported by the general-use Gemini models; check
[the models list](https://firebase.google.com/docs/ai-logic/models.md.txt).

## Configuration

- **Where it goes**: both `responseMimeType` and `responseSchema` are fields of
  the model's generation config, set when you create the `GenerativeModel`.
  Setting a `responseSchema` requires a compatible `responseMimeType`.
- **Supported MIME types**:
  - `application/json` — output JSON as defined in the response schema.
  - `text/x.enum` — output a single plain-text enum value from the schema
    (useful for classification). Do not JSON-parse this response.
- **Building a schema**: use the SDK's `Schema` helpers rather than raw JSON.
  The Android SDK offers object, array, string, integer, floating-point, boolean
  and enum builders (`Schema.obj`, `Schema.array`, `Schema.string`,
  `Schema.integer`, `Schema.double`, `Schema.boolean`, `Schema.enumeration`).
  Each builder accepts an optional `description` — use clear field names and
  descriptions, because the model uses them together with your prompt to decide
  what to put in each field.
- **Optional properties**: with the Firebase AI Logic SDK **all properties are
  required by default** unless you list them in the object's
  `optionalProperties` list (the model may then fill or skip them). This is the
  opposite of the default when calling the Gemini API directly or via its server
  SDKs.
- **Supported schema fields**: the model silently ignores schema fields it
  doesn't support, so validate the parsed JSON in code instead of relying on
  extra constraints. See the
  [official structured output guide](https://firebase.google.com/docs/ai-logic/generate-structured-output.md.txt)
  for the supported schema fields and JSON Schema options.
- **Limits**: the response schema counts toward the model's input token limit,
  so keep schemas as small as the task allows.
- **Parsing**: the model's reply arrives as a JSON string in the response
  `text`; parse it with a Kotlin/Android JSON library (`org.json` or
  `kotlinx.serialization`).

The sample below uses the schema from the official guide: an object with a
`characters` array, where each character has a `name`, `age`, `species` and an
optional `accessory` enum.

## Android (Kotlin)

Build the schema with `Schema.obj` / `Schema.array` / `Schema.enumeration`, then
pass it in `generationConfig { }`. `generateContent` is a suspend function and
must be called from a coroutine scope.

```kotlin
import com.google.firebase.Firebase
import com.google.firebase.ai.ai
import com.google.firebase.ai.type.GenerativeBackend
import com.google.firebase.ai.type.Schema
import com.google.firebase.ai.type.generationConfig
import org.json.JSONObject

// Provide a JSON schema object using a standard format.
// Later, pass this schema object into `responseSchema` in the generation config.
val jsonSchema = Schema.obj(
    mapOf("characters" to Schema.array(
        Schema.obj(
            mapOf(
                "name" to Schema.string(),
                "age" to Schema.integer(),
                "species" to Schema.string(),
                "accessory" to Schema.enumeration(listOf("hat", "belt", "shoes")),
            ),
            optionalProperties = listOf("accessory")
        )
    ))
)

// [AGENT] Replace "<latest_supported_model>" with the latest model applicable for the use case from https://firebase.google.com/docs/ai-logic/models.md.txt (do not use deprecated models)
val model = Firebase.ai(backend = GenerativeBackend.googleAI()).generativeModel(
    modelName = "<latest_supported_model>",
    // In the generation config, set the `responseMimeType` to `application/json`
    // and pass the JSON schema object into `responseSchema`.
    generationConfig = generationConfig {
        responseMimeType = "application/json"
        responseSchema = jsonSchema
    })

val prompt = "For use in a children's card game, generate 10 animal-based characters."
val response = model.generateContent(prompt)

// `response.text` is a JSON string that conforms to the schema.
val characters = JSONObject(response.text ?: "{}").getJSONArray("characters")
```

## Troubleshooting

- **The model omits a field or returns extra ones.** All properties are required
  unless listed in `optionalProperties`; the model silently ignores unsupported
  schema fields, so express constraints with supported fields and clear
  descriptions (see the
  [official structured output guide](https://firebase.google.com/docs/ai-logic/generate-structured-output.md.txt)).
- **Error when `optionalProperties` references an unknown key.** `Schema.obj`
  throws `IllegalArgumentException` if any name in `optionalProperties` does not
  exist in `properties` — put `optionalProperties` on the object that directly
  owns the field.
- **Parsing fails on a `text/x.enum` response.** That MIME type returns a bare
  enum string (for example `comedy`), not JSON; read `response.text` directly.
- **Request rejected after adding a schema.** `responseSchema` requires a
  compatible `responseMimeType` (`application/json` or `text/x.enum`) in the
  same generation config.
