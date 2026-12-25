---
name: apple-foundation-models
description: Use when integrating Apple's on-device LLM via the FoundationModels framework (iOS 26+). Covers SystemLanguageModel availability cases, LanguageModelSession, @Generable/@Guide guided generation, snapshot streaming, tool calling, context limits (4K on iOS 26, 4K/8K on iOS 27), and iOS 27 image input, error types and Private Cloud Compute.
---

# Apple FoundationModels (on-device LLM, iOS 26+)

The FoundationModels framework runs Apple Intelligence's language model on-device through `SystemLanguageModel`: no network, no data leaving the device (iOS 27 also adds server models, see below). Key constraints: availability depends on device eligibility and user settings, and the context window covers instructions, prompts, tool definitions, schemas and output combined — chunk larger inputs across sessions.

| OS | On-device context window |
|----|--------------------------|
| iOS/macOS/visionOS 26.x | 4,096 tokens |
| 27.0 - 27.1 | 4K for AFM 3 Core; 8K for AFM 3 Core Advanced (e.g. A19 Pro, M3+ with 12GB+) |
| 27.2+ | 8K for AFM 3 Core on A17 Pro, A18, A19 and M2+; 4K on M1 |

Read `SystemLanguageModel.default.contextSize` at runtime (back-deployed to 26.0) instead of hardcoding; `tokenCount(for:)` (26.4+) measures usage.

## Availability

Check `SystemLanguageModel.default.availability` before creating a session; every unavailability case is reachable in the field (`.appleIntelligenceNotEnabled` only on 26.x; on 27+ Apple Intelligence is on by default and cannot be turned off):

```swift
struct GenerativeView: View {
    private var model = SystemLanguageModel.default

    var body: some View {
        switch model.availability {
        case .available:
            ContentView()
        case .unavailable(.deviceNotEligible):
            Text("Device not eligible for Apple Intelligence")
        case .unavailable(.appleIntelligenceNotEnabled):
            Text("Please enable Apple Intelligence in Settings")
        case .unavailable(.modelNotReady):
            Text("Model is downloading or not ready")
        case .unavailable(let other):
            Text("Model unavailable: \(other)")
        }
    }
}
```

## LanguageModelSession

```swift
// Single-turn: new session each time
let session = LanguageModelSession()
let response = try await session.respond(to: "What's a good month to visit Paris?")
print(response.content)

// Multi-turn: reuse the session; it keeps conversation context
let session = LanguageModelSession(instructions: """
    You are a cooking assistant.
    Provide recipe suggestions based on ingredients.
    Keep suggestions brief and practical.
    """)
let first = try await session.respond(to: "I have chicken and rice")
let followUp = try await session.respond(to: "What about a vegetarian option?")
```

- The result is on `response.content` — there is no `.output` property; that is a common wrong guess.
- `instructions` take priority over prompts; use them for role, task, style, and safety framing.
- A session handles one request at a time — check `session.isResponding` before sending another, or create multiple sessions for concurrency.
- `GenerationOptions(temperature:)` tunes creativity (higher = more creative).

## Guided generation with @Generable

Generate typed Swift values instead of parsing strings:

```swift
@Generable(description: "Basic profile information about a cat")
struct CatProfile {
    var name: String

    @Guide(description: "The age of the cat", .range(0...20))
    var age: Int

    @Guide(description: "A one sentence profile about the cat's personality")
    var profile: String
}

let response = try await session.respond(
    to: "Generate a cute rescue cat",
    generating: CatProfile.self
)
print(response.content.name)   // typed access
```

`@Guide` constraints:
- `.range(0...20)` — numeric range
- `.count(3)` — array element count
- `description:` — semantic guidance

The macro also generates a `PartiallyGenerated` companion type used for streaming.

## Snapshot streaming

Streaming yields snapshots, not deltas: each element is a `ResponseStream.Snapshot` whose `content` is a complete partial state of the value, with all properties Optional (`TripIdeas.PartiallyGenerated`).

