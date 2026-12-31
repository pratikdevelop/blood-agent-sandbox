# Blood Agent Sandbox — Implementation Roadmap

## 1. Project goal

Turn this repository from a collection of security-policy checks into a small, usable **tool-using AI coding agent written in Blood**.

The first version will be deliberately narrow: an agent receives a task, reads files inside one configured workspace, proposes or makes approved edits, and can optionally run a very small set of explicitly permitted development commands. An LLM will decide which available tool to request, but **Blood code—not the model—will enforce every permission**.

The goal is to learn and demonstrate how Blood can be used to build an AI agent with real tools, an execution loop, safety boundaries, and tests. This is not intended to be an unrestricted autonomous computer-control agent.

### Initial MVP behaviour

A user should eventually be able to:

1. Start the agent with a workspace directory and a task.
2. Have the agent send the task and a limited tool catalogue to an LLM provider.
3. Receive a normal text response or a structured tool request from the model.
4. Validate that request against the tool registry and security policy.
5. Read workspace files or, when write permission is enabled, make a controlled file change.
6. Return the tool result to the model so it can continue reasoning.
7. Stop safely when the model finishes, a limit is reached, or an operation is denied.
8. Inspect a local audit trail of the tools requested and the actions actually performed.

The first provider integration should use an **OpenAI-compatible chat/tool-calling API** behind a provider interface. This keeps the agent independent of one model vendor and allows a compatible service such as OpenRouter to be configured without coupling the agent core to it.

## 2. Current repository baseline

The current `main.blood` is a policy prototype. It contains:

- `is_safe_path`: a basic string-based workspace path check.
- `is_safe_shell_cmd`: a small executable/argument allowlist.
- `run_file_tool`: returns `READ_OK` or `WRITE_OK`; it does not read or write a file.
- `run_shell_tool`: returns `SHELL_OK`; it does not launch a process.
- Tests for allowed/denied examples and two fuzz-style cases.

These checks are a useful starting point, but the return values are placeholders. The existing string checks are not yet a security boundary for real filesystem or process operations.

### Known environment constraint

The repository's `AGENTS.md` records Blood v0.0.28, a host with Clang 10, and the use of `blood test --engine vm` rather than the default host engine. The development environment may have changed since that note was written. Before implementation, verify the installed Blood version and consult that version's `blood guide` and standard-library signatures. Do not guess filesystem, HTTP, JSON, environment-variable, or process API names.

## 3. Target architecture

Keep the design modular. Names below describe responsibilities; exact Blood module and type syntax will be chosen only after checking the compiler and standard-library guide.

```text
User / CLI
    |
    v
Agent Orchestrator  <------------------------------+
    |                                               |
    | task + conversation + available tool specs   |
    v                                               |
LLM Provider Adapter                                |
    |                                               |
    | assistant text or structured tool request    |
    v                                               |
Tool Request Parser                                 |
    |                                               |
    v                                               |
Tool Registry                                       |
    |                                               |
    v                                               |
Policy / Permission Gate                            |
    |                                               |
    +---- File Tools ---- Workspace Filesystem      |
    |                                               |
    +---- Shell Tool --- Restricted Process Runner  |
    |                                               |
    v                                               |
Tool Result + Audit Event --------------------------+
    |
    v
Final response to user
```

### Main responsibilities

| Component | Responsibility |
|---|---|
| CLI / entry point | Parse the task, workspace, provider configuration, and permission mode. |
| Agent orchestrator | Manage the conversation and bounded model/tool cycle. |
| LLM provider adapter | Make authenticated HTTPS requests and normalize provider responses. |
| Tool request parser | Validate the model's requested tool name and input shape. |
| Tool registry | Expose only registered tools and dispatch validated requests. |
| Policy gate | Enforce workspace scope, read/write permissions, command allowlists, and approval requirements. |
| File adapter | Perform actual file reads, writes, and directory listing inside the workspace. |
| Process adapter | Optionally launch a direct executable with structured arguments; never build a shell command string. |
| Conversation store | Keep the current task's messages and tool results, with optional later persistence. |
| Audit logger | Record requests, decisions, outcomes, and errors without logging secrets. |

