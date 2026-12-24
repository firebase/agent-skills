# Streaming Responses

See the
[Stream the response](https://firebase.google.com/docs/ai-logic/generate-text.md.txt)
guide for full details.

Streaming returns the model's output as a sequence of partial responses instead
of one complete response, so the UI can start rendering text while the model is
still generating (the familiar "typing" effect). Reach for it whenever a user is
waiting on screen for a long answer; perceived latency drops sharply even though
the total generation time is the same. Call `generateContentStream` instead of
`generateContent` — the prompt, model, generation config and safety settings are
otherwise identical to plain text generation.

## Configuration

Each item yielded by the stream is a partial `GenerateContentResponse` whose
`text` holds only the newly generated tokens; append the chunks in order to
build the full answer. A chunk's `text` is nullable on Android, so guard against
`null` before appending. `candidateCount` is not applicable when streaming.

Streaming also works for multimodal input: pass the same file parts (image,
audio, video, PDF) you would give `generateContent` to `generateContentStream`.
Chat sessions stream the same way through `sendMessageStream` on the chat
object, which keeps history exactly like `sendMessage`; see the
[Chat capability](chat.md) for the full chat examples.

## Android (Kotlin)

`generateContentStream` returns a Kotlin `Flow`; collect it from a coroutine
scope and update the UI on each chunk (append `chunk.text ?: ""` to a string if
you also need the complete answer):

```kotlin
lifecycleScope.launch {
    model.generateContentStream("Tell me a long story.")
        .collect { chunk ->
            // `text` is null for non-text chunks, so guard before appending.
            chunk.text?.let { print(it) } // Update UI incrementally
        }
}
```

For a multi-turn chat session, call `chat.sendMessageStream(...)`:

```kotlin
val chat = model.startChat()
lifecycleScope.launch {
    chat.sendMessageStream("Tell me a long story.")
        .collect { chunk ->
            chunk.text?.let { print(it) } // Update UI incrementally
        }
}
```

## Troubleshooting

- **Nothing renders until the end.** Update the UI inside the loop body (per
  chunk), not after the loop. Collect the `Flow` from a UI-bound scope such as
  `lifecycleScope` or `viewModelScope`.
- **`null` appended to the text.** `chunk.text` is nullable in Kotlin; use
  `chunk.text ?: ""` before concatenating.
- **Request fails after adding `candidateCount`.** `candidateCount` is not
  applicable to `generateContentStream`; remove it from the `GenerationConfig`.
