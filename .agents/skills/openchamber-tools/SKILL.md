---
name: openchamber-tools
description: Use when choosing how to do a job OpenChamber and OpenCode could both do — running the app, opening or driving a page, reading a terminal, creating sessions or worktrees, saving notes or memory, scheduling work, checking usage, asking for a secret, or fanning out agents. Covers built-in first, runtime availability, and the fallback for each job.
---

# OpenChamber Tools

## Core Principle

Use the built-in when it owns the state or the surface. The built-ins are not convenience wrappers: they carry the session attribution, permissions, and user-visible state the app shows. A shell workaround can pass while the product's own path is broken.

Availability is part of the rule, not an exception bolted on. OpenChamber already writes a session's tool guidance only for the tools that agent may use (`packages/web/server/lib/session-knowledge`). "Always built-in" would tell a VS Code session or a remote OpenCode session to call tools it does not have.

Fall back only when:

- the tool is absent in this runtime (remote OpenCode, VS Code, a web tab for browser actions),
- the user turned it off in Settings → General → OpenChamber Tools, or the agent's permission denies it,
- the job is low-level proof the built-in cannot see (Electron main/preload, packaged auth, performance traces, drag hit-testing),
- the project has no action, terminal, note, or page for the job.

Say the reason in one clause when you fall back. A setting that is off is the user's choice; do not turn it on yourself to finish a task.

## Decide In This Order

1. **Does OpenChamber own the state?** If the job reads or changes what the app shows — a session, worktree, project action, terminal, browser panel, note, memory, schedule, usage sample, secret card, or page in the chat — use the built-in.
2. **Do I have it here?** Check the runtime, the setting, and the agent's permission against *Availability*. A tool that is off, denied, or absent is not a reason to fake it; use the fallback and say why.
3. **Is this low-level proof?** Electron main/preload, packaged-app auth, performance traces, drag hit-testing, and the isolated live-dev harness need CDP. Use their documented route; the browser panel cannot see those.
4. **Otherwise** use OpenCode's own tools (`read`, `grep`, `edit`, `shell`, tests) for repository work. OpenChamber does not wrap file edits, searches, or test runs.

## What Each Built-in Owns

| Job | Built-in | Why it is the default | Fallback, and when |
|---|---|---|---|
| Look at or drive a page in this app | `openchamber_web` | It is the page the user sees, with their logins and annotations; a change verified there is verified where it ships | External Chrome or Playwright only for Electron main/preload, packaged auth, performance, or a page the panel cannot reach |
| Run or stop the app | `openchamber_actions` | Runs the user's saved command in the actions menu; when the user already runs it, the tool uses their run and does not start a second copy | Shell when the project has no action, the tool is off, or you need a one-off command |
| Read the user's terminal | `openchamber_terminal` | Reads the replay the panel shows, as plain text, read-only | `pty_*` only for a terminal you own |
| Sessions, worktrees, models, showing a file | `openchamber` | Same sessions, worktrees, machine targets, attribution, and permissions the app uses | OpenCode or HTTP when the tool is absent (remote server, VS Code) |
| Notes, todos, plans; durable preferences | `openchamber_knowledge`; `openchamber_memory` | Writes the Project Knowledge and Memory panels, attributed to the session; memory reaches the user across sessions | Project instruction files for project rules; a repo doc only when the content belongs in the repository |
| Schedules; usage limits | `openchamber_schedule`; `openchamber_usage` | The task appears in the app with its runs and owner machine; usage is the same sample Settings → Usage shows | System cron only when OpenChamber cannot run it; the provider dashboard when the tool has no answer |
| Many independent agents | `openchamber_workflow` | The run is visible, resumable, and gets a model per phase | A subagent for one or two pieces |
| Secrets; choices and pages | `openchamber_secret`; `openchamber_render` (quick pick: `question`) | A private card for a secret; a structured choice or page in the chat | Plain text only when no UI fits; never a secret in chat, logs, or the repo |
| Notify | `openchamber_notify` | A notification outside the chat for a finished long task or a blocked user | A plain reply when it is off; never for every turn |

Off by default: memory, notify, usage, terminal, actions, image, workflow. On: control, schedule, web, knowledge, render, secret. Read usage once per decision, and never poll.

## Availability

| Setup | What you can rely on |
|---|---|
| Desktop app, managed local OpenCode | Every tool the agent is allowed and the user has on. The browser panel can drive; actions and terminal need their settings. |
| Web tab, managed local OpenCode | Control, knowledge, memory, schedule, usage, render and secret can work. The browser panel only displays a page; it cannot inspect, annotate, or drive it. |
| VS Code extension | No OpenChamber tools and no browser panel. Use VS Code's tools and the documented web/desktop route. |
| Remote OpenCode server | No OpenChamber tools; use OpenCode tools or the server API. |
| Local external OpenCode server | The tools appear only after the OpenChamber plugin is registered; otherwise use OpenCode. |
| Agent permission denies a tool | The tool is not offered; fall back rather than asking the user to change permissions mid-task. |

Project actions are also withheld inside an isolated space. That is a boundary, not a missing setting.

Most of these are registered behind Code Mode: call `tools.openchamber_*` inside `execute`, or the tool directly when `execute` is unavailable. `openchamber_render`, `openchamber_secret`, `openchamber_image`, and `openchamber_workflow` are direct. `openchamber_workflow_answer` and `openchamber_report` belong to sessions another agent runs; do not reach for them in ordinary work.

## Dev And Proof

- Preview a dev server in the in-app Browser panel (`http://localhost:<port>`), not in a second Chrome. The panel is a browser, not a second server.
- A built-in that writes — session, action, memory, knowledge, schedule — runs against an isolated dev instance when the work is a test. Never seed the user's own app data.
- The panel is the proof for UI: use `browser.inspect` for computed styles and `browser.snapshot` for structure, not a screenshot alone.
- To change the browser panel itself, use `electron:dev` and its control route. The panel cannot drive its own unrebuilt code.
- External Chrome is for low-level work. Launch it with `--disable-features=MacAppCodeSignClone` (`scripts/perf/cdp.mjs` does), or macOS copies the 1.4 GB app into `$TMPDIR`.

## Anti-Patterns

- `bun run dev` in a shell when the project has a dev Action.
- An external Chrome screenshot as proof of an in-app page.
- `pty_*` to read the user's terminal.
- Writing notes or memory into repo files when the app owns them.
- Cron or launchd for a task the schedule tool can run.
- Asking for a secret in chat.
- Turning a setting on yourself to make a built-in available.