**Trust boundary:** the model's output is untrusted input. A prompt telling the model to behave safely is helpful guidance, not enforcement. Every tool call must pass through parsing, schema validation, policy checks, and the implementation of the tool itself.

## 4. Implementation phases

Work through these phases in order. Each phase should be implemented and tested before the next one begins. Avoid a large rewrite: preserve the existing checks and evolve the repository in small, reviewable commits.

---

## Phase 0 — Re-establish the Blood development environment

**Purpose**

Make sure the repository can be compiled and tested before changing code. The Blood installation was removed during the earlier setup discussion, so first verify whether it is still installed.

**Implementation**

1. Check whether `blood` is available and record `blood --version`.
2. If it is missing, install the project-compatible Blood version (the repository currently documents v0.0.28) using the official installation instructions.
3. Run `blood guide`, `blood guide std`, and the relevant guide topics for filesystem, strings, collections, JSON, HTTP, environment variables, and process execution.
4. Confirm which APIs actually exist in this compiler version. Save exact signatures or examples in developer notes if useful.
5. Run the existing validation commands from the repository instructions:
   - `blood check`
   - `blood test --engine vm`
6. Record compiler version, engine, and any baseline failures before implementation.

**Important**

Do not use a guessed standard-library API. If an API is unavailable in this Blood version, decide whether to use a supported API, a small isolated host adapter, or defer that capability.

**Acceptance criteria**

- The project is opened from the repository root.
- The Blood version is known.
- Existing checks and tests have a recorded baseline.
- We know which standard-library features are available for the next phases.

**Deliverable**

A verified development environment and a short baseline note. No agent behaviour changes in this phase.

---

## Phase 1 — Implement real workspace file tools

**Purpose**

Replace the current placeholder responses with real filesystem operations. This is the first point at which the prototype starts performing useful work.

**Initial tools**

- `read_file(path)`: read a UTF-8 text file and return its contents or a structured error.
- `write_file(path, content)`: create or replace a text file only when write permission is enabled.
- `list_directory(path)`: list entries in a workspace directory. Return names and basic entry types, not unrestricted host metadata.

Keep the first iteration text-only. Binary files, large files, recursive search, file deletion, and broad directory manipulation are outside this phase.

**Implementation steps**

1. Inspect the Blood filesystem API and choose the smallest supported production filesystem interface.
2. Separate the filesystem implementation from the policy checks so tests can use `std.sys.MemFs` as documented in `AGENTS.md`.
3. Define consistent tool results. A result should distinguish success from failure and include a useful error code/message; do not encode all outcomes as magic strings such as `READ_OK`.
4. Validate the operation name and path before touching the filesystem.
5. Enforce configurable limits for file size and returned content.
6. Make writes predictable: define whether an existing file is replaced, whether parent directories must already exist, and how partial writes are handled.
7. Keep the existing allow/deny tests and add tests for actual file contents and filesystem state.

**Tests**

- Read an existing workspace file and verify the exact contents.
- Return a clear not-found error for a missing file.
- Write a new file and read it back.
- Replace an existing file only under the documented write policy.
- Reject unsupported operations.
- Reject a file that exceeds the configured size limit.
- Verify that a denied path causes no filesystem change.

**Acceptance criteria**

- File tools perform real I/O.
- Tests use an in-memory filesystem where supported.
- Every failure is returned as a structured error.
- No operation can bypass the policy gate.

**Deliverable**

Working read, write, and list tools, with unit tests. The model is not connected yet.

---

## Phase 2 — Harden workspace path validation

**Purpose**

Make the workspace restriction a real security boundary before an LLM can request file operations.

**Why the current check is insufficient**

The current implementation rejects any path containing `..` and checks whether the string starts with `/workspace/`. That is a useful basic filter, but string matching alone does not establish where a filesystem path resolves. For example, a symbolic link inside the workspace could point to a location outside it. Prefix checks can also be incorrect if path boundaries are not handled carefully.

**Implementation**

