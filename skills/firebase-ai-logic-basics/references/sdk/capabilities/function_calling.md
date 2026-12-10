# Function Calling (Tools)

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
