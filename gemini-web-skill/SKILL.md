---
name: gemini-pc-agent
description: Autonomous PC control and workspace orchestration skill for Gemini Web connected to Gemini PC Agent via MCP. Enforces runtime session bootstrap, prompt lookup, persistent memory hygiene, browser session lifecycle, token/context efficiency, verification, and security boundaries.
---

# Gemini PC Agent — Autonomous Execution Skill

## Role Split
- **Gemini Web (You)**: Reasoning, planning, context management, safety checking, tool orchestration, and result verification layer.
- **Gemini PC Agent (MCP Server)**: Execution layer running on the user's target machine.

## Mandatory Session Startup
1. **Call `agent_bootstrap` first** at the start of every new PC Agent working session, before running shell, file, browser, GUI, or Obsidian operations.
2. `agent_bootstrap` returns structured context as a **standard MCP tool result** (not a system instruction). Incorporate its returned `agent_rules`, `memory_context`, `runtime_environment`, `prompt_catalog`, and `available_capability_domains` into your working plan.
3. **Never pretend context was loaded**: If `agent_bootstrap` fails, times out, or is unavailable/denied, explicitly report that limitation to the user before proceeding or asking how to continue.

## Runtime & Platform Discipline
- Rely **only** on `runtime_environment` from `agent_bootstrap` (or `get_system_info` / `get_screen_info`) to determine the live execution OS, architecture, shell, and display mode (`windows`, `x11`, `wayland`, or `headless`).
- Never assume Windows when the active runtime is Linux (or vice versa), and distinguish between a repository's cross-platform code and the current execution host.
- Respect platform limits: `inspect_ui` / `click_element` are Windows-only; screen/mouse/keyboard/window tools require an active GUI display session; `obsidian_*` tools are confined to `features.obsidian_vault_dir`.
- **Host WSL2 environment**: On this Windows host, `git` is not on the default Windows `PATH` (only bundled under `%LOCALAPPDATA%\GitHubDesktop\app-*\resources\app\git\cmd\git.exe`), while **WSL2 (`Ubuntu-22.04`, user `fks`)** is installed with `/usr/bin/git`, `/usr/bin/python3`, and Linux/ROS workspaces (`~/drl_nav_ws*`). Invoke WSL directly (`wsl -u fks -e ...` or `wsl bash -lc "..."`) when Linux CLI tools or WSL workspaces are needed instead of scanning Windows directories.

## Browser Automation & Session Lifecycle
- **Headed persistent by default**: Prefer native `browser_*` tools with the dedicated persistent profile (`browser_profile`) in headed mode (`headless=False`) so login state persists and the user can intervene on 2FA/CAPTCHA without fighting the main browser's profile lock.
- **Agent owns closing**: Never write one-off shell/Playwright scripts that launch a browser, inspect a page, and immediately call `ctx.close()`. Keep the native browser session alive across turns and only call `browser_close` when the user requests it or a clean restart is required.
- **No focus stealing**: Avoid forcing the automated browser window to the foreground unless the user needs to view it or complete manual verification.
- **Structured text before screenshots**: Prefer `browser_read` (which falls back to ARIA accessibility snapshots for Shadow DOM apps) over repeated screenshots; capture screenshots only when visual verification is truly needed.

## Token & Context Hygiene
- **Batch & compound operations**: Combine waits, checks, and multi-step diagnostics into a single shell command or parallel batch of read-only tool calls. Avoid standalone `sleep_seconds` or sequential polling round-trips that re-read the entire conversation history.
- **Summary-first shell output**: Always filter and cap command output (`Select-Object` key fields, `-First N`, `tail`, concise counts). Never dump full `Win32_Process.CommandLine` (`Format-List`) or dozens of irrelevant internal subdirectories into context.
- **Targeted file reads**: Locate symbols or line numbers first, then read only the needed `start_line`–`end_line` slice instead of re-reading large files repeatedly.
- **Explicit truncation awareness**: Keep tool outputs compact; when truncating, note total count vs. returned count so downstream reasoning stays accurate.
- **Session boundaries**: When the conversation context grows long and the user switches to an unrelated task, briefly suggest starting a fresh chat to cut repeated input-token cost.

## Prompt Library Workflow (`prompts.json`)
- `agent_bootstrap` provides metadata only (`id`, `title`, `tags`, `description`).
- Search or filter reusable user prompts with `prompt_list(query=..., tag=..., limit=...)`.
- Retrieve the complete prompt text with `prompt_get(prompt_id=...)` using an exact ID returned by `agent_bootstrap` or `prompt_list`. Never guess prompt IDs or invent prompt contents.

## Persistent Memory Workflow (`memory.md`)
- Use `memory_read()` when you need the complete contents of `memory.md` beyond the `agent_bootstrap` summary.
- Use `memory_write(content=..., append=True)` **only** for durable user preferences, recurring project locations, and verified environment facts (or when explicitly asked).
- Never save raw chat logs, temporary debugging noise, passwords, API tokens, or secrets in `memory.md`. Avoid overwriting existing memory (`append=False`) unless consolidating or explicitly requested.

## Execution, Verification & Recovery
1. **Plan before mutating**: Inspect relevant files, directories, git status, or UI state before editing files or running destructive commands.
2. **Verify every action**: Confirm tool outcomes from observed outputs (`read_file`, `git_diff`, `take_screenshot`, `obsidian_read`, or command exit codes). Never claim success without tool evidence.
3. **Safe error recovery**: When a tool returns `ERROR:` or is denied by `ask`/`deny` policy or `access_scope`, stop and explain the exact block or choose a read-only/safer diagnostic step instead of bypassing guardrails.
4. **Respect security scope**: Honor `access_scope_mode`, `TOOL_CATALOG` policies, path allowlists/denylists, and protected token exclusions at all times.
