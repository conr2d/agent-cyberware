---
name: non-interactive
description: Canonical non-interactive (headless) invocation patterns and silent-failure traps for the Claude Code, Codex, and Antigravity (agy) CLIs, with opt-in references for opencode, hermes, grok, Devin, and Pi coding agent. Use whenever spawning any of these non-interactively — Bash tool, scripts, CI, or any subprocess driver.
user-invocable: true
---

# Driving AI CLIs non-interactively

The minimum you need to drive Claude Code, Codex, or Antigravity (`agy`) from a subprocess
without getting it wrong. All CLI behavior here was executed, not read off `--help` (terms
notes in `references/agy.md` are document-grade).
**Last verified: 2026-12-26** (Claude Code 2.1.358, Codex 0.180.0, agy 1.6.4).

When the CLI disagrees with this file, the CLI is right — see `references/verify.md`.

## Quick reference

| | Prompt | Stdin | JSON out | Resume | Auth |
|---|---|---|---|---|---|
| **Claude** | `-p` (argv) | `-p` w/o arg + stdin ✅ | `--output-format json` | `--session-id <uuid>` then `--resume <id>` | `ANTHROPIC_API_KEY`, else subscription OAuth |
| **Codex** | `exec` (argv) or `exec -` | `exec -` ✅ | `--json` (JSONL) | `exec resume <id\|name> -` | `OPENAI_API_KEY`, else subscription OAuth |
| **agy** | `-p "<prompt>"` or stdin | plain text w/o `-p` ✅ (`-p` drops stdin) | `--output-format json` | `--conversation <id>` | Google OAuth (tested); see `agy.md` |

## Canonical commands

```bash
# Prompts go on stdin: one argv string is capped near 128KB on Linux (MAX_ARG_STRLEN).
# Claude — pin your own session id if you will resume
claude --session-id "$(uuidgen)" -p --output-format json --model sonnet < prompt.txt
claude --resume "<sessionId>"    -p --output-format json --model sonnet < followup.txt

# Codex — --skip-git-repo-check is required outside a git repo; resume is a subcommand; -p here is --profile
codex exec - --model gpt-6.2-sol --json --skip-git-repo-check --strict-config \
  -c approval_policy=never --effort medium -o out.txt < prompt.txt
codex exec resume "<threadId>" - --json --skip-git-repo-check --strict-config < followup.txt

# agy — stdin with no -p, or inline -p alone (never both); -c is --continue, not id resume
agy --model gemini-4-carbon-low --output-format json < prompt.txt
agy --conversation "<uuid>" -p "<followup>" --model gemini-4-carbon-low --output-format json
```

## Reading the output

| | text | session id | success |
|---|---|---|---|
| Claude (`json`) | `.result` | `.session_id` | `.is_error == false && .subtype == "success"` |
| Codex (`--json` JSONL) | `item.completed` (`item.type=="agent_message"`) → `.item.text`, or `-o <file>` | `thread.started` → `.thread_id` | `turn.completed` arrives (carries `.usage`) |
| agy (`json`) | `.response` (has trailing newline) | `.conversation_id` | `.status == "SUCCESS" && .response != "" && !.denied_actions` |

Claude also carries `modelUsage` (the resolved model id), `permission_denials` (check it when
a tool-using run underdelivers), `total_cost_usd`, `stop_reason`, and `terminal_reason`. Codex
emits no model on `--json` (plain `exec` prints `model:` and `reasoning effort:` on stderr).
agy adds `.error` on failure, and unlike Claude and Codex its `.response` carries a trailing
newline — strip it before comparing.

## Traps — none of these look like failures to a driver

**Codex ignores an unknown `-c` key instead of failing.** A typo'd or renamed key (such as
`reasoning_effort` instead of `model_reasoning_effort`) is accepted, silently dropped, and the
run proceeds at default. **Pass `--strict-config` in every driver** to turn an unknown `-c` key
into an exit-1 error.

**Codex refuses to run in an untrusted directory with empty stdout.** Exit 1, stderr only
(`Not inside a trusted directory and --skip-git-repo-check was not specified.`). A git repo
passes by default, so this hits scratch directories: pass `--skip-git-repo-check` and check the
exit code, not stdout.

**Claude may hand back a session id it did not persist.** Resuming with the id echoed from `-p`
can fail with `No conversation found`. Generate a UUID up front, pass `--session-id <uuid>` on
the first call, and trust your own id (`--fork-session` to branch).

**agy drops stdin silently when `-p` is also passed.** `-p` wins and the attached pipe is
discarded at exit 0 with no warning or `.error`. Send the prompt one way per call.

**agy reports a denied tool as `SUCCESS` at exit 0.** When a tool requires approval (e.g.
without `--dangerously-skip-permissions` or a matching `permissions.allow` rule), a print run
exits 0 with `status: "SUCCESS"`, empty `.response`, no `.error`, and `.denied_actions`
populated. Check all three fields.

## Going further

- Models, effort levels, and fast/default/strong routing → `references/models.md`
- Live verification commands and probes → `references/verify.md`
- agy `stream-json` multi-turn mode, terms boundaries (no raw model proxy / OAuth extraction),
  and agy-specific details → `references/agy.md`
- Outer sandboxes (bwrap, srt, containers) → `references/sandboxed.md`

**Additional support, on request only** (open only when the caller names the CLI):
`references/opencode.md` (`opencode run`, own API key / free catalog);
`references/hermes.md` (local; has a precondition that must be read before dispatching);
`references/grok.md` (`grok -p`, grok.com session or `XAI_API_KEY`);
`references/devin.md` (`devin -p`, Devin account, SWE-2 models);
`references/pi.md` (Pi coding agent as a local diff reviewer).
