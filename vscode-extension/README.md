[![VS Marketplace](https://vsmarketplacebadges.dev/version/ShunsukeF.shintoghi.svg)](https://marketplace.visualstudio.com/items?itemName=ShunsukeF.shintoghi)
[![Install in VS Code](https://img.shields.io/badge/install-VS%20Code-007ACC?logo=visualstudiocode&logoColor=white)](https://marketplace.visualstudio.com/items?itemName=ShunsukeF.shintoghi)
[![License: MIT](https://img.shields.io/github/license/furukawa658/zuma)](https://github.com/furukawa658/zuma/blob/main/LICENSE)

![ContextTrim reduces a 137,000-character log to a compact diagnostic and matching Git diff](https://raw.githubusercontent.com/furukawa658/zuma/main/vscode-extension/media/context-to-fix.gif)

ContextTrim turns a large build or test log into the code location and Git diff needed for the next fix.

> **New installations:** install `ShunsukeF.shintoghi`. ContextTrim is maintained there with Shintoghi, Hyogi, and THINK-X-RAY. The standalone `ShunsukeF.inazuma-pwsh` Marketplace listing is no longer published; existing installations keep their compatibility IDs. Existing `inazumaPwsh.*` settings and `contexttrim_*` tools are unchanged.

# ContextTrim - AI Context & Log Compressor

[Japanese README](https://github.com/furukawa658/zuma/blob/main/vscode-extension/README.ja.md)

**For AI coding agents that lose useful context to giant logs, broad file reads, and repeated failures.**

**Keep AI coding agents focused by trimming large logs, file reads, and repeated failures.**

ContextTrim keeps Copilot and Claude Code focused on the failure that matters. In the packaged 137,000-character benchmark, it returns about 1% of the source, including the likely implementation symbol and matching Git diff. A circuit breaker can stop the agent when the same command, failure, and diff repeat.

- **Compress large diagnostics:** Return a bounded, actionable result instead of replaying a complete build or test log.
- **Read only relevant code:** Inspect outlines, symbols, line ranges, and matching Git diff hunks.
- **Stop repeated fixes:** Block an unchanged failure-and-diff loop before it consumes more context.
- **Run locally:** The Rust-first core uses no ContextTrim-operated external service. PowerShell is optional for non-shell tools.
- **Connect with existing agents:** VS Code registers the server for Copilot Chat; Claude Code can register the native executable.

[Install from VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=ShunsukeF.shintoghi) | [GitHub repository](https://github.com/furukawa658/zuma) | [Release history](https://github.com/furukawa658/zuma/blob/main/CHANGELOG.md)

## When ContextTrim helps most

| Without ContextTrim | With ContextTrim |
| --- | --- |
| Read the full build or test log after every failure | Receive grouped errors, the likely symbol, bounded source, and the matching Git diff |
| Repeat the same command while the failure and diff stay unchanged | Trip an execution gate and select an affected test or a narrower check |
| Reopen an entire file or earlier chat to recover context | Read the exact section, query stored evidence, or prepare a bounded handoff |
| Keep implementation, test, and log details in the next prompt | Keep facts and verification results in local, queryable context records |

Typical workflows include fixing a .NET or TypeScript build, narrowing Playwright or pytest failures, reviewing changed symbols before a fix, and continuing a long task in a fresh chat without replaying the old transcript.

## Measured context savings

These tests compare returned response characters with source characters. They are not whole-chat token or billing measurements.

| Scenario | Raw source | ContextTrim response | Returned |
| --- | ---: | --- | ---: |
| 137,000-character execution log | 137,000 chars | `summarize_log` | **1%** (about 1,370) |
| Appended one-line log delta | 137,000+ chars | `query_capsule` | **0.125%** |
| 68,000-character Markdown design | 68,000 chars | `peek_file` | **7%** (about 4,760) |
| 300 KB chat session handoff | 300 KB | `contexttrim_handoff` | **under 2%** (capped at 6,000) |

## Quick start

### VS Code and Copilot Chat

```text
ext install ShunsukeF.shintoghi
```

1. Trust the workspace, start the MCP server, and approve its tools.
2. Run **ContextTrim: Setup Agent Instructions** from the Command Palette.
3. Build or test normally. A structured failure can include `diagnosticContext`, `code`, and `gitDiff`.

The extension registers its platform binary, MCP provider, and PowerShell worker automatically; no `mcp.json` entry is required.

### Claude Code

1. Download the matching platform VSIX from [GitHub Releases](https://github.com/furukawa658/zuma/releases) and extract it.
2. Keep the files together under `server/<runtime>/`.
3. Register the executable with `claude mcp add contexttrim -- /absolute/path/to/InazumaPwsh` (`InazumaPwsh.exe` on Windows).
4. Add the routing rules from **ContextTrim: Setup Agent Instructions** to `CLAUDE.md`.

PowerShell 7 is optional. Only `contexttrim_shell` requires it; file reading, diagnostics, and other tools remain available without `pwsh`.

## Why choose ContextTrim

- **Start with the likely fix.** Attach the likely production symbol and matching Git diff hunk instead of asking the agent to read the whole failure path.
- **Inspect only what matters.** Read outlines, symbols, line ranges, grouped log errors, and bounded evidence capsules.
- **Skip unchanged reads.** Repeated file and log reads return a compact duplicate marker while the source is unchanged.
- **Break repeated failures.** A circuit breaker trips when the same command, failure, and Git diff repeat.
- **Run checks in scope.** Select affected tests and return only new compiler, lint, build, and test regressions.
- **Preserve optional shell state.** Reuse PowerShell variables, modules, imports, and the working directory in a dedicated session.
- **Hand off a bounded next step.** Move the goal, Git state, verification, and next action into a fresh chat without replaying the prior transcript.

![Measured before-and-after context reduction](https://raw.githubusercontent.com/furukawa658/zuma/main/vscode-extension/media/before-after.gif)

## Measured context reduction

On a 137,000-character log, ContextTrim returned a `store_capsule` response of 0.318% of the source size and a Delta Context response of 0.125% after the log grew by one line. The 2.0 API exposes seven purpose-based routers and preserves direct internal action calls for the C# bridge. The packaged smoke test checks capsule budgets, context storage, compilation, parallel execution, cancellation, build, handoff, and parent lifetime.

These figures measure serialized MCP response characters against source characters. They are reproducible response-budget checks, not whole-chat token or billing measurements. The packaged real-smoke test, which CI runs on Windows, Linux, and macOS, fails if the initial response reaches 5% of the source or the delta response reaches 1%.

<details>
<summary>Explore all 7 purpose-built routers and compatibility tools</summary>

## Available Tools (7 Routers)

| Router | Operations |
| --- | --- |
| `contexttrim_task` | `set`, `get`, `clear` |
| `contexttrim_shell` | `execute`, `reset_session`, `list_sessions` |
| `contexttrim_verify` | `verify_all`, build, test, lint, type-check, and affected-test runners |
| `contexttrim_read` | File outlines, sections, symbols, log summaries, file search, and trace inspection |
| `contexttrim_evidence` | Capsules, semantic Git diff, context memory, compilation, and read planning |
| `contexttrim_guard` | `get`, `set`, `reset` execution-loop protection and `set_budget`, `clear_budget` output budgets |
| `contexttrim_handoff` | `prepare` a bounded chat handoff |

Clients should use the routers and pass the operation that selects the internal implementation.


### Task anchor

| Tool | Purpose |
| --- | --- |
| `set_task_anchor` | Register the current goal, target, acceptance criteria, out-of-scope items, and absolute allowed paths. ContextTrim appends the anchor to later tool responses. |
| `get_task_anchor` | Return the active task anchor. |
| `clear_task_anchor` | Clear the active task anchor after the task is complete or when a new unrelated task starts. |

Set an anchor once at the start of a substantial task and update it when the goal or scope changes. Path-bearing tool calls outside `allowedPaths` return a `scopeWarnings` entry; this is a reminder, not a filesystem sandbox. Anchor state stays in the ContextTrim server process and is not persisted with the chat or included in handoff logs.

### Execution Gate

| Tool | Purpose |
| --- | --- |
| `get_execution_gate` | Return the current `manual`, `incremental`, or `milestone` mode, repeat threshold, and tripped circuits. |
| `set_execution_gate` | Change the mode and gate thresholds for the current server process. |
| `reset_execution_gate` | Clear repeat-failure history and tripped circuit state. |

The circuit breaker is shared by typed diagnostic tools and test commands run through `execute_powershell`. It compares the command, structured failure signature, and Git diff. The default threshold is three identical failures. In `incremental` mode, an unscoped full test run is blocked and the agent is directed to `run_affected_tests` or a specific test target. `milestone` permits full suites.

### Persistent PowerShell 7 Sessions

| Tool | Purpose |
| --- | --- |
| `execute_powershell` | Run a script in a persistent session and return structured data, output, errors, exit code, and `fullLogPath` when truncated. |
| `list_powershell_sessions` | List active sessions with location, creation time, last-used time, and busy state. |
| `reset_powershell_session` | Recreate one worker and its session state. Files and OS environment settings are not reverted. |

### Structured diagnostics

| Tool | Purpose |
| --- | --- |
| `run_dotnet_build` | Run a build and return the exit code and SARIF compiler diagnostics. Warnings are omitted by default. |
| `run_dotnet_test` | Run `dotnet test` and return test counts and failures with file, line, message, and stack from its TRX reports. |
| `run_affected_tests` | Select tests from Git changes, untracked files, naming conventions, and relative imports, then run each detected runner once. |
| `verify_all` | Build an ordered verification plan from Git changes, stop at the first failed step, and run affected tests last. |
| `run_playwright` | Run locally installed Playwright and return test counts, failures, and attachment paths from its JSON report. |
| `inspect_playwright_trace` | Inspect a trace ZIP for failed actions, HTTP and console errors, and a DOM excerpt. |
| `run_bun_test` | Run `bun test` and return test counts and failures with file, line, message, and stack from its JUnit XML report. |
| `run_pytest` | Run pytest and return test counts and failures with file, line, and message from its JUnit XML report. |
| `run_vitest` | Run locally installed Vitest once (`vitest run`) and return test counts, failures, and file-level errors from its JSON report. |
| `run_tsc` | Run the locally installed TypeScript compiler (`tsc --noEmit`) and return diagnostics with file, line, column, code, and message. |
| `run_eslint` | Run the locally installed ESLint and return counts, per-rule counts, and problems with file, line, column, rule, and message. |
| `run_cargo_check` | Run `cargo check` and return Rust compiler errors and warnings with file, line, column, code, and message. |

### File and log reading

| Tool | Purpose |
| --- | --- |
| `peek_file` | Return a text file's type, encoding, line count, outline with line ranges, and a `FULL` or `PARTIAL` reading recommendation. |
| `read_section` | Return one outline entry by title search, or a line range, with line numbers and a `nextLine` for continuation. |
| `read_symbol` | Return one exact named declaration from a code file, including decorators and the complete symbol range. Overloads can be selected with `occurrence`. |
| `summarize_log` | Group matching log lines with counts and context, and return the last lines of the log. |
| `search_files` | Search text files under a directory with a regex and return per-file match counts and the first matching lines. |

Exact repeated `peek_file`, `read_section`, `read_symbol`, and `summarize_log` calls for the same file version return `status: "duplicate"` and omit the prior response body for five minutes. A changed file size or timestamp automatically invalidates the marker.

### Evidence capsules

| Tool | Purpose |
| --- | --- |
| `store_capsule` | Save a local file or supplied text as content-addressed evidence and return a compact capsule ID, source hash, counts, and query hint. |
| `query_capsule` | Return selected lines, regular-expression matches, or the appended delta from `baseCapsuleId`, omitting lines already returned in the same server process. |

Prefer `sourcePath` over `content` so large evidence does not enter the chat request. Capsules are local temporary plaintext, deduplicated by content hash, and limited to 20 MB each, 100 capsules, 200 MB total, and three days. Potential credentials or sensitive URLs block content from `query_capsule`; the local capsule remains available to the operating-system user. `ZUMA_CAPSULE_DIRECTORY` can override the default `%TEMP%/inazuma-pwsh-capsules` location.

### Context engine

| Tool | Purpose |
| --- | --- |
| `semantic_git_diff` | Compare a worktree with a Git revision and return declaration-level additions, removals, and modifications instead of a raw text diff. |
| `analyze_impact` | Return bounded changed symbols, syntactic callers, affected tests, risk, scope breaches, and recommended next actions for a change. |
| `remember_context` | Persist a fact, decision, unknown, next action, or invalidation marker under a stable key. |
| `query_context` | Search active structured records for one workspace without replaying prior source text. |
| `compile_context` | Compile the current Goal, Facts, Decisions, Unknowns, NextAction, Invalidated records, and evidence references under a character budget. |
| `plan_context_read` | Rank changed files, symbols, sections, and relative dependencies to propose the smallest next read for a question. |

Context records are local plaintext JSONL files separated by workspace hash under `%TEMP%/inazuma-pwsh-context`. Reusing a kind and key deactivates the older value; an `invalidated` record removes an old key from active queries. Secret-like values are redacted before storage. `ZUMA_CONTEXT_DIRECTORY` overrides the directory. No cloud service or model is called.

### Chat handoff

| Tool | Operation | Purpose |
| --- | --- | --- |
| `contexttrim_handoff` | `prepare` | Replays an explicitly selected VS Code chat session and returns a bounded local summary with Git state, the latest ContextTrim verification, and the next action. |

Handoff access is disabled by default. Enable `inazumaPwsh.handoff.enabled` in a trusted workspace, then call `contexttrim_handoff` with `operation: prepare` without a session to list candidates. Select one `sessionId` or `sessionPath` for a second call and pass `nextActionHint`. ContextTrim does not read an unsent editor draft as the next action, never silently chooses the newest chat, and never saves the handoff unless a client explicitly keeps the returned text.

### Native Rust + C# Architecture

Every packaged platform starts the Rust MCP front end for UTF-8 Markdown and code outlines, explicit line ranges, Git-aware search, log summaries, C#/TypeScript Tree-sitter symbol parsing, semantic diffs, and impact analysis. It forwards PowerShell sessions, unsupported languages, non-UTF-8 fallback, and build/test diagnostics to the self-contained C# compatibility core when required.

### Asynchronous tool calls

Clients using MCP protocol revision `2026-07-28` and the `io.modelcontextprotocol/tasks` extension can request PowerShell, build, test, lint, and type-check tools as MCP Tasks. Clients without Tasks opt-in retain synchronous responses. File-reading, log, and trace tools remain synchronous.

</details>

## Try it in a chat

After installing the extension and approving its MCP tools, ask your agent to use ContextTrim. For example:

- "Use a dedicated ContextTrim session for this chat. Set a task anchor for the target, acceptance criteria, and allowed paths. Load my module, then reuse it for the next commands."
- "Build this .NET project with ContextTrim. Keep the task anchor focused on this build, then show the compiler errors first and consult the full log if compilation is outside the report."
- "Run this project's Playwright tests and summarize the failures and available trace paths."
- "Inspect this Playwright trace for failed actions, HTTP errors, and console errors."
- "Run the pytest suite with ContextTrim and fix the first failure."
- "Run `bun test` with ContextTrim and show me the failing files and lines."
- "Run Vitest with ContextTrim for `src/utils` only and explain why the import failed."
- "Peek at this design document with ContextTrim, then read only the section about approvals."
- "Read the `RunAsync` symbol in this C# file, then fix the cancellation path."
- "Summarize the errors in this build log with ContextTrim before opening it."
- "List safe chat-handoff candidates, let me choose one, then prepare the next chat context."

The agent must choose and reuse a unique `sessionId` to keep chat state separate. Trace inspection complements browser-based visual checks; it does not verify how a page looks.

## Recent highlights

- **2.0.0:** Renamed the public product to ContextTrim and replaced the seven Zuma tool names with descriptive ContextTrim routers.
- **1.3.x:** Added measured context savings, a PowerShell-free Rust core, predictive impact context, and packaged comparison media.
- **1.2.x:** Added workspace-scoped handoff, predictive failure diagnostics, agent-instruction setup, and visible loop protection.

See [CHANGELOG.md](https://github.com/furukawa658/zuma/blob/main/CHANGELOG.md) for the full release history.

## Requirements and installation

- VS Code 1.101 or later. Windows x64 is the verified platform; Linux (x64, arm64) and macOS (x64, arm64) are supported but experimental (see "Notes").
- PowerShell 7 (`pwsh.exe` on Windows, `pwsh` on Linux/macOS) is optional. It is resolved only on the first `contexttrim_shell` call. The server searches `PATH` and standard install locations, or uses the `inazumaPwsh.pwshPath` setting / `INAZUMA_PWSH_PATH`. When unavailable, non-shell tools continue to work and `contexttrim_shell` returns `PWSH_NOT_FOUND` with installation guidance.
- The extension bundles a Rust MCP server, a self-contained C# compatibility core, and the worker script (`powershell-worker.ps1`) for every platform. The worker starts only when a persistent PowerShell session is created.
- A trusted workspace. The extension runs in the local extension host, including when a remote workspace is open; it does not switch to the remote shell or filesystem.
- Install the VSIX for your platform (win32-x64, linux-x64, linux-arm64, darwin-x64 or darwin-arm64) using **Extensions: Install from VSIX** or from the Visual Studio Code Marketplace. The extension registers its MCP server automatically; no `mcp.json` entry is required. Follow VS Code's prompts to trust the workspace, start the server, and approve tool calls.
- Build diagnostics require the .NET SDK; Playwright diagnostics require Node.js and a locally installed Playwright package. `run_bun_test` requires Bun on `PATH`, `run_pytest` requires a Python interpreter with pytest installed, and `run_vitest` requires Node.js and a locally installed Vitest package.

## Related tools

| When you need... | Extension | Role |
| --- | --- | --- |
| Long-term recall across chats | [Kioku](https://marketplace.visualstudio.com/items?itemName=ShunsukeF.kioku-search) | Saves and searches lessons from earlier tasks. |
| Overnight continuation with a credit limit | [Eien](https://marketplace.visualstudio.com/items?itemName=ShunsukeF.eien) | Resumes stalled work and stops at the configured budget. |
| A fresh chat before context gets overloaded | [Tsugi](https://marketplace.visualstudio.com/items?itemName=ShunsukeF.tsugi) | Creates a reviewed handoff prompt for the next chat. |
| A reusable workflow from a completed task | [Waza](https://marketplace.visualstudio.com/items?itemName=ShunsukeF.waza) | Compiles a selected workflow into an Agent Skill. |

The ContextTrim project code is licensed under the MIT License, copyright 2026 Shunsuke F. Bundled third-party components retain their own licenses; see `LICENSE` and `THIRD-PARTY-NOTICES.txt` for details. Repository: https://github.com/furukawa658/zuma

## Notes

- ContextTrim was formerly Zuma and InazumaPwsh. The Marketplace extension ID (`ShunsukeF.shintoghi`), setting keys (`inazumaPwsh.*`), environment variables, executable names, and log folder retain their earlier identifiers so existing installations continue to update.
- Linux and macOS are experimental. On Linux/macOS there is no Job Object, so workers may be orphaned if the server process crashes.
- Details on sessions, output limits, cancellation, execution gates, and building from source are in [docs/reference.md](https://github.com/furukawa658/zuma/blob/main/docs/reference.md).

### Sessions and output

- Choose a unique `sessionId` for each chat and reuse it within that chat. If omitted, calls share the `default` session. Calls with the same ID run sequentially; different IDs can run concurrently.
- Variables, modules, and the current location are retained per session until `reset_powershell_session` or an unexpected worker process termination. This separation is not a security boundary.
- There are at most six sessions, including `default`. Idle sessions expire after 10 minutes.
- `maxOutputChars` limits `output` to 1,000 through 50,000 characters, with a default of 6,000. When output is truncated, the full log is saved locally.

Timeouts, `compactResponse`, Python standard input, MCP Tasks, execution gates, and the limits of each diagnostic tool are described in [docs/reference.md](https://github.com/furukawa658/zuma/blob/main/docs/reference.md).

### Safety and logs

Scripts run with the current user's permissions. ContextTrim is not a security sandbox, and syntax checks do not restrict unauthorized system operations. Connect only trusted local clients, and do not put credentials in scripts. Avoid interactive commands, GUI prompts, authentication prompts, and elevation requests.

Full logs are saved as UTF-8 under `%TEMP%/inazuma-pwsh-logs/`. `fullLogPath` identifies an execution log; `fullReportPath`, when present, identifies detailed structured diagnostics. Logs older than 3 days, or beyond 200 MB in total, are deleted at server startup, and they may contain sensitive output. Review and remove them when no longer needed.

Cancellation and timeout behavior is described in [docs/reference.md](https://github.com/furukawa658/zuma/blob/main/docs/reference.md).

### Build and verification

Build commands, reproducibility notes, and the limits of the test suite are in [docs/reference.md](https://github.com/furukawa658/zuma/blob/main/docs/reference.md).