1. Define one configured workspace root. Resolve it to an absolute, normalized path at startup.
2. Decide how user-supplied relative paths are interpreted: relative paths should be resolved from the configured workspace root, not the process's current working directory.
3. Normalize separators and path components using supported path APIs.
4. Enforce path-component boundaries. A path such as `/workspace-other/file` must never count as a child of `/workspace`.
5. Resolve or safely reject symbolic links before reading or writing. The final resolved target must remain inside the configured root.
6. If the Blood API cannot safely resolve symlinks, use a conservative initial rule: reject symlink entries and document the limitation rather than claiming full symlink safety.
7. Consider time-of-check/time-of-use races. Prefer filesystem operations that remain anchored to the workspace or re-check the target immediately before use, if the platform API supports this.
8. Apply the same path policy to every file tool. Do not create separate, weaker validation paths for read and write.

**Security tests**

- Parent traversal such as `../` and nested traversal.
- Absolute paths outside the workspace.
- Prefix-confusion paths such as `/workspace_fake`.
- Repeated separators and path normalization edge cases.
- Symlink inside the workspace pointing outside it (where the test environment supports symlinks).
- Attempted write through an escaping symlink.
- Empty paths and paths referring to the workspace root itself.
- Confirm rejected requests do not read, create, overwrite, or disclose outside files.

**Acceptance criteria**

- The workspace root is configured once and applied consistently.
- Containment is based on resolved filesystem semantics, not only string prefixes.
- Unsupported symlink guarantees are handled by rejecting risky cases and documenting the restriction.
- Adversarial tests cover the known traversal cases.

**Deliverable**

A central path-security module used by every filesystem operation.

---

## Phase 3 — Create a typed tool registry and dispatch layer

**Purpose**

Give the agent a clean way to discover and invoke tools without hard-coding each tool into the orchestration loop.

**Implementation**

1. Define a common tool contract: name, description, input specification, permission category, and execution function.
2. Register the file tools from Phase 1.
3. Use strict input validation for required fields, field types, unexpected fields, and maximum string lengths.
4. Resolve a requested tool name only from the registry. Unknown names must be rejected.
5. Route every invocation through the same policy gate before dispatch.
6. Normalize tool outputs so the orchestrator can handle success, denial, validation failure, and execution failure consistently.
7. Keep model-facing tool descriptions separate from internal implementation details. Do not expose host paths, secrets, or internal policy data unnecessarily.

**Tests**

- Registered tools can be discovered and dispatched.
- Unknown tool names are rejected.
- Missing or wrongly typed arguments are rejected.
- Extra or oversized arguments are rejected according to the schema.
- A registered tool cannot skip the policy gate.
- Tool errors are converted into predictable results.

**Acceptance criteria**

- The orchestrator does not need tool-specific branching.
- All tools use one validation and authorization path.
- The registry is the single source of truth for available tools.

**Deliverable**

A reusable tool registry with file tools registered.

---

## Phase 4 — Add a restricted command tool (optional MVP capability)

**Purpose**

Allow a coding agent to inspect limited project state, such as Git status or a diff, without giving it unrestricted shell access.

This phase is intentionally after file access and the policy layer. It may be deferred if the available Blood process API cannot safely launch a program.

**Initial command scope**

Start with read-only operations such as:

- `git status`
- `git diff --`
- `git log` with a bounded output

Add other commands only when there is a specific use case and a testable security policy. Do not initially allow arbitrary `bash -c`, pipelines, redirection, `sudo`, package installation, network utilities, or destructive commands.

**Implementation**

1. Verify the exact Blood process API and its platform behaviour.
2. If supported, invoke a fixed executable directly with a structured argument array. Never concatenate model-provided strings into a shell command.
3. Set the working directory to the configured workspace.
4. Use an explicit executable allowlist and per-command argument validation. An executable allowlist alone is not enough.
5. Apply execution timeouts, output-size limits, and safe handling of non-zero exit codes.
6. Ensure environment variables are controlled and secrets are not copied into process output or logs.
7. If direct process execution is not available or cannot be constrained, keep this tool disabled and continue with file-only tools.

**Tests**

- Allowed read-only commands run in the intended workspace.
- Unknown executables and unapproved arguments are denied.
- The working directory cannot be changed by model input.
- Timeouts and oversized output are handled.
- Shell metacharacters are treated as ordinary argument data, not interpreted by a shell.
- Destructive commands are denied.

**Acceptance criteria**

