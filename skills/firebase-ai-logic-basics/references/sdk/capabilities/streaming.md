# Streaming Responses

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

## iOS (Swift)

`generateContentStream` returns an `AsyncThrowingStream`; iterate it with
`for try await`. The call itself is marked `throws` but is not `async`, so the
`try` sits before `model.generateContentStream` and the `await` on the loop:

```swift
import FirebaseAILogic

// [AGENT] Replace "<latest_supported_model>" with the latest model applicable for the use case from https://firebase.google.com/docs/ai-logic/models.md.txt (do not use deprecated models)
let model = FirebaseAI.firebaseAI(backend: .googleAI()).generativeModel(modelName: "<latest_supported_model>")

// Provide a prompt that contains text
let prompt = "Write a story about a magic backpack."
// To stream generated text output, call generateContentStream with the text input
let contentStream = try model.generateContentStream(prompt)
for try await chunk in contentStream {
  if let text = chunk.text {
    print(text) // Update UI incrementally
  }
}
```

For a multi-turn chat session, call `chat.sendMessageStream(...)`:

```swift
let chat = model.startChat()
let contentStream = try chat.sendMessageStream("Tell me a long story.")
for try await chunk in contentStream {
  if let text = chunk.text {
    print(text) // Update UI incrementally
  }
}
```

## Flutter (Dart)

`generateContentStream` returns a Dart `Stream<GenerateContentResponse>`;
consume it with `await for`:

```dart
import 'package:firebase_ai/firebase_ai.dart';

// [AGENT] Replace '<latest_supported_model>' with the latest model applicable for the use case from https://firebase.google.com/docs/ai-logic/models.md.txt (do not use deprecated models)
final model = FirebaseAI.googleAI().generativeModel(model: '<latest_supported_model>');

// Provide a prompt that contains text
final prompt = [Content.text('Write a story about a magic backpack.')];
// To stream generated text output, call generateContentStream with the text input
final response = model.generateContentStream(prompt);
await for (final chunk in response) {
  // `text` is null for non-text chunks, so guard before appending.
  final text = chunk.text;
  if (text != null) print(text); // Update UI incrementally
}
```

For a multi-turn chat session, call `chat.sendMessageStream(...)`:

```dart
final chat = model.startChat();
final chatStream = chat.sendMessageStream(Content.text('Tell me a long story.'));
await for (final chunk in chatStream) {
  final text = chunk.text;
  if (text != null) print(text); // Update UI incrementally
}
```

## Web (JavaScript)

For real-time UI updates (like a typing effect), `generateContentStream`
resolves to a result whose `stream` is an async iterable of chunks; read each
chunk's `text()`. After the loop, `await result.response` gives the aggregated
final response if you also need the complete text:

```javascript
import { getAI, getGenerativeModel, GoogleAIBackend } from "firebase/ai";

// Initialize the Gemini Developer API backend service.
const ai = getAI(app, { backend: new GoogleAIBackend() });

// [AGENT] Replace "<latest_supported_model>" with the latest model applicable for the use case from https://firebase.google.com/docs/ai-logic/models.md.txt (do not use deprecated models)
const model = getGenerativeModel(ai, { model: "<latest_supported_model>" });

async function streamResponse(prompt) {
  const result = await model.generateContentStream(prompt);
  for await (const chunk of result.stream) {
    const chunkText = chunk.text();
    console.log("Stream chunk:", chunkText);
    // Update UI here
  }
}
```

For a multi-turn chat session, call `chat.sendMessageStream(...)`:

```javascript
const chat = model.startChat();
const result = await chat.sendMessageStream("Tell me a long story.");
for await (const chunk of result.stream) {
  const chunkText = chunk.text();
  console.log("Stream chunk:", chunkText); // Update UI incrementally
}
```
