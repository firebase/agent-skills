# Text Generation

Official documentation:
[Generate text using the Gemini API](https://firebase.google.com/docs/ai-logic/generate-text.md.txt)

Text generation is the most basic Firebase AI Logic capability: send a text-only
prompt to a Gemini model with `generateContent` and read the generated text from
the response. Reach for it whenever an app needs a single, complete answer
(summaries, rewrites, classification, Q&A). For incremental display see the
Streaming capability; for multi-turn conversations see the Chat capability.

Generation config (`GenerationConfig`) and safety settings apply to every
capability, not just text generation, so they are covered once in the
[Model Configuration & Safety Settings](../../../SKILL.md#model-configuration--safety-settings)
section of `SKILL.md`. Do **not** set unsupported sampling parameters
(`temperature`, `topP`, `topK`, `candidateCount`, `presencePenalty`,
`frequencyPenalty`); they cause unexpected behavior and, in some cases, HTTP 400
errors.

## Android (Kotlin)

Call `generativeModel` and use the suspend function `generateContent` from a
coroutine scope (such as `lifecycleScope`):

```kotlin
import com.google.firebase.Firebase
import com.google.firebase.ai.ai
import com.google.firebase.ai.type.GenerativeBackend

// [AGENT] Replace "<latest_supported_model>" with the latest model applicable for the use case from https://firebase.google.com/docs/ai-logic/models.md.txt (do not use deprecated models)
val model = Firebase.ai(backend = GenerativeBackend.googleAI()).generativeModel(
    modelName = "<latest_supported_model>"
)

// Generate content
lifecycleScope.launch {
    try {
        val response = model.generateContent("Write a story about a magic backpack.")
        Log.d(TAG, "Response: ${response.text}")
    } catch (e: Exception) {
        Log.e(TAG, "Error generating content", e)
    }
}
```

## Troubleshooting

- **HTTP 400 or unexpected behavior from `GenerationConfig`.** Remove any
  unsupported sampling parameters (`temperature`, `topP`, `topK`,
  `candidateCount`, `presencePenalty`, `frequencyPenalty`); do not set them.
- **Blocked or truncated response (thrown exception).** Android throws
  `PromptBlockedException` or `ResponseStoppedException` from `generateContent`
  itself, for any finish reason other than `STOP` (including `MAX_TOKENS`). A
  `?:` fallback on `text` therefore never handles a block; wrap the call in
  `try` / `catch`. Inspect `promptFeedback.blockReason` on the response and
  `finishReason` on the first candidate, then rewrite the prompt.
