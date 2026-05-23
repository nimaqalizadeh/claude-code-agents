# Observations — Step 0: Baseline (plain Claude Code)

> Fill these in as you go. Pasted git output is required — empty blocks mean the step wasn't actually done.

## Step 1 — Plain session opened

Starting context %:

```bash
❯ /context
  ⎿  Context Usage
     ⛁ ⛁ ⛁ ⛁ ⛀ ⛀ ⛀ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶   Opus 4.7
     ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶   claude-opus-4-7
     ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶   23.4k/1m tokens (2%)
     ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶
     ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶   Estimated usage by category
     ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶   ⛁ System prompt: 8.7k tokens (0.9%)
     ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶   ⛁ System tools: 13.5k tokens (1.3%)
     ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶   ⛁ Skills: 1.2k tokens (0.1%)
     ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶   ⛁ Messages: 13 tokens (0.0%)
     ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶   ⛶ Free space: 976.6k (97.7%)

     Skills · /skills

     Built-in
     ├ claude-api: ~250 tokens
     ├ update-config: ~240 tokens
     ├ schedule: ~130 tokens
     ├ run: ~120 tokens
     ├ loop: ~110 tokens
     ├ verify: ~90 tokens
     ├ keybindings-help: ~80 tokens
     ├ code-review: ~80 tokens
     ├ fewer-permission-prompts: ~60 tokens
     ├ security-review: ~30 tokens
     ├ init: ~20 tokens
     └ review: < 20 tokens
```

Subagents visible from `/agents`:

```bash
/agents

──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
  Agents  Running   Library

  No subagents are currently running.

  ←/→ to switch · ↑/↓ to navigate · Enter to select · Esc to close
```

## Step 2 — Build prompt run

Files created (count, names if memorable):

End-of-session context %:

```bash
/context
  ⎿  Context Usage
     ⛁ ⛁ ⛁ ⛁ ⛀ ⛀ ⛁ ⛁ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶   Opus 4.7
     ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶   claude-opus-4-7
     ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶   32.3k/1m tokens (3%)
     ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶
     ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶   Estimated usage by category
     ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶   ⛁ System prompt: 8.7k tokens (0.9%)
     ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶   ⛁ System tools: 13.5k tokens (1.3%)
     ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶   ⛁ Skills: 1.2k tokens (0.1%)
     ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶   ⛁ Messages: 9.2k tokens (0.9%)
     ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶   ⛶ Free space: 967.5k (96.7%)
```

## Step 3 — Both halves run

Worked first try? (yes / how many fixes):
yes

## Step 4 — Initial commit

```
$ git log --oneline
(paste)
```

```bash
26a3351 (HEAD -> main) baseline todo app
```

## Step 4b — Session transcript located on disk

Encoded-cwd directory name (slashes replaced with dashes):

```
$ ls -lt ~/.claude/projects/*$ENCODED*/*.jsonl | head -3
(paste)
```

JSONL first-message excerpt (10-15 lines):