```swift
@Generable
struct TripIdeas {
    @Guide(description: "Ideas for upcoming trips")
    var ideas: [String]
}

let stream = session.streamResponse(
    to: "What are some exciting trip ideas?",
    generating: TripIdeas.self
)

for try await partial in stream {
    // partial.content: TripIdeas.PartiallyGenerated
}
```

SwiftUI integration:

```swift
@State private var partialResult: TripIdeas.PartiallyGenerated?
@State private var errorMessage: String?

var body: some View {
    List {
        ForEach(partialResult?.ideas ?? [], id: \.self) { idea in
            Text(idea)
        }
    }
    .task {
        do {
            let stream = session.streamResponse(to: prompt, generating: TripIdeas.self)
            for try await partial in stream {
                partialResult = partial.content
            }
        } catch {
            errorMessage = error.localizedDescription
        }
    }
}
```

## Tool calling

A tool is a struct conforming to `Tool` with `name`, `description`, a `@Generable` `Arguments` type, and `call(arguments:) async throws -> Output`, where `Output` is any `PromptRepresentable` (typically `String` or a `@Generable` type):

```swift
struct RecipeSearchTool: Tool {
    let name = "recipe_search"
    let description = "Search for recipes matching a given term and return a list of results."

    @Generable
    struct Arguments {
        var searchTerm: String
        var numberOfResults: Int
    }

    func call(arguments: Arguments) async throws -> String {
        let recipes = await searchRecipes(term: arguments.searchTerm,
                                          limit: arguments.numberOfResults)
        return recipes.map { "- \($0.name): \($0.description)" }.joined(separator: "\n")
    }
}

let session = LanguageModelSession(tools: [RecipeSearchTool()])
let response = try await session.respond(to: "Find me some pasta recipes")
```

Tool errors surface as `LanguageModelSession.ToolCallError`, which carries the tool and the underlying error:

```swift
do {
    let answer = try await session.respond(to: "Find a recipe for tomato soup.")
} catch let error as LanguageModelSession.ToolCallError {
    print(error.tool.name)
    if case .databaseIsEmpty = error.underlyingError as? RecipeSearchToolError {
        // handle specific tool failure
    }
}
```

## iOS 27 additions

All of these need 27.0+ (gate with `#available` when deploying to 26):

- Image input: put `Attachment(image)` in the prompt builder (`CGImage`, `CIImage`, `CVPixelBuffer` or image URL; optional `orientation:`, `.label(_:)`). iOS 26 is text-only.
  ```swift
  let response = try await session.respond {
      "Describe this image:"
      Attachment(image)
  }
  ```
- `PrivateCloudComputeLanguageModel`: server model with a 32K context, reasoning levels, a per-user daily quota (`quotaUsage`) and network required. Needs the managed entitlement `com.apple.developer.private-cloud-compute`; without it the app crashes on first prompt even though `availability` reports `.available`. Use `LanguageModelSession(model: PrivateCloudComputeLanguageModel())`.
- `LanguageModel` protocol: plug any server or local model into the same session API.
- Errors: apps built with Xcode 27 get `LanguageModelError` (e.g. `.contextSizeExceeded`, `.guardrailViolation`, `.rateLimited`, `.refusal`, `.timeout`) and `LanguageModelSession.Error` (`.concurrentRequests`) instead of the deprecated `LanguageModelSession.GenerationError` (e.g. `.exceededContextWindowSize`). Apps built with Xcode 26 still receive `GenerationError`; deploying to 26, handle both.
- New on-device model (AFM 3) on 27.0, also an update in 26.4: re-test prompts per model version.

## Practical notes

- Prefer `@Generable` output over parsing free text whenever the result has structure.
- Break complex multi-step tasks into several focused prompts rather than one large one — the context budget covers instructions, prompt, and output together.
- Profile request latency with Xcode Instruments.