- No arbitrary shell command string is executed.
- Commands are limited by executable, arguments, working directory, duration, and output size.
- The command tool can be disabled completely.

**Deliverable**

A restricted command tool, or a documented decision to defer it.

---

## Phase 5 — Integrate an LLM provider

**Purpose**

Connect the local tool system to a model so the model can understand a task and request tools.

**Provider design**

Create a provider interface with one initial adapter for an OpenAI-compatible API. Provider-specific HTTP and response parsing should stay outside the agent orchestrator. A configurable base URL, model name, and API key will make compatible providers usable without changing the core.

**Implementation**

1. Verify the Blood HTTP, TLS, JSON parsing, and environment-variable APIs for the installed compiler version.
2. Define provider configuration: base URL, model identifier, API key environment-variable name, request timeout, and response-size limit.
3. Read credentials from the environment or another local secret mechanism. Never commit keys, put them in prompts, or print them in logs.
4. Send the conversation and only the currently enabled tool definitions.
5. Parse normal assistant text and structured tool-call responses.
6. Validate provider responses and handle malformed JSON, missing fields, unsupported response types, rate limits, authentication failures, network errors, and timeouts.
7. Keep provider request/response logging minimal and redact authorization headers and sensitive values.
8. Add a mock provider for deterministic tests. Tests must not depend on a live API or consume paid tokens.

**Tests**

- Mocked normal text response.
- Mocked tool-call response.
- Invalid or incomplete provider response.
- Authentication and rate-limit errors.
- Timeout and network failure.
- Oversized response rejection.
- Confirm API keys never appear in audit output or error messages.

**Acceptance criteria**

- The provider adapter can be replaced without rewriting the orchestrator.
- Credentials are not hard-coded or logged.
- Provider failures become controlled errors.
- Automated tests use a mock provider.

**Deliverable**

A working LLM adapter and configuration instructions. The agent loop comes in the next phase.

---

## Phase 6 — Build the bounded agent loop

**Purpose**

Connect the LLM provider to the registry so the model can request a tool, receive its result, and continue until it produces a final answer.

**Expected cycle**

1. Start with a system instruction, the user's task, and the enabled tool definitions.
2. Send the conversation to the provider.
3. If the model returns final text, present it and stop.
4. If the model requests a tool, parse and validate the request.
5. Execute it only through the registry and policy gate.
6. Append the tool result to the conversation.
7. Ask the model to continue.
8. Stop when the model finishes or a safety/resource limit is reached.

**Implementation**

1. Define the message representation for system, user, assistant, and tool messages.
2. Keep tool-call identifiers and their matching results together according to the provider protocol.
3. Enforce a maximum number of model/tool turns per task.
4. Enforce limits for tool calls, cumulative tool output, file size, provider response size, and elapsed task time.
5. Detect repeated identical tool calls and stop or ask for user input when the agent is stuck.
6. Handle denied tool calls as explicit results; a model must not be able to turn a denial into permission by asking again.
7. Return a clear final response, including when the task stops because of a limit or error.
8. Keep the tool execution path synchronous and predictable for the first version. Do not add parallel tool execution until isolation and ordering rules are tested.

**Safety rules**

- Model output is never evaluated as Blood code.
- The model cannot register new tools at runtime.
- The model cannot alter the workspace root or permission configuration.
- Every tool call is revalidated at execution time.
- A model's claim that the user approved an action is not approval.

**Tests**

- A task completes with no tool calls.
- A mocked model requests a file read and then returns a final answer.
- A mocked model requests a denied path.
- An unknown tool is rejected.
- The maximum-turn limit stops an endless tool loop.
- Repeated tool requests are detected.
- Provider failure and tool failure produce controlled final states.

**Acceptance criteria**

- A complete request → model → tool → result → model cycle works with a mock provider.
- Every tool call passes through the registry and policy gate.
- The loop has bounded resource usage and predictable stopping conditions.

**Deliverable**

The first end-to-end, testable AI agent.

---

## Phase 7 — Add permission modes and human approval

**Purpose**

Make the agent's authority visible and controllable. Reading, modifying files, and running commands should not all have the same permission level.

**Initial permission modes**

