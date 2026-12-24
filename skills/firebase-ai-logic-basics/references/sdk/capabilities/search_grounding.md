# Grounding with Google Search

See the
[Grounding with Google Search](https://firebase.google.com/docs/ai-logic/grounding-google-search.md.txt)
guide for full details.

Grounding with Google Search connects a Gemini model to real-time, publicly
available web content, so it can answer questions about recent events, reduce
hallucinations by basing responses on real-world information, and cite
verifiable sources beyond its knowledge cutoff. Reach for it when a response
must be current or must show its sources (news, prices, schedules, "who won",
region-specific facts). You enable it by adding the built-in Google Search tool
to the model; the model then decides per request whether to search, runs the
queries, and returns a "grounded result" whose Search Suggestions and sources
(from `groundingMetadata`) you are **required** to display in your UI.

## Configuration

- **Provider and models**: available with the Gemini Developer API and the Agent
  Platform Gemini API (formerly branded Vertex AI). Check the
  [supported models list](https://firebase.google.com/docs/ai-logic/grounding-google-search#supported-models)
  and [the models list](https://firebase.google.com/docs/ai-logic/models.md.txt)
  to pick a supported model (do not use deprecated models).
- **Enabling it**: pass `Tool.googleSearch()` in the model's `tools` when you
  create the `GenerativeModel`. No other request changes are needed.
- **The model decides**: providing the tool does not force a search. If the
  model answers without searching, the response has no `groundingMetadata` and
  is *not* a grounded result.
- **What comes back**: a grounded result's candidate carries a
  `groundingMetadata` object with:
  - `webSearchQueries` — the queries the model sent to Google Search (useful for
    debugging).
  - `searchEntryPoint.renderedContent` — ready-made HTML and CSS for the "Google
    Search Suggestions" widget. It adapts to light/dark mode via
    `@media(prefers-color-scheme)`; render it as-is in a `WebView`.
  - `groundingChunks` — the web sources (`web.uri`, `web.title`).
  - `groundingSupports` — links text `segment`s (`startIndex`/`endIndex`) to
    `groundingChunkIndices`, for building inline citations.

> [!WARNING] **Display requirements** If a response contains Google Search
> Suggestions (`searchEntryPoint` is present), it is a grounded result and you
> are **required** to display the Google Search Suggestions from
> `renderedContent` and the sources from `groundingChunks` / `groundingSupports`
> in your UI. Follow the Firebase AI Logic display and usage requirements for
> your backend provider:
>
> - [Gemini Developer API display requirements](https://firebase.google.com/docs/ai-logic/grounding-google-search?api=dev#use-and-display-grounded-result)
> - [Agent Platform Gemini API display requirements](https://firebase.google.com/docs/ai-logic/grounding-google-search?api=vertex#use-and-display-grounded-result)

A trimmed grounded result looks like this:

```json
{
  "candidates": [{
    "content": {
      "parts": [{ "text": "Spain won Euro 2024, defeating England 2-1 ..." }],
      "role": "model"
    },
    "groundingMetadata": {
      "webSearchQueries": ["UEFA Euro 2024 winner", "who won euro 2024"],
      "searchEntryPoint": {
        "renderedContent": "<!-- HTML and CSS for the search widget -->"
      },
      "groundingChunks": [
        { "web": { "uri": "https://vertexaisearch.cloud.google.com.....",
                   "title": "aljazeera.com" } },
        { "web": { "uri": "https://vertexaisearch.cloud.google.com.....",
                   "title": "uefa.com" } }
      ],
      "groundingSupports": [
        { "segment": { "startIndex": 0, "endIndex": 85,
                       "text": "Spain won Euro 2024, defeatin..." },
          "groundingChunkIndices": [0] },
        { "segment": { "startIndex": 86, "endIndex": 210,
                       "text": "This victory marks Spain's..." },
          "groundingChunkIndices": [0, 1] }
      ]
    }
  }]
}
```

The sample below is the *generalized* pattern from the official guide: create
the model with the search tool, generate, read the text, then read
`groundingMetadata` and surface both the Search Suggestions and the sources. It
is your responsibility to make the final UI compliant.

## Android (Kotlin)

Pass `Tool.googleSearch()` in `tools`. `generateContent` is a suspend function
and must be called from a coroutine scope. Show `renderedContent` in a
`WebView`.

```kotlin
import com.google.firebase.Firebase
import com.google.firebase.ai.ai
import com.google.firebase.ai.type.GenerativeBackend
import com.google.firebase.ai.type.Tool

// [AGENT] Replace "<latest_supported_model>" with the latest model applicable for the use case from https://firebase.google.com/docs/ai-logic/models.md.txt (do not use deprecated models)
val model = Firebase.ai(backend = GenerativeBackend.googleAI()).generativeModel(
    modelName = "<latest_supported_model>",
    // Provide Google Search as a tool that the model can use to generate its response
    tools = listOf(Tool.googleSearch())
)

val response = model.generateContent("Who won the euro 2024?")

// Get the model's response
val text = response.text

// Get the grounding metadata
val groundingMetadata = response.candidates.firstOrNull()?.groundingMetadata

// REQUIRED - display Google Search suggestions
// (renderedContent contains HTML and CSS for the search widget)
val renderedContent = groundingMetadata?.searchEntryPoint?.renderedContent
if (renderedContent != null) {
    // TODO(developer): Display Google Search suggestions using a WebView
}

// REQUIRED - display sources
groundingMetadata?.groundingChunks?.forEach { chunk ->
    val title = chunk.web?.title  // for example, "uefa.com"
    val uri = chunk.web?.uri  // for example, "https://vertexaisearch.cloud.google.com..."
    // TODO(developer): show source in the UI
}
```

## Troubleshooting

- **`groundingMetadata` is null.** The model chose not to search for that
  prompt; the answer is not a grounded result and there is nothing to display.
  Do not assume every response with the tool enabled is grounded.
- **The Search Suggestions widget looks wrong.** Render `renderedContent`
  unmodified (its HTML and CSS are the compliant styling) in a `WebView`; do not
  restyle it or extract only the text.
