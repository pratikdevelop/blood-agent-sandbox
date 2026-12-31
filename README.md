# Blood Agent Sandbox

A small, security-first AI agent project written in **Blood**.

The goal is to evolve this repository from a security-policy prototype into a tool-using coding agent. The agent will eventually accept a task, ask an LLM for the next step, validate any requested tool call in Blood, execute only approved workspace-scoped tools, and return the result to the model.

> **Project status: early prototype.** This repository is not yet a working AI agent. The current file and shell tool functions return placeholder status strings; they do not perform filesystem I/O or execute processes. LLM integration and the agent loop have not been implemented.

## Project goals

The planned MVP will provide:

- A configured local workspace boundary.
- Read-only file inspection tools, followed by controlled writes behind explicit permission.
- A central tool registry and policy gate.
- An adapter for an OpenAI-compatible LLM API.
- A bounded model/tool execution loop.
- Task-level conversation history and audit events.
- Tests that do not require a live LLM API.

The model will be treated as an untrusted planner. It may request a tool, but it cannot grant itself permission, change the workspace root, register tools, or bypass Blood's policy checks.

## Current repository state

The current `main.blood` contains:

| Function | Current behaviour |
|---|---|
| `is_safe_path` | Basic string-based workspace path filter. |
| `is_safe_shell_cmd` | Small executable/argument allowlist. |
| `run_file_tool` | Returns placeholder values such as `READ_OK` and `WRITE_OK`; no file is read or written. |
| `run_shell_tool` | Returns `SHELL_OK`; no process is launched. |

The current path check is not yet sufficient for real filesystem security. In particular, string checks alone do not handle symlink escapes or all path-normalization cases. Do not expose this prototype to untrusted input or treat it as a security boundary.

## Roadmap

Implementation is split into phases. We will complete and verify each phase before moving to the next.

See **[plan.md](./plan.md)** for the detailed design, implementation tasks, tests, acceptance criteria, and deliverables.

| Phase | Goal |
|---|---|
| 0 | Re-establish and verify the Blood development environment. |
| 1 | Implement real workspace file read, write, and list tools. |
| 2 | Harden workspace path validation, including symlink handling. |
| 3 | Add a typed tool registry and dispatch layer. |
| 4 | Optionally add a restricted command tool. |
| 5 | Integrate an OpenAI-compatible LLM provider. |
| 6 | Build a bounded agent loop. |
| 7 | Add permission modes and human approval. |
| 8 | Add task memory and optional persistence. |
| 9 | Add audit logging, error handling, and operational limits. |
| 10 | Complete the CLI, documentation, and end-to-end MVP. |

## Requirements

- Linux is the current development target.
- Git.
- The project-pinned Blood compiler: **0.0.28**.
- Clang 16 or newer for native Linux x86-64 builds. The VM test engine is used for the current baseline because the previous development host had Clang 10.

The `package.blood` manifest now contains `toolchain: "0.0.28"`. Blood supports this manifest field and will select the pinned compiler when commands are run from inside the project. This avoids silently using a different compiler version for this codebase.

## Phase 0 — verify your environment

### 1. Check the machine

Open a terminal at the repository root and run:

```bash
command -v blood || true
blood --version
command -v clang || true
clang --version
git status --short
```

The earlier setup session removed the `~/.blood` installation, so do not assume the `blood` command is still installed.

### 2. Install the Blood CLI if it is missing

Use the official installer from the Blood project. Download and inspect the script before executing it:

```bash
curl -fsSLO https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.sh
less install.sh
sh install.sh
```

Add Blood to the current shell's PATH:

```bash
export PATH="$HOME/.blood/bin:$PATH"
```

To make this persistent for Bash, add the same export line to `~/.bashrc`, then open a new terminal or run `source ~/.bashrc`.

Verify the bootstrap CLI:

```bash
blood --version
```

### 3. Install and select the project-pinned compiler

From the repository root:

```bash
blood toolchain install 0.0.28
blood toolchain list
blood --version
```

Because `package.blood` pins `0.0.28`, Blood should select that version for this project. If the command prompts to download the pinned version, approve it. If it reports that the version cannot be found, stop and share the exact error rather than switching the project to a newer compiler.

### 4. Read the compiler guides and establish a baseline

```bash
blood guide
blood guide std
blood guide list
blood check
blood test --engine vm
```

Record the output and any failures before making implementation changes. Use the v0.0.28 guide to verify exact filesystem, path, JSON, HTTP, environment, and process APIs before writing code.

### Linux native compiler note

The upstream Blood project currently documents **Clang 16+** as a requirement for native Linux x86-64 builds. The earlier development machine had Clang 10, which is why the repository's `AGENTS.md` specifies the VM test engine. Keep using `blood test --engine vm` for the baseline; do not attempt a native build until the host compiler meets the requirement.

### Phase 0 status

Phase 0 is not marked complete until the local machine has confirmed the pinned Blood version and produced baseline results for `blood check` and `blood test --engine vm`. Repository documentation and manifest updates are complete, but they do not prove that the user's local environment has been verified.

## Development commands

From the repository root:

```bash
# Type/check the package
blood check

# Run tests using the VM engine
blood test --engine vm
```

Use the VM test command while the host compiler is below the native-build requirement. Re-check the toolchain before switching engines.

## Security principles

1. **Deny by default.** Unknown operations, tools, paths, commands, and permissions are rejected.
2. **The policy is enforced in code.** A system prompt is not a security boundary.
3. **No arbitrary shell strings.** If command execution is added, invoke fixed executables with structured arguments; do not build a shell command from model output.
4. **Keep the workspace isolated.** File operations must remain inside the configured workspace after resolving paths and handling symlinks safely.
5. **Require explicit write permission.** The first agent mode should be read-only.
6. **Keep credentials out of source control and logs.** Provider keys must come from local configuration or environment variables.
7. **Bound execution.** Limit model turns, tool output, file sizes, HTTP responses, and process duration.
8. **Test with mocks.** Automated tests should not require a live model or paid API calls.

## Contributing / implementation workflow

- Work on one roadmap phase at a time.
- Keep changes small and reviewable.
- Check the Blood guide before using standard-library APIs.
- Run `blood check` and `blood test --engine vm` after relevant changes.
- Add tests for both allowed and denied behaviour.
- Update this README when implementation status or commands change.

## License

No license is declared in this repository yet. Until a license is added, do not assume that the code is available for unrestricted reuse.