- **Read-only:** file reads, directory listing, and explicitly permitted read-only inspection commands.
- **Write-enabled:** workspace file creation and modification, only after the user starts the task in this mode.
- **Command-enabled:** a separate opt-in for the restricted command tool, if Phase 4 is implemented.

**Implementation**

1. Load permission mode from explicit CLI arguments or validated configuration.
2. Default to read-only.
3. Require a user-visible approval step before enabling write or command permissions for a task.
4. Show the proposed action, target path or command, and reason before approval.
5. Do not let the model approve its own actions.
6. Keep the policy module responsible for the final decision even after user approval.
7. Record approvals and denials in the audit trail.

**Tests**

- Default mode cannot write.
- Write-enabled mode allows only workspace writes.
- Command tool remains unavailable without command permission.
- Model text claiming approval does not change permissions.
- A denied operation remains denied after a model retry.

**Acceptance criteria**

- Permissions are explicit, least-privilege, and enforced in code.
- Approval is a real user action, never a model-generated statement.

**Deliverable**

Permission modes and an approval boundary for sensitive operations.

---

## Phase 8 — Add task memory and optional persistence

**Purpose**

Keep enough context for the agent to complete a task across multiple model/tool turns. Persistent memory is a later, opt-in capability—not a reason to store every prompt forever.

**Implementation**

1. First implement in-memory conversation history for the current task.
2. Keep conversation messages separate from audit events and provider configuration.
3. Add optional task-session persistence only after the message schema is stable.
4. Store data in a clearly defined local location, with a versioned schema.
5. Add retention and deletion behaviour. Users should be able to inspect and remove stored sessions.
6. Never store API keys in conversation history.
7. Do not automatically turn file contents into long-term personal memory.
8. If context grows too large, use a transparent, bounded summarization strategy; do not silently discard recent tool results needed for correctness.

**Tests**

- Messages remain available across turns in one task.
- A session can be restored if persistence is enabled.
- Invalid or older stored data is handled safely.
- Deleted sessions are not loaded again.
- Credentials are absent from persisted records.

**Acceptance criteria**

- Current-task context works reliably.
- Persistence is optional, versioned, and removable.
- Audit records and conversation memory have separate purposes.

**Deliverable**

Reliable conversation history, with optional local task-session persistence.

---

## Phase 9 — Auditability, error handling, and operational limits

**Purpose**

Make it possible to understand what the agent attempted and why an action succeeded or failed, without exposing secrets.

**Implementation**

1. Record a task/session identifier, timestamp, tool name, validated input summary, policy decision, result status, and duration.
2. Redact API keys, authorization headers, and configured sensitive values.
3. Avoid logging full file contents by default. Prefer path, byte count, and operation metadata.
4. Use stable error categories such as validation, denied, not found, provider, timeout, and internal error.
5. Enforce global limits for task duration, model/tool turns, output size, and per-tool execution.
6. Make failures recoverable where safe, but never retry a denied action as though it were a transient error.
7. Document where logs and session data are stored and how to clear them.

**Tests**

- Success and failure events are recorded.
- Secrets are redacted.
- File contents are not logged by default.
- Denials are distinguishable from system errors.
- Resource limits stop runaway tasks.

**Acceptance criteria**

- A developer can reconstruct the sequence of tool decisions from the audit log.
- The logs do not disclose credentials or unnecessarily duplicate workspace data.
- Limits are enforced even when the model repeatedly requests work.

**Deliverable**

A bounded, inspectable agent runtime.

---

## Phase 10 — CLI, documentation, and end-to-end release

**Purpose**

Make the project understandable and usable by someone who clones the repository.

**Implementation**

1. Add a simple CLI interface for a task, workspace path, provider/model configuration, and permission mode.
2. Provide a safe configuration example with placeholders only. Never commit a real API key.
3. Add a README explaining the project, architecture, prerequisites, setup, configuration, usage, security model, and limitations.
4. Document the exact Blood version and verified test commands.
5. Add example tasks that operate only inside a disposable test workspace.
6. Add an end-to-end test using a mock provider and in-memory or temporary filesystem.
7. Review every tool for least privilege before calling the MVP complete.

**Example user experience (illustrative; exact CLI syntax will be decided during implementation)**

