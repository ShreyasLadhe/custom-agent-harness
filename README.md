# Custom Agent Harness

A lightweight, extensible coding agent harness built with TypeScript, Node.js, [Ink](https://github.com/vadimdemedes/ink), and [OpenRouter](https://openrouter.ai/).

## What Is This Project?

An **agent harness** is the runtime layer that sits between a language model and a real environment. Rather than just chatting with an LLM, this project wraps the model in a controlled execution loop that can inspect files, edit code, run shell commands, stream live events, and ask for human approval before making changes—all inside a clean terminal UI.

It is designed as a minimal, readable foundation: small enough to understand in one sitting, yet structured with clean boundaries (`AgentHooks`, `ToolSpec`, `ToolContext`) so you can evolve it into a production-grade agent runtime.

## Capabilities

### Multi-Turn Tool-Calling Loop
- Runs an iterative agent loop (`src/agent.ts`) that sends conversation history and tool schemas to the model, executes any requested tool calls, appends structured `{ ok, data | error }` results back into the conversation, and repeats until the model returns a final response.
- Enforces grounded behavior via a system prompt that requires tool evidence for every file claim and local action.

### Built-In Workspace Tools
All tools are defined as typed `ToolSpec` objects in `src/tools.ts` with JSON Schema parameter definitions:

| Tool | Description | Approval Required |
| --- | --- | --- |
| `read_file` | Read a UTF-8 file inside `workspace/` (truncated at 12,000 chars) | No |
| `list_files` | List files and subdirectories at a path in `workspace/` | No |
| `search_directory` | Case-sensitive recursive text search across UTF-8 files (capped at 50 matches) | No |
| `write_file` | Create or overwrite a UTF-8 file inside `workspace/` | Yes |
| `edit_file` | Replace a single exact text match in a workspace file | Yes |
| `delete_file` | Delete a file inside `workspace/` | Yes |
| `run_command` | Execute a shell command with `workspace/` as the working directory | Yes |

### Safety & Human-in-the-Loop Guardrails
- **Workspace isolation**: Every file path is resolved against the canonical `workspace/` directory (`realpath`), rejecting path traversal (`..`) outside the sandbox.
- **Symlink protection**: Symbolic links are skipped during directory walks and rejected along any path segment before mutating or deleting files.
- **Unambiguous edits**: `edit_file` verifies that `old_text` appears **exactly once** before requesting approval or modifying the file.
- **Interactive approval prompts**: File mutations and shell commands pause execution via `AgentHooks.approve` and prompt for explicit `y` confirmation in the TUI (any other input denies the action).
- **Bounded execution**: Text reads and command output are capped at 12,000 characters; `run_command` enforces a 10-second timeout and a 1 MB buffer limit.

### Interactive Terminal UI & Session Persistence
- **Live TUI (`src/tui/index.tsx`)**: Built with React and Ink, rendering a color-coded transcript (`You`, `Agent`, `Event`, `Approval`, `Error`), live model turn and tool result logs, and inline approval prompts.
- **Persistent sessions (`src/session.ts`)**: Automatically loads and saves the full message history (including tool calls and results) to `.agent-session.json` so conversations survive process restarts.

## Architecture & Project Structure

```text
.
├── src/
│   ├── index.ts        # Entry point: initializes workspace/, loads session, wires TUI to runAgent
│   ├── agent.ts        # Multi-turn agent loop and tool execution dispatcher
│   ├── openrouter.ts   # OpenRouter Chat Completions API client (default model: openrouter/free)
│   ├── tools.ts        # Workspace-bounded tool definitions, safety checks, and executors
│   ├── session.ts      # JSON file persistence (.agent-session.json)
│   ├── types.ts        # Shared interfaces (Message, ToolSpec, AgentHooks, ToolContext)
│   └── tui/
│       └── index.tsx   # Ink terminal UI with transcript, live events, and approval prompts
├── workspace/          # Sandboxed directory where the agent reads, writes, and runs commands
├── .env.example        # Environment variable template
├── package.json
└── tsconfig.json
```

### Execution Flow

1. **Input**: The user submits a message in the Ink TUI (`src/tui/index.tsx`).
2. **Harness boundary**: `respond` in `src/index.ts` passes the message, session history, tools, and UI hooks (`emit`, `approve`) to `runAgent`.
3. **Reasoning & acting**: `runAgent` (`src/agent.ts`) calls `callModel` (`src/openrouter.ts`). If the model requests tools, each tool runs with `ToolContext`—emitting live events and pausing for approval when needed.
4. **Persistence & output**: Once the model returns a final response, `src/index.ts` saves the updated transcript to `.agent-session.json` and renders the response in the TUI.

## Getting Started

### Requirements

- Node.js 18 or newer
- An [OpenRouter](https://openrouter.ai/) API key

### Install

```sh
npm install
```

### Configure

Copy the example environment file and add your OpenRouter API key:

```sh
cp .env.example .env
```

```env
OPENROUTER_API_KEY=your_openrouter_api_key_here
```

By default, `src/openrouter.ts` uses `openrouter/free`. You can change `MODEL` in `src/openrouter.ts` to any tool-calling model supported by OpenRouter.

### Run

Start the interactive terminal UI:

```sh
npm run dev
```

Or run via `start`:

```sh
npm start
```

Type-check the project without emitting files:

```sh
npm run typecheck
```

### Usage Tips

- The agent operates strictly inside `./workspace` (created automatically on startup).
- When the agent requests a write, edit, delete, or shell command, type `y` (or `yes`) to approve; any other input denies the action and informs the model.
- To start a fresh session, delete `.agent-session.json` from the project root.
- Press `Ctrl+C` to exit.

## How This Harness Can Be Scaled

Because the runtime is split into small, decoupled modules, you can scale each layer independently as your requirements grow:

### 1. Expand the Tooling Layer
- **Modular tool registry**: Split `src/tools.ts` into domain modules (filesystem, git, HTTP, database, test runners) and register them dynamically based on the task or environment.
- **MCP integration**: Add a [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) client adapter that translates remote or local MCP server tools directly into `ToolSpec` entries.
- **Parallel tool execution**: `executeToolCalls` in `src/agent.ts` currently runs tool calls sequentially; read-only tools can be executed concurrently with `Promise.all` while keeping approval-gated mutations serialized.

### 2. Upgrade Model & Provider Support
- **Configurable providers**: Read model name, base URL, temperature, and timeouts from environment variables or a config file, or abstract `callModel` behind a provider interface (OpenRouter, OpenAI, Anthropic, Gemini, local Ollama).
- **Streaming & resilience**: Stream assistant tokens into the TUI as they arrive, and add retry/backoff logic, fallback models, and rate-limit handling.
- **Loop guardrails**: Add a `maxTurns` ceiling, token/cost budgets, and duplicate-call detection in `runAgent` to prevent runaway loops.

### 3. Scale Context & Session Management
- **Context compaction**: Long sessions eventually exceed context windows. Add token counting, tool-output pruning, and automatic conversation summarization before calling the model.
- **Multi-session storage**: Replace the single `.agent-session.json` file with named sessions stored in SQLite or a sessions directory, allowing users to list, resume, fork, or inspect past runs.

### 4. Harden Execution & Approval Policies
- **Stronger sandboxing**: `run_command` currently uses `child_process.exec` in `workspace/`, which does not prevent a shell command from accessing paths outside `workspace/` or the network. For untrusted workloads, execute commands inside Docker containers, microVMs, or OS-level sandboxes.
- **Policy-driven approvals**: Extend `AgentHooks.approve` with configurable policies—such as allowlists for read-only shell commands, per-session "approve always" rules, dry-run/diff previews for `edit_file` and `write_file`, and audit logging.

### 5. Swap or Add Interfaces
- Because `runAgent` only depends on `AgentHooks` (`emit` and `approve`), you can attach the exact same harness to other frontends without changing the core loop:
  - **Headless CLI / CI mode** for automated tasks and scripts
  - **HTTP / WebSocket API** backing a web UI or IDE extension
  - **Chat integrations** (Slack, Discord, GitHub PR bots)

### 6. Observability, Evals & Multi-Agent Workflows
- **Structured telemetry**: Emit typed events (turn latency, token usage, tool duration, approval outcomes) instead of plain strings so they can be logged to JSONL or OpenTelemetry.
- **Evaluation harness**: Run scripted prompts against fixture `workspace/` directories in headless mode to benchmark models, prompts, and tool reliability.
- **Subagent delegation**: Expose a `spawn_agent` tool that invokes `runAgent` with a scoped prompt and tool subset for parallel research, code review, or verification.
