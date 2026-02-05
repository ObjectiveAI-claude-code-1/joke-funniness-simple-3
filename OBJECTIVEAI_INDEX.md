# ObjectiveAI Index

**Score everything. Rank everything. Simulate anyone.**

ObjectiveAI is a REST API platform for scoring, ranking, and simulating preferences using ensembles of LLMs. Instead of asking one model for an answer, it uses multiple LLMs with explicit weights to produce structured numeric outputs.

**API:** https://api.objective-ai.io

---

## Table of Contents

1. [Core Concepts](#core-concepts)
2. [Repository Structure](#repository-structure)
3. [Key File Index](#key-file-index)
4. [ObjectiveAI Functions](#objectiveai-functions)
5. [Expression System](#expression-system)
6. [API Endpoints](#api-endpoints)
7. [Design Principles](#design-principles)

---

## Core Concepts

### Ensemble LLM

A fully-specified configuration of a single upstream LLM:
- **Model identity**: e.g., `openai/gpt-4o`, `google/gemini-3.0-pro`, `anthropic/claude-sonnet-4-20250514`
- **Prompt structure**: prefix/suffix messages
- **Decoding parameters**: temperature, top_p, etc.
- **Output mode**: `instruction`, `json_schema`, `tool_call`
- **Provider preferences, reasoning settings**

**Content-addressed:** IDs are computed deterministically from the definition using XXHash3-128. Identical definitions always produce identical IDs.

### Ensemble

A collection of Ensemble LLMs used together for voting. Key properties:
- **Immutable** - any change produces a new ID
- **Does NOT contain weights** - weights are execution-time parameters
- Can be defined inline or referenced by pre-computed ID

### Weights

Execution-time parameters controlling each LLM's influence:
- External to Ensembles (same Ensemble can behave differently with different weights)
- Learnable via training (Profiles)
- Never baked into definitions

### Chat Completions

Standard LLM chat (messages in, text out). The "model" can be an Ensemble LLM ID or inline definition with pre-configured settings.

### Vector Completions

The core primitive. Produces **scores**, not text:

1. Takes a prompt and possible **responses** (text, images, videos, files, audio)
2. Runs Chat Completions across all LLMs in an Ensemble
3. Each LLM **votes** for one of the responses
4. Votes are combined using **weights** to produce **scores**
5. Returns a vector of scores that sums to 1

**Key fields:**
- `weights` vector: Same length as `responses`. Shows total weight allocated to each response option.
- `scores` vector: Same length as `responses`. Final normalized scores (sum ~ 1).

**Probabilistic Voting via Logprobs:**

LLMs are inherently probabilistic - the sampler makes the final discrete choice. ObjectiveAI bypasses the sampler using **logprobs** to capture the model's full preference distribution. Instead of getting one answer and losing confidence signals, we extract probabilities for each option simultaneously.

### Functions

Composable scoring pipelines. **Data in -> Score(s) out.**

Functions execute a list of **tasks**, where each task is either:
- A Vector Completion
- Another Function (scalar or vector)

Functions produce either:
- **Scalar**: Single score in [0, 1]
- **Vector**: Array of scores that sum ~ 1

Functions are hosted on GitHub as `function.json` at repository root. Reference by `owner/repo` (optionally with commit SHA for immutability).

### Profiles

Learned weights for Functions. ObjectiveAI doesn't fine-tune LLMs - it learns optimal **weights** over fixed models.

Training provides:
- Dataset of inputs with expected outputs
- ObjectiveAI executes repeatedly, computes loss, adjusts weights
- Produces a Profile (learned weight configuration)

Profiles are also GitHub-hosted as `profile.json`. Highly recommended to specify commit SHA since the profile's shape may change in future versions.

---

## Repository Structure

```
objectiveai/
├── objectiveai-rs/                 # Rust SDK (core crate: data structures, validation, compilation)
├── objectiveai-api/                # API server (self-hostable, or import as library)
├── objectiveai-rs-wasm-js/         # WASM bindings for browser/Node.js
├── objectiveai-js/                 # TypeScript SDK (npm: objectiveai)
├── objectiveai-web/                # Next.js web interface
├── objectiveai-function-agent-js/  # JavaScript function agent
└── objectiveai-github-discord-notifier/ # GitHub Discord notifications
```

---

## Key File Index

### objectiveai-rs (Rust SDK)

Core data structures, validation, and client-side compilation.

| File | Description |
|------|-------------|
| [`objectiveai-rs/src/lib.rs`](objectiveai/objectiveai-rs/src/lib.rs) | Crate root, module exports |
| [`objectiveai-rs/src/auth/`](objectiveai/objectiveai-rs/src/auth/) | API key authentication types |
| [`objectiveai-rs/src/chat/completions/`](objectiveai/objectiveai-rs/src/chat/completions/) | Chat request/response types |
| [`objectiveai-rs/src/vector/completions/`](objectiveai/objectiveai-rs/src/vector/completions/) | Vector completion types, votes, scores |
| [`objectiveai-rs/src/ensemble/ensemble.rs`](objectiveai/objectiveai-rs/src/ensemble/ensemble.rs) | Ensemble validation and ID computation |
| [`objectiveai-rs/src/ensemble_llm/ensemble_llm.rs`](objectiveai/objectiveai-rs/src/ensemble_llm/ensemble_llm.rs) | Ensemble LLM configuration and validation |
| [`objectiveai-rs/src/functions/function.rs`](objectiveai/objectiveai-rs/src/functions/function.rs) | Function definitions (Remote, Inline, Scalar, Vector) |
| [`objectiveai-rs/src/functions/profile.rs`](objectiveai/objectiveai-rs/src/functions/profile.rs) | Profile types for Function execution |
| [`objectiveai-rs/src/functions/expression/expression.rs`](objectiveai/objectiveai-rs/src/functions/expression/expression.rs) | JMESPath and Starlark expression types |
| [`objectiveai-rs/src/functions/expression/input.rs`](objectiveai/objectiveai-rs/src/functions/expression/input.rs) | Input schema and input_maps types |
| [`objectiveai-rs/src/functions/expression/runtime.rs`](objectiveai/objectiveai-rs/src/functions/expression/runtime.rs) | Expression runtime (JMESPath/Starlark execution) |
| [`objectiveai-rs/src/functions/expression/starlark.rs`](objectiveai/objectiveai-rs/src/functions/expression/starlark.rs) | Starlark expression evaluation |

### objectiveai-api (API Server)

Self-hostable API server with full ObjectiveAI functionality.

| File | Description |
|------|-------------|
| [`objectiveai-api/src/lib.rs`](objectiveai/objectiveai-api/src/lib.rs) | Library root, module exports |
| [`objectiveai-api/src/main.rs`](objectiveai/objectiveai-api/src/main.rs) | HTTP server with Axum, all route handlers |
| [`objectiveai-api/src/auth/`](objectiveai/objectiveai-api/src/auth/) | Authentication client |
| [`objectiveai-api/src/chat/completions/client.rs`](objectiveai/objectiveai-api/src/chat/completions/client.rs) | Chat completions with backoff and streaming |
| [`objectiveai-api/src/vector/completions/client.rs`](objectiveai/objectiveai-api/src/vector/completions/client.rs) | Vector completions orchestration, probabilistic voting |
| [`objectiveai-api/src/functions/executions/client.rs`](objectiveai/objectiveai-api/src/functions/executions/client.rs) | Function execution |
| [`objectiveai-api/src/functions/flat_task_profile.rs`](objectiveai/objectiveai-api/src/functions/flat_task_profile.rs) | Flattens nested Function + Profile trees for parallel execution |
| [`objectiveai-api/src/ensemble/fetcher/`](objectiveai/objectiveai-api/src/ensemble/fetcher/) | Ensemble fetching and caching |
| [`objectiveai-api/src/ctx/`](objectiveai/objectiveai-api/src/ctx/) | Request context for dependency injection (enables BYOK) |

### objectiveai-js (TypeScript SDK)

TypeScript definitions with Zod schemas for runtime validation.

| File | Description |
|------|-------------|
| [`objectiveai-js/src/index.ts`](objectiveai/objectiveai-js/src/index.ts) | Package exports |
| [`objectiveai-js/src/client.ts`](objectiveai/objectiveai-js/src/client.ts) | HTTP client |
| [`objectiveai-js/src/functions/function.ts`](objectiveai/objectiveai-js/src/functions/function.ts) | Function schemas (Inline/Remote, Scalar/Vector) |
| [`objectiveai-js/src/functions/task.ts`](objectiveai/objectiveai-js/src/functions/task.ts) | Task and TaskExpression schemas |
| [`objectiveai-js/src/functions/profile.ts`](objectiveai/objectiveai-js/src/functions/profile.ts) | Profile schemas |
| [`objectiveai-js/src/functions/expression/`](objectiveai/objectiveai-js/src/functions/expression/) | Expression schemas (JMESPath, Starlark) |
| [`objectiveai-js/src/functions/wasm.ts`](objectiveai/objectiveai-js/src/functions/wasm.ts) | WASM bindings wrapper |
| [`objectiveai-js/src/ensemble_llm/ensemble_llm.ts`](objectiveai/objectiveai-js/src/ensemble_llm/ensemble_llm.ts) | Ensemble LLM schemas |
| [`objectiveai-js/src/vector/completions/`](objectiveai/objectiveai-js/src/vector/completions/) | Vector completion request/response schemas |

### objectiveai-rs-wasm-js (WASM Bindings)

WebAssembly bindings for browser/Node.js.

| File | Description |
|------|-------------|
| [`objectiveai-rs-wasm-js/src/lib.rs`](objectiveai/objectiveai-rs-wasm-js/src/lib.rs) | All WASM exports |

**Exported Functions:**
- `validateEnsembleLlm(llm)` - Validate and compute Ensemble LLM ID
- `validateEnsemble(ensemble)` - Validate and compute Ensemble ID
- `validateFunctionInput(function, input)` - Validate input against schema
- `compileFunctionInputMaps(function, input)` - Compile input_maps expressions
- `compileFunctionTasks(function, input)` - Compile tasks client-side
- `compileFunctionOutputLength(function, input)` - Compute expected output length
- `compileFunctionInputSplit(function, input)` - Split input for strategies
- `compileFunctionInputMerge(function, input)` - Merge split inputs
- `promptId(prompt)` - Compute content-addressed ID for chat messages
- `toolsId(tools)` - Compute content-addressed ID for tools
- `vectorResponseId(response)` - Compute content-addressed ID for response option

### Documentation

| File | Description |
|------|-------------|
| [`objectiveai/CLAUDE.md`](objectiveai/CLAUDE.md) | Comprehensive ObjectiveAI documentation for AI assistants |
| [`objectiveai/README.md`](objectiveai/README.md) | Main README with quickstart |
| [`objectiveai-api/README.md`](objectiveai/objectiveai-api/README.md) | API server documentation |
| [`objectiveai-rs/README.md`](objectiveai/objectiveai-rs/README.md) | Rust SDK documentation |
| [`objectiveai-js/README.md`](objectiveai/objectiveai-js/README.md) | TypeScript SDK documentation |
| [`objectiveai-rs-wasm-js/README.md`](objectiveai/objectiveai-rs-wasm-js/README.md) | WASM bindings documentation |

---

## ObjectiveAI Functions

### Function Types

| Type | Description | Output |
|------|-------------|--------|
| `scalar.function` | Produces a single score | `[0, 1]` |
| `vector.function` | Produces a vector of scores | Array summing to ~1 |

### Function Structure

```json
{
  "type": "scalar.function" | "vector.function",
  "description": "Human-readable description",
  "changelog": "Version history (optional)",
  "input_schema": { "JSON Schema" },
  "input_maps": [ "expressions that transform input into 2D array" ],
  "tasks": [ "list of tasks to execute" ],
  "output_length": "expression for vector functions",
  "input_split": "expression for splitting input",
  "input_merge": "expression for merging split inputs"
}
```

### Task Types

| Type | Description |
|------|-------------|
| `scalar.function` | Nested scalar function call |
| `vector.function` | Nested vector function call |
| `vector.completion` | Vector completion (LLM voting) |

### Task Properties

| Property | Description |
|----------|-------------|
| `skip` | Expression evaluating to boolean; if true, task is skipped |
| `map` | Index into `input_maps`; creates multiple task instances |
| `input` | Expression defining task input |
| `output` | Expression transforming raw result into FunctionOutput |

### Profile Structure

```json
{
  "description": "Human-readable description",
  "changelog": "Version history (optional)",
  "tasks": [
    { "ensemble": {...}, "profile": [0.5, 0.3, 0.2] },
    { "owner": "...", "repository": "...", "commit": "..." }
  ],
  "profile": [0.7, 0.3]
}
```

---

## Expression System

Functions use **expressions** for dynamic behavior. Two languages are supported:

### JMESPath

JSON query language.

```json
{"$jmespath": "input.items[0].name"}
{"$jmespath": "input.count < `10`"}
```

### Starlark

Python-like configuration language (not Turing-complete).

```json
{"$starlark": "input['items'][0]['name']"}
{"$starlark": "input['count'] < 10"}
```

### Expression Context

Available variables during compilation:
- `input`: Original function input
- `map`: Current map element (only in mapped task context)
- `output`: Raw task result (only in task output expressions)

### WithExpression<T>

Values can be either literals or expressions:

```json
// Literal
"hello world"

// Expression
{"$jmespath": "input.greeting"}
```

### Compilation Methods

- `compile_one_or_many<T>()` - Returns `OneOrMany::One` or `OneOrMany::Many`
- `compile_one<T>()` - Expects exactly one value; errors on null/empty/multi-element
- `compile_tasks(input)` - Shows what final tasks look like for given input

---

## API Endpoints

### Chat Completions
- `POST /chat/completions` - Create chat completion

### Vector Completions
- `POST /vector/completions` - Create vector completion
- `POST /vector/completions/{id}` - Get completion votes
- `POST /vector/completions/cache` - Get cached vote

### Functions
- `GET /functions` - List functions
- `GET /functions/{owner}/{repo}` - Get function
- `POST /functions/{owner}/{repo}` - Execute function with inline profile

### Profiles
- `GET /functions/profiles` - List profiles
- `GET /functions/profiles/{owner}/{repo}` - Get profile
- `POST /functions/{fowner}/{frepo}/profiles/{powner}/{prepo}` - Execute with remote profile
- `POST /functions/profiles/compute` - Train a profile

### Ensembles
- `GET /ensembles` - List ensembles
- `GET /ensembles/{id}` - Get ensemble

### Authentication
- `POST /auth/keys` - Create API key
- `GET /auth/keys` - List API keys
- `DELETE /auth/keys` - Disable API key
- `GET /auth/credits` - Get credits

---

## Design Principles

1. **Content-addressed identities** - Reproducibility via deterministic IDs (XXHash3-128)
2. **Weights separate from definitions** - Same Ensemble, different behaviors
3. **Composition** - Functions call Functions, building complex pipelines from simple parts
4. **No fine-tuning** - Learn weights over fixed models (faster, more interpretable)
5. **Cross-environment** - Same logic in Rust, Node.js, and browsers
6. **GitHub-hosted** - Functions and Profiles stored as JSON in GitHub repos
7. **Probabilistic voting** - Capture full preference distributions via logprobs

---

## Running Locally

```bash
cd objectiveai/objectiveai-api
cat > .env << EOF
OPENROUTER_API_KEY=sk-or-...
OBJECTIVEAI_API_KEY=oai-...  # Optional
EOF
cargo run --release
```

Server starts on `http://localhost:5000` by default.

---

## Development

**npm commands should always be run from the workspace root:**

```bash
# Good - from workspace root
npm install
npm run build --workspace=objectiveai

# Bad - from package directory
cd objectiveai-js && npm run build
```

---

## Related Repositories

- [objectiveai-function-workspace](https://github.com/ObjectiveAI/objectiveai-function-workspace) - Sandbox for creating Functions and Profiles
- [ObjectiveAI-claude-code-1](https://github.com/ObjectiveAI-claude-code-1) - Autonomous Claude Code agent that invents Functions

---

## License

MIT