```text
blood-agent --workspace ./demo-project --mode read-only \
  "Inspect the project and explain how authentication works"
```

A write-enabled session should require an explicit mode or approval and should still be restricted to the configured workspace.

**Acceptance criteria**

- A new developer can follow the README from setup to a successful mocked run.
- No secret is required for unit tests.
- A live provider is optional for the test suite.
- The workspace boundary and permission modes are documented and tested.
- The MVP can complete a simple read-only coding task end to end.

**Deliverable**

A documented, testable Blood AI agent MVP.

---

## 5. Cross-phase engineering rules

These rules apply to every phase:

1. **Small changes:** implement one phase at a time; avoid replacing the whole project in one commit.
2. **Verify Blood APIs:** consult the guide for the installed version before using any standard-library API.
3. **Test after each change:** run `blood check` and `blood test --engine vm` as applicable to the installed compiler and repository environment.
4. **Deny by default:** an unknown tool, operation, path, executable, or permission must be rejected.
5. **Policy is code:** never rely on the system prompt as a security control.
6. **No arbitrary shell:** do not pass model-controlled strings to a shell interpreter.
7. **Secrets stay local:** credentials come from local configuration/environment and are never committed or logged.
8. **Bound everything:** model turns, HTTP responses, file sizes, command duration, and tool output need limits.
9. **Test without a live model:** use deterministic mocks for normal automated tests.
10. **Document limitations honestly:** if Blood or the host platform cannot provide a security guarantee, document it and disable the risky capability.

## 6. MVP scope and non-goals

### Included in the first useful MVP

- One configured local workspace.
- Text file read and directory listing.
- Controlled text file writes behind explicit write permission.
- A provider adapter for an OpenAI-compatible API.
- Structured tool requests and a bounded agent loop.
- Centralized policy checks and deterministic tests.
- Basic task-level conversation history and audit events.

### Deferred until the MVP is stable

- Restricted Git inspection commands.
- Persistent conversation/session storage.
- More LLM providers or provider-specific optimizations.
- Search tools, patch/diff application, and richer project understanding.
- Parallel tool execution.
- Web browsing or external integrations.

### Explicitly out of scope

- Unrestricted shell or arbitrary code execution.
- Access to files outside the configured workspace.
- Automatic privilege escalation or `sudo`.
- Letting the model edit its own policy or register tools.
- Autonomous deployment, production infrastructure changes, or destructive Git operations.
- Storing secrets or unrestricted long-term personal memory.

## 7. Definition of done for the MVP

The MVP is considered complete only when all of the following are true:

- [ ] The project builds and its tests pass with the documented Blood toolchain.
- [ ] File tools perform real operations inside the configured workspace.
- [ ] Path validation prevents traversal and handles or rejects symlinks safely.
- [ ] Tool inputs are schema-validated and dispatched through one registry.
- [ ] Every invocation passes through a deny-by-default policy gate.
- [ ] The LLM provider can return both normal text and structured tool requests.
- [ ] The agent completes a bounded model/tool cycle with a mock provider.
- [ ] Writes require explicit write permission.
- [ ] No model output is evaluated as code or passed to a shell.
- [ ] API credentials are not committed, prompted into the model, or written to logs.
- [ ] Tests cover allowed actions, denied actions, malformed inputs, provider errors, and loop limits.
- [ ] README setup and security limitations match the actual implementation.

## 8. Recommended implementation order

We will follow this sequence and stop after each phase to review the code and test results:

```text
Phase 0  Environment and baseline
   |
Phase 1  Real filesystem tools
   |
Phase 2  Workspace path security
   |
Phase 3  Tool registry and dispatch
   |
Phase 4  Restricted commands (optional)
   |
Phase 5  LLM provider integration
   |
Phase 6  Bounded agent loop
   |
Phase 7  Permission modes and approval
   |
Phase 8  Task memory and persistence
   |
Phase 9  Auditability and limits
   |
Phase 10 CLI, documentation, and MVP release
```

**First implementation target:** Phase 0, followed by Phase 1. Do not start the LLM integration until real tools, path security, and the registry are in place. This ensures the model can only request operations that the program can safely validate and execute.