```bash
{"parentUuid":"d5c1a074-aebb-40f2-8200-247651395d74","isSidechain":false,"promptId":"e58c8a58-c372-43b2-9131-7811d35f866c","type":"user","message":{"role":"user","content":"Create a minimal todo app.\n\nBackend in `backend/`: Rust with axum, in-memory storage (Mutex<Vec<Todo>>),\nendpoints GET /todos, POST /todos {title}, DELETE /todos/:id.\nEnable CORS for localhost:5173.\n\nFrontend in `frontend/`: Vite + React + TypeScript, one App component that\nlists todos, has an input to add one, and a delete button per item.\n\nKeep both as small as possible."},"uuid":"d7d163b7-2e63-4b4b-b2a3-be61092a8cff","timestamp":"2026-05-23T15:34:24.283Z","permissionMode":"default","userType":"external","entrypoint":"cli","cwd":"/Users/darya/Desktop/github/claude-code-agents/lab/00-baseline","sessionId":"0671e4e1-c705-4d69-b7ac-43e5b216d547","version":"2.1.150","gitBranch":"main"}

{"parentUuid":"4f784272-4b99-4289-a779-ada6f92d5b7b","isSidechain":false,"attachment":{"type":"skill_listing","content":"- update-config: Use this skill to configure the Claude Code harness via settings.json. Automated behaviors (\"from now on when X\", \"each time X\", \"whenever X\", \"before/after X\") require hooks configured in settings.json - the harness executes these, not Claude, so memory/preferences cannot fulfill them. Also use for: permissions (\"allow X\", \"add permission\", \"move permission to\"), env vars (\"set X=Y\"), hook troubleshooting, or any changes to settings.json/settings.local.json files. Examples: \"allow npm commands\", \"add bq permission to global settings\", \"move permission to user settings\", \"set DEBUG=true\", \"when claude stops show X\". For simple settings like theme/model, suggest the /config command.\n- keybindings-help: Use when the user wants to customize keyboard shortcuts, rebind keys, add chord bindings, or modify ~/.claude/keybindings.json. Examples: \"rebind ctrl+s\", \"add a chord shortcut\", \"change the submit key\", \"customize keybindings\".\n- verify: Verify that a code change actually does what it's supposed to by running the app and observing behavior. Use when asked to verify a PR, confirm a fix works, test a change manually, check that a feature works, or validate local changes before pushing.\n- code-review: Review the current diff for correctness bugs at the given effort level (low/medium: fewer, high-confidence findings; high→max: broader coverage, may include uncertain findings). Pass --comment to post findings as inline PR comments.\n- fewer-permission-prompts: Scan your transcripts for common read-only Bash and MCP tool calls, then add a prioritized allowlist to project .claude/settings.json to reduce permission prompts.\n- loop: Run a prompt or slash command on a recurring interval (e.g. /loop 5m /foo). Omit the interval to let the model self-pace. - When the user wants to set up a recurring task, poll for status, or run something repeatedly on an interval (e.g. \"check the deploy every 5 minutes\", \"keep running /babysit-prs\"). Do NOT invoke for one-off tasks.\n- schedule: Create, update, list, or run scheduled remote agents (routines) that execute on a cron schedule. - When the user wants to schedule a recurring remote agent, set up automated tasks, create a cron job for Claude Code, or manage their scheduled agents/routines. Also use when the user wants a one-time scheduled run (\"run this once at 3pm\", \"remind me to check X tomorrow\").\n- claude-api: Build, debug, and optimize Claude API / Anthropic SDK apps. Apps built with this skill should include prompt caching. Also handles migrating existing Claude API code between Claude model versions (4.5 → 4.6, 4.6 → 4.7, retired-model replacements).\nTRIGGER when: code imports `anthropic`/`@anthropic-ai/sdk`; user asks for the Claude API, Anthropic SDK, or Managed Agents; user adds/modifies/tunes a Claude feature (caching, thinking, compaction, tool use, batch, files, citations, memory) or model (Opus/Sonnet/Haiku) in a file; questions about prompt caching / cache hit rate in an Anthropic SDK project.\nSKIP: file imports `openai`/other-provider SDK, filename like `*-openai.py`/`*-generic.py`, provider-neutral code, general programming/ML.\n- run: Launch and drive this project's app to see a change working. Use when asked to run, start, or screenshot the app, or to confirm a change works in the real app (not just tests). First looks for a project skill that already covers launching the app; otherwise falls back to built-in patterns per project type (CLI, server, TUI, Electron, browser-driven, library).\n- init: Initialize a new CLAUDE.md file with codebase documentation\n- review: Review a pull request\n- security-review: Complete a security review of the pending changes on the current branch","skillCount":12,"isInitial":true,"names":["update-config","keybindings-help","verify","code-review","fewer-permission-prompts","loop","schedule","claude-api","run","init","review","security-review"]},"type":"attachment","uuid":"ce29df4f-0ce6-496e-85e0-d534ae48a411","timestamp":"2026-05-23T15:34:24.282Z","userType":"external","entrypoint":"cli","cwd":"/Users/darya/Desktop/github/claude-code-agents/lab/00-baseline","sessionId":"0671e4e1-c705-4d69-b7ac-43e5b216d547","version":"2.1.150","gitBranch":"main"}

{"parentUuid":"f3586635-00b3-48d9-ae48-1e8d645bc211","isSidechain":false,"promptId":"e58c8a58-c372-43b2-9131-7811d35f866c","type":"user","message":{"role":"user","content":[{"tool_use_id":"toolu_01F5CbdWurMGV6LtEpiMT68D","type":"tool_result","content":"File created successfully at: /Users/darya/Desktop/github/claude-code-agents/lab/00-baseline/backend/Cargo.toml (file state is current in your context — no need to Read it back)"}]},"uuid":"31426413-6e5b-4bd5-a743-5c005c0144af","timestamp":"2026-05-23T15:34:52.541Z","toolUseResult":{"type":"create","filePath":"/Users/darya/Desktop/github/claude-code-agents/lab/00-baseline/backend/Cargo.toml","content":"[package]\nname = \"todo-backend\"\nversion = \"0.1.0\"\nedition = \"2021\"\n\n[dependencies]\naxum = \"0.7\"\ntokio = { version = \"1\", features = [\"full\"] }\ntower-http = { version = \"0.5\", features = [\"cors\"] }\nserde = { version = \"1\", features = [\"derive\"] }\nserde_json = \"1\"\n","structuredPatch":[],"originalFile":null,"userModified":false},"sourceToolAssistantUUID":"f3586635-00b3-48d9-ae48-1e8d645bc211","userType":"external","entrypoint":"cli","cwd":"/Users/darya/Desktop/github/claude-code-agents/lab/00-baseline","sessionId":"0671e4e1-c705-4d69-b7ac-43e5b216d547","version":"2.1.150","gitBranch":"main"}

{"type":"file-history-snapshot","messageId":"c32003eb-52af-411e-bac8-e5c96657283a","snapshot":{"messageId":"d7d163b7-2e63-4b4b-b2a3-be61092a8cff","trackedFileBackups":{"backend/Cargo.toml":{"backupFileName":null,"version":1,"backupTime":"2026-05-23T15:34:52.532Z"},"backend/src/main.rs":{"backupFileName":null,"version":1,"backupTime":"2026-05-23T15:35:03.622Z"}},"timestamp":"2026-05-23T15:34:24.283Z"},"isSnapshotUpdate":true}
{"parentUuid":"31426413-6e5b-4bd5-a743-5c005c0144af","isSidechain":false,"message":{"model":"claude-opus-4-7","id":"msg_01FmhtVTkeKNy65tAkpZxWfZ","type":"message","role":"assistant","content":[{"type":"tool_use","id":"toolu_01FhauDpfRbrU6Cu3hRWVTUr","name":"Write","input":{"file_path":"/Users/darya/Desktop/github/claude-code-agents/lab/00-baseline/backend/src/main.rs","content":"use axum::{\n    extract::{Path, State},\n    http::{HeaderValue, Method, StatusCode},\n    routing::get,\n    Json, Router,\n};\nuse serde::{Deserialize, Serialize};\nuse std::sync::{Arc, Mutex};\nuse tower_http::cors::CorsLayer;\n\n#[derive(Clone, Serialize)]\nstruct Todo {\n    id: u64,\n    title: String,\n}\n\n#[derive(Deserialize)]\nstruct NewTodo {\n    title: String,\n}\n\n#[derive(Default)]\nstruct AppState {\n    todos: Mutex<Vec<Todo>>,\n    next_id: Mutex<u64>,\n}\n\ntype SharedState = Arc<AppState>;\n\n#[tokio::main]\nasync fn main() {\n    let state: SharedState = Arc::new(AppState::default());\n\n    let cors = CorsLayer::new()\n        .allow_origin(\"http://localhost:5173\".parse::<HeaderValue>().unwrap())\n        .allow_methods([Method::GET, Method::POST, Method::DELETE])\n        .allow_headers(tower_http::cors::Any);\n\n    let app = Router::new()\n        .route(\"/todos\", get(list_todos).post(create_todo))\n        .route(\"/todos/:id\", axum::routing::delete(delete_todo))\n        .with_state(state)\n        .layer(cors);\n\n    let listener = tokio::net::TcpListener::bind(\"127.0.0.1:3000\").await.unwrap();\n    println!(\"listening on http://127.0.0.1:3000\");\n    axum::serve(listener, app).await.unwrap();\n}\n\nasync fn list_todos(State(state): State<SharedState>) -> Json<Vec<Todo>> {\n    Json(state.todos.lock().unwrap().clone())\n}\n\nasync fn create_todo(\n    State(state): State<SharedState>,\n    Json(payload): Json<NewTodo>,\n) -> Json<Todo> {\n    let mut next_id = state.next_id.lock().unwrap();\n    *next_id += 1;\n    let todo = Todo {\n        id: *next_id,\n        title: payload.title,\n    };\n    state.todos.lock().unwrap().push(todo.clone());\n    Json(todo)\n}\n\nasync fn delete_todo(\n    State(state): State<SharedState>,\n    Path(id): Path<u64>,\n) -> StatusCode {\n    let mut todos = state.todos.lock().unwrap();\n    let len_before = todos.len();\n    todos.retain(|t| t.id != id);\n    if todos.len() < len_before {\n        StatusCode::NO_CONTENT\n    } else {\n        StatusCode::NOT_FOUND\n    }\n}\n"},"caller":{"type":"direct"}}],"stop_reason":"tool_use","stop_sequence":null,"stop_details":null,"usage":{"input_tokens":1,"cache_creation_input_tokens":357,"cache_read_input_tokens":28264,"output_tokens":1026,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":357,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[{"input_tokens":1,"output_tokens":1026,"cache_read_input_tokens":28264,"cache_creation_input_tokens":357,"cache_creation":{"ephemeral_5m_input_tokens":0,"ephemeral_1h_input_tokens":357},"type":"message"}],"speed":"standard"},"diagnostics":null},"requestId":"req_011CbKkD2VwYjwkp6yeGmK9Y","type":"assistant","uuid":"c32003eb-52af-411e-bac8-e5c96657283a","timestamp":"2026-05-23T15:35:03.615Z","userType":"external","entrypoint":"cli","cwd":"/Users/darya/Desktop/github/claude-code-agents/lab/00-baseline","sessionId":"0671e4e1-c705-4d69-b7ac-43e5b216d547","version":"2.1.150","gitBranch":"main"}
```

Notes on the format (one sentence — what surprised you?):

**sessionId ↔ filename:**

Paste the `sessionId` value from any line in the JSONL:

```bash
"sessionId":"0671e4e1-c705-4d69-b7ac-43e5b216d547"
```

JSONL filename (without the `.jsonl` extension):

```
0671e4e1-c705-4d69-b7ac-43e5b216d547
```

Same UUID? (yes / no):
yes

What this tells you (one sentence — about how Claude Code identifies a conversation):

```
the filename is the session id, which is why each subagent / worktree / agent-view row gets a different file" — is the bridge to every mode that follows
```

## Step 5 — HOW-TO-RUN.md added

```
$ git log --oneline
(paste — should be two lines now)
```

## Step 6 — Fan-out to 5 mode dirs

```
$ for d in ...; do git -C lab/$d/app log --oneline; done
(paste — five identical one-commit outputs)
```

## Final reflection

### 1. How much main-session context did the build burn?

### 2. What's the simplest task that would push you off plain `claude` to one of the five modes?

### 3. Git evidence

`lab/00-baseline/` final log:

```
(paste)
```

One of the copied app/ repos:

```
(paste)
```
