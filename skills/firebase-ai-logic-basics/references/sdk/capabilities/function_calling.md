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

The round trip works as follows:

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
  declaration's `optionalParameters` list.
- Nested objects are declared with `Schema.obj`; the official guide's
  `fetchWeather` sample shows a nested `location` object.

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

## Troubleshooting

- **`response.text` is empty/null on the first turn.** That is expected when the
  model chose to call a function: the turn contains `functionCalls` instead of
  text. Execute the call and send the `FunctionResponse` part back; the text
  arrives in the follow-up response.
- **The model never calls the function.** Improve the function and parameter
  descriptions (along with the function and parameter names and types, they are
  all the model sees), or force a call by setting the function calling mode to
  `ANY` in the tool config.
- **`Unresolved reference: JsonObject` / `jsonPrimitive`.** The `firebase-ai`
  artifact only pulls `kotlinx-serialization-json` in at runtime. Add
  `org.jetbrains.kotlinx:kotlinx-serialization-json` as an `implementation`
  dependency of your app module to compile the samples above.
- **Schema rejected by the API.** Remove unsupported schema attributes (see the
  [official function calling guide](https://firebase.google.com/docs/ai-logic/function-calling.md.txt))
  and declare optional fields through `optionalParameters` instead.
