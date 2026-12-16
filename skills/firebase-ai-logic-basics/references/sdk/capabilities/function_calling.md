# Function Calling (Tools)

See the
[Call functions using the Gemini API](https://firebase.google.com/docs/ai-logic/function-calling.md.txt)
guide for full details.

Define functions that the model can request to execute to interact with external
systems. Function calling (also called *tool use*) lets a Gemini model overcome
stale training data and its inability to query or modify external data: you
describe your app's functions to the model, the model replies with structured
arguments when it wants one called, your app executes the function, and you send
the result back so the model can write its final answer. Function calling
requires a multi-turn chat session to handle the back-and-forth execution. Use
it whenever the answer depends on live data (prices, weather, inventory), a
database lookup, or an action in your app.

## Configuration

The round trip is the same on every platform:

1. **Write the function** in your app (call an API, query a database, compute a
   value). The function should return a JSON-like map.
1. **Declare the function** with a `FunctionDeclaration` (name, description,
   parameter schema). Put as much detail as possible in the descriptions; the
   model uses them to decide which function to call and how to fill the
   arguments.
1. **Pass the declaration as a tool** when creating the model.
1. **Send the prompt in a chat session** and inspect the response's
   `functionCalls`. *The model never calls your function directly* — it returns
   the function name plus structured arguments, and your app calls and runs the
   function.
1. **Send a `FunctionResponse` part back to the model** (role `user`) containing
   your function's output. The model then generates its final natural-language
   response based on the response from the function.

Schema rules for the parameter declaration:

- Schemas follow a subset of OpenAPI; see the
  [official function calling guide](https://firebase.google.com/docs/ai-logic/function-calling.md.txt)
  for the supported and unsupported schema attributes.
- **All parameters are required by default.** Mark optional ones in the
  declaration's `optionalParameters` list on Android, iOS, and Flutter, or in
  `optionalProperties` on
  `Schema.object({ properties: {...}, optionalProperties: [...] })` on Web
  (`firebase/ai` does not have `optionalParameters`, and passing
  `optionalParameters` to `Schema.object()` sends an invalid key to the API).
- Nested objects are declared with `Schema.obj` (Kotlin), `.object(properties:)`
  (Swift) or `Schema.object` (Dart, Web); the official guide's `fetchWeather`
  sample shows a nested `location` object.

Behavior your app must accommodate:

- The model may ask for **another call** (same or different function) after
  receiving a result, and may ask for **several calls at once** (parallel
  function calling). Loop until the response contains no function calls, and
  return a response part for every call.
- You can constrain the model with a tool config (**function calling mode**):
  `AUTO` (default — model chooses between text and a call), `ANY` (forced
  function calling; optionally restrict to `allowedFunctionNames`), or `NONE`.
- Function calling is supported by the general-use Gemini models; see
  https://firebase.google.com/docs/ai-logic/function-calling.md.txt for the
  current model list and the details of `toolConfig`.

This file uses one `fetchWeather(city, date)` example on every platform so the
flow is identical across Android, iOS, Flutter, and Web.

## Android (Kotlin)

Function arguments arrive as `Map<String, JsonElement>` and the function result
is returned as a `kotlinx.serialization` `JsonObject` (add
`org.jetbrains.kotlinx:kotlinx-serialization-json` using the latest version from
Maven Central in `app/build.gradle.kts` if not already present):

```kotlin
import com.google.firebase.Firebase
import com.google.firebase.ai.ai
import com.google.firebase.ai.type.FunctionDeclaration
import com.google.firebase.ai.type.FunctionResponsePart
import com.google.firebase.ai.type.GenerativeBackend
import com.google.firebase.ai.type.Schema
import com.google.firebase.ai.type.Tool
import com.google.firebase.ai.type.content
import kotlinx.serialization.json.JsonObject
import kotlinx.serialization.json.JsonPrimitive
import kotlinx.serialization.json.jsonPrimitive

// Step 1: the app-side function the model can ask you to run.
suspend fun fetchWeather(city: String, date: String): JsonObject {
    // TODO(developer): Call a real weather API. Hardcoded for demo purposes.
    return JsonObject(
        mapOf(
            "city" to JsonPrimitive(city),
            "date" to JsonPrimitive(date),
            "tempC" to JsonPrimitive(22),
            "conditions" to JsonPrimitive("Sunny"),
        )
    )
}

// Step 2: describe the function to the model.
val fetchWeatherTool = FunctionDeclaration(
    "fetchWeather",
    "Get the weather conditions for a given city on a given date.",
    mapOf(
        "city" to Schema.string("The city and state/country, e.g. Boston, MA"),
        "date" to Schema.string("The date to fetch weather for, in YYYY-MM-DD format"),
    ),
)

// Step 3: provide the declaration when creating the model.
// [AGENT] Replace "<latest_supported_model>" with the latest model applicable for the use case from https://firebase.google.com/docs/ai-logic/models.md.txt (do not use deprecated models)
val model = Firebase.ai(backend = GenerativeBackend.googleAI()).generativeModel(
    modelName = "<latest_supported_model>",
    tools = listOf(Tool.functionDeclarations(listOf(fetchWeatherTool)))
)

lifecycleScope.launch {
    // Step 4: send the prompt in a chat session and run any requested call(s).
    val chat = model.startChat()
    val result = chat.sendMessage("What was the weather in Boston on October 17, 2024?")

    val functionCalls = result.functionCalls.filter { it.name == "fetchWeather" }
    if (functionCalls.isNotEmpty()) {
        val responseParts = functionCalls.map { call ->
            val city = call.args["city"]?.jsonPrimitive?.content ?: ""
            val date = call.args["date"]?.jsonPrimitive?.content ?: ""
            FunctionResponsePart(call.name, fetchWeather(city, date), call.id)
        }

        // Step 5: return all function response parts in a single turn.
        val finalResponse = chat.sendMessage(content("user") {
            responseParts.forEach { part(it) }
        })
        Log.d(TAG, finalResponse.text ?: "No text in response")
    }
}
```

## iOS (Swift)

Function arguments arrive as a `JSONObject` (`[String: JSONValue]`), so pattern
match on the expected case; the function result is also a `JSONObject`:

```swift
import FirebaseAILogic

// Step 1: the app-side function the model can ask you to run.
func fetchWeather(city: String, date: String) -> JSONObject {
  // TODO(developer): Call a real weather API. Hardcoded for demo purposes.
  return [
    "city": .string(city),
    "date": .string(date),
    "tempC": .number(22),
    "conditions": .string("Sunny")
  ]
}

// Step 2: describe the function to the model.
let fetchWeatherDeclaration = FunctionDeclaration(
  name: "fetchWeather",
  description: "Get the weather conditions for a given city on a given date.",
  parameters: [
    "city": .string(
      description: "The city and state/country, e.g. Boston, MA"
    ),
    "date": .string(
      description: "The date to fetch weather for, in YYYY-MM-DD format"
    )
  ]
)

// Step 3: provide the declaration when creating the model.
// [AGENT] Replace "<latest_supported_model>" with the latest model applicable for the use case from https://firebase.google.com/docs/ai-logic/models.md.txt (do not use deprecated models)
let model = FirebaseAI.firebaseAI(backend: .googleAI()).generativeModel(
  modelName: "<latest_supported_model>",
  tools: [.functionDeclarations([fetchWeatherDeclaration])]
)

// Step 4: in your task, send the prompt in a chat session and run any requested call.
let chat = model.startChat()
let response = try await chat.sendMessage("What was the weather in Boston on October 17, 2024?")

var functionResponses = [FunctionResponsePart]()
for functionCall in response.functionCalls {
  print("Model requested function: \(functionCall.name) with args: \(functionCall.args)")
  if functionCall.name == "fetchWeather" {
    // TODO(developer): Handle invalid arguments.
    guard case let .string(city) = functionCall.args["city"],
          case let .string(date) = functionCall.args["date"] else {
      fatalError("Missing or invalid 'city' or 'date' argument in function call.")
    }
    functionResponses.append(FunctionResponsePart(
      name: functionCall.name,
      response: fetchWeather(city: city, date: date)
    ))
  }
  // TODO(developer): Handle other potential function calls, if any.
}

// Step 5: return the result(s) so the model can write its final answer.
let finalResponse = try await chat.sendMessage(
  [ModelContent(role: "user", parts: functionResponses)]
)
print(finalResponse.text ?? "No text in response.")
```

> [!WARNING] **`Tool` was renamed in Firebase iOS SDK 13.0.0.** The top-level
> `Tool` type is now `GenerativeModel.Tool`, so
> `let tool = Tool.functionDeclarations([...])` no longer compiles. Pass the
> array literal `tools: [.functionDeclarations([...])]` as above; it works on
> both old and new SDK versions.

## Flutter (Dart)

Function arguments arrive as `Map<String, Object?>` on `functionCall.args`, and
`Content.functionResponses` (or `Content.functionResponse` for a single call)
wraps your results for the follow-up turn:

```dart
import 'package:firebase_ai/firebase_ai.dart';

// Step 1: the app-side function the model can ask you to run.
Future<Map<String, Object?>> fetchWeather(String city, String date) async {
  // TODO(developer): Call a real weather API. Hardcoded for demo purposes.
  return {'city': city, 'date': date, 'tempC': 22, 'conditions': 'Sunny'};
}

// Step 2: describe the function to the model.
final fetchWeatherTool = FunctionDeclaration(
  'fetchWeather',
  'Get the weather conditions for a given city on a given date.',
  parameters: {
    'city': Schema.string(description: 'The city and state/country, e.g. Boston, MA'),
    'date': Schema.string(description: 'The date to fetch weather for, in YYYY-MM-DD format'),
  },
);

// Step 3: provide the declaration when creating the model.
// [AGENT] Replace '<latest_supported_model>' with the latest model applicable for the use case from https://firebase.google.com/docs/ai-logic/models.md.txt (do not use deprecated models)
final model = FirebaseAI.googleAI().generativeModel(
  model: '<latest_supported_model>',
  tools: [Tool.functionDeclarations([fetchWeatherTool])],
);

Future<String> askWeather() async {
  // Step 4: send the prompt in a chat session and run any requested call(s).
  final chat = model.startChat();
  var response = await chat.sendMessage(
    Content.text('What was the weather in Boston on October 17, 2024?'),
  );

  final functionResponses = <FunctionResponse>[];
  for (final functionCall in response.functionCalls) {
    if (functionCall.name == 'fetchWeather') {
      final city = functionCall.args['city'] as String? ?? '';
      final date = functionCall.args['date'] as String? ?? '';
      final functionResult = await fetchWeather(city, date);
      functionResponses.add(
        FunctionResponse(functionCall.name, functionResult, id: functionCall.id),
      );
    }
  }

  // Step 5: return all function results in a single turn so the model can write its final answer.
  if (functionResponses.isNotEmpty) {
    response = await chat.sendMessage(
      Content.functionResponses(functionResponses),
    );
  }
  return response.text ?? 'No text in response';
}
```

## Web (JavaScript)

Declare the tool as a plain object with a `functionDeclarations` array (use the
`Schema` helpers for the parameters), read `functionCalls()` from the response,
and send the `functionResponse` part(s) back in a single turn:

```javascript
import { getAI, getGenerativeModel, GoogleAIBackend, Schema } from "firebase/ai";

// Step 1: the app-side function the model can ask you to run.
async function fetchWeather({ city, date }) {
  // TODO(developer): Call a real weather API. Hardcoded for demo purposes.
  return { city, date, tempC: 22, conditions: "Sunny" };
}

// Step 2: describe the function to the model.
const fetchWeatherTool = {
  functionDeclarations: [
    {
      name: "fetchWeather",
      description: "Get the weather conditions for a given city on a given date.",
      parameters: Schema.object({
        properties: {
          city: Schema.string({ description: "The city and state/country, e.g. Boston, MA" }),
          date: Schema.string({ description: "The date to fetch weather for, in YYYY-MM-DD format" }),
        },
      }),
    },
  ],
};

// Step 3: provide the declaration when creating the model.
// Initialize the Gemini Developer API backend service.
const ai = getAI(app, { backend: new GoogleAIBackend() });
// [AGENT] Replace "<latest_supported_model>" with the latest model applicable for the use case from https://firebase.google.com/docs/ai-logic/models.md.txt (do not use deprecated models)
const model = getGenerativeModel(ai, {
  model: "<latest_supported_model>",
  tools: [fetchWeatherTool],
});

async function askWeather() {
  // Step 4: send the prompt in a chat session and run any requested call(s).
  const chat = model.startChat();
  let result = await chat.sendMessage("What was the weather in Boston on October 17, 2024?");

  const functionResponses = [];
  for (const call of result.response.functionCalls() ?? []) {
    if (call.name === "fetchWeather") {
      const functionResult = await fetchWeather(call.args);
      functionResponses.push({
        type: "functionResponse",
        functionResponse: { id: call.id, name: call.name, response: functionResult },
      });
    }
  }

  // Step 5: return all function results in a single turn so the model can write its final answer.
  if (functionResponses.length > 0) {
    result = await chat.sendMessage(functionResponses);
  }
  return result.response.text();
}
```

## Troubleshooting

- **`response.text` is empty/nil on the first turn.** That is expected when the
  model chose to call a function: the turn contains `functionCalls` instead of
  text. Execute the call and send the `FunctionResponse` part back; the text
  arrives in the follow-up response.
- **The model never calls the function.** Improve the function and parameter
  descriptions (along with the function and parameter names and types, they are
  all the model sees), or force a call by setting the function calling mode to
  `ANY` in the tool config.
- **Android: `Unresolved reference: JsonObject` / `jsonPrimitive`.** The
  `firebase-ai` artifact only pulls `kotlinx-serialization-json` in at runtime.
  Add `org.jetbrains.kotlinx:kotlinx-serialization-json` as an `implementation`
  dependency of your app module to compile the samples above.
- **iOS: `Tool` errors after upgrading to Firebase iOS SDK 13+.** `Tool` was
  renamed to `GenerativeModel.Tool` (to avoid clashing with Foundation Models'
  `Tool`), so you'll see `Cannot find 'Tool' in scope` (or a type error if
  `FoundationModels` is imported). Use `tools: [.functionDeclarations([...])]`
  or `GenerativeModel.Tool`.
- **Schema rejected by the API.** Remove unsupported schema attributes (see the
  [official function calling guide](https://firebase.google.com/docs/ai-logic/function-calling.md.txt))
  and declare optional fields through `optionalParameters` (Android, iOS,
  Flutter) or `Schema.object({ properties, optionalProperties })` (Web) instead.
