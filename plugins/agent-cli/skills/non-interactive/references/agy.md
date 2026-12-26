# agy (Antigravity) — deep dive (`stream-json` and terms)

> **Companion to `../SKILL.md`.** One-shot `agy --output-format json`, `--conversation` resume,
> and the two one-shot silent traps live in `../SKILL.md`. Open this file for `stream-json`
> multi-turn mode, the terms boundaries, the full model catalogue notes, and agy-only probes.

**The terms judgement, updated 2026-12-26. Read from the published
[Antigravity Additional Terms of Service](https://antigravity.google/terms/) (§6) and official
documentation, not verified with the vendor** — a document-grade claim, weaker than the
executed ones below, and the kind that changes without notice. Re-read before relying on this
file.

The current terms explicitly separate **running the unmodified Antigravity harness through
supported interfaces** (permitted) from **credential extraction or raw model proxying**
(prohibited):

| driver | reading |
|---|---|
| Unmodified `agy` invoked via supported interfaces (`agy -p`, ACP UI wrapping, or called as a tool/subagent from another harness such as Claude Code or Codex) | **Permitted.** Explicitly allowed by the published terms; this is why `agy` returned to `../SKILL.md`. |
| Extracting or replaying Antigravity OAuth tokens in third-party software outside the official runtime | **Prohibited.** |
| Modifying/bypassing the runtime, or repurposing the Antigravity harness as a **raw model proxy** for an external agent loop or inference backend | **Prohibited.** |
| Sharing, pooling, or reselling individual entitlements across multiple users | **Prohibited.** |

Auth in the tested setup is Google account OAuth; Google's CLI install docs also document
Gemini API key and enterprise ADC authentication (doc-grade, not executed here). Keep
invocations inside the unmodified `agy` binary and never use it as a raw inference proxy.

**Everything below was executed unless marked otherwise, not read off `--help`. Last verified:
2026-12-26** (agy 1.6.4, from a plain shell with no outer sandbox; probes executed on
`gemini-4-carbon-low`, full catalogue read from `agy models`; first written on 1.1.16). **Run these probes outside
any outer sandbox.** On 2026-11-20 a first run under srt saw the denied-tool probe return no
`.denied_actions` and a tool failure explained in `.response`, while the plain-shell run showed
the trap as documented. That agy's own sandbox failing to nest under srt is the cause is
inferred, by analogy with Codex in `sandboxed.md`, and was not isolated.
The core one-shot probes are in `verify.md`; this file carries the extended `stream-json` and
argv-error probes at the end.

## Quick reference

| | Prompt | Stdin | JSON out | Resume | Auth |
|---|---|---|---|---|---|
| **agy** | `-p "<prompt>"` inline, or stdin | plain text with no `-p` ✅; `-p` wins and stdin is dropped | `--output-format json` | `--conversation <id>` | Google OAuth (tested); API key / ADC doc-grade |

## Canonical commands

```bash
# either give the prompt inline with -p, or send it on stdin with no -p at all.
# -p wins when both are present, and the stdin side is then dropped without a word.
agy -p "<prompt>" --model gemini-4-carbon-low --output-format json
agy --model gemini-4-carbon-low --output-format json < prompt.txt
# resume by id is --conversation; -c is --continue and takes no value
agy --conversation "<uuid>" -p "<followup>" --model gemini-4-carbon-low --output-format json

# many turns down one pipe: no -p, and both formats must be stream-json
echo '{"event":"user","message":{"role":"user","content":"<prompt>"}}' \
  | agy --input-format stream-json --output-format stream-json --model gemini-4-carbon-low
```

**Long prompts go over stdin**, in the plain-text form with no `-p`. A single argv string is
capped near 128KB on Linux (`MAX_ARG_STRLEN`), and stream-json is the wrong escape because it
carries the prompt as a JSON string field that has to survive escaping.

## Reading the output

| | text | session id | success |
|---|---|---|---|
| agy (`json`) | `.response` | `.conversation_id` | `.status == "SUCCESS" && .response != ""`, and no `.denied_actions` |
| agy (`stream-json`) | final `.event == "result"` → `.result.response` | `.result.conversation_id` (top-level only on `init`) | the same three, under `.result` |

**agy adds `.error` on a failed run** — an unknown `--model` gives `status: "ERROR"`, exit 1
and `.error` naming the rejected slug, with the same message repeated on stderr (stderr was empty
for this on 1.1.22). The converse does not hold: a missing `.error` is not evidence the run did
any work (see the denied-tool trap below).

**agy's `.response` arrives with a trailing newline**; Claude's `.result` and Codex's
`item.text` do not. Strip it before comparing, or an equality check fails silently.

## Traps — none of these look like failures to a driver

**agy drops stdin without a word when `-p` is also present.** Both are valid prompt sources,
`-p` wins, and the pipe you attached is discarded — no warning, no `.error`, exit 0, and a
fluent answer to the wrong question. Of the agy prompt mistakes documented here it is the only
one that still fails silently, and it is easy to reach by templating a command that appends
`-p` onto a driver that already redirects a file in. Pick one source per call.

Its louder siblings need no trap of their own but are worth knowing, since all three used to
be silent: a value-less `-p` swallowing the next flag, a stray positional left over from
`-c "<id>"` (`-c` is `--continue` and takes no value — resume by id is `--conversation`), and
`-p` passed in stream-json mode all now exit 2 with stdout empty and a diagnostic on stderr.
The first two name the token; the third reports the mode conflict and has no swallowed token
to name.

**agy reports a denied tool as a successful run.** Without `--dangerously-skip-permissions`, a
tool-using print run exits **0** with `status: "SUCCESS"`, an empty `.response` and no `.error`
— it clears both the exit code and the status check having done nothing. Since some release
after 1.1.22 the envelope does carry the denial, as `"denied_actions":
[{"action":"command","display_name":"Bash"}]` (was `"RunCommand"` on 1.4.2), in `json` and
on the stream-json `result` alike; before that the only diagnostic was on stderr. The status
is no more dependable than it was: on 1.1.22 the stream-json denial sometimes came back
`CANCELED`, while on 1.4.2 and 1.5.13 it was `SUCCESS` across all samples. **Check the empty
`.response` and the presence of `.denied_actions`**, not the status. Add the flag (either
position relative to the print flags) or a `permissions.allow` rule in `settings.json`.

**agy's stream-json input uses `event`, not `type`**, as
`{"event":"user","message":{"role":"user","content":"..."}}`. An unrecognised event *value*
costs you the turn with no error a driver can see: the warning goes to stderr, stdout carries
the `init` event and nothing else, and the process exits 0. Assert that a `result` event
arrived for each message you sent — stream-json runs a turn per line, so a later turn can die
after an earlier one has already reported — then that `.result.status == "SUCCESS"` on each.
The neighbouring mistakes are all loud: mismatching the two formats refuses to start
(`--input-format stream-json` requires `--output-format stream-json`), and passing `-p` in this
mode is rejected outright.

## Models and effort

Effort is either baked into the slug or given with `--effort <level>` (check `agy --help` for
current values; 1.6.4 help lists `none`, `low`, `medium`, `high`, `xhigh`, `max`), and the
two do not combine: a base slug with `--effort` runs, while a suffixed slug with a different
effort exits 1 with `.error` naming the conflict (measured on 1.5.13). A bad effort value is
refused the same way, listing the valid ones.

The current `agy models` catalogue lives in `models.md` (read 2026-12-26 on agy 1.6.4).
`gemini-4-carbon-low` was executed across the probes in `verify.md` and below (exit 0 on
stdin+`-p` discard, plain stdin, `--conversation` resume, bad stream-json event, denied-tool
`SUCCESS`, and envelope read; exit 2 on the three argv-error probes); the other listed slugs
were not invoked in this pass. `gemini-3.8-flash-low` and control `no-such-model-9x` each
exited 1 with `status: "ERROR"` and `.error` listing the models served.

Listings agreeing is not stability. On 2026-08-31, agy 1.1.22, the 3.5 family was present in
three of twelve consecutive listings and absent from the other nine, and `--model` tracked the
listing rather than the documentation (two of eight pinned runs succeeded). So a slug read back
from `agy models` is not a contract — **verify a pinned slug by invoking it, not by listing
it.** The failure is loud, which is why it is here rather than above. What it costs is a driver
that worked yesterday and a retry that fixes it, or, as with the 3.7 rows by 2026-10-20, a
driver whose every call now fails.

Re-read 2026-10-30 on agy 1.4.10, run by the operator rather than an agent: the same six rows.
Re-read 2026-11-10 on agy 1.5.3, also by the operator, in a single listing: the same six rows.

With no `--model`, an unpinned run's `init` event omits `model` entirely, so the default is not
readable back from the envelope (observed on 1.1.16, 1.1.18, 1.1.22, 1.4.2, and 1.5.13); a pinned run's
`init` does name it. **Pin the model explicitly** — the default has rolled before, and agy
updates itself without being asked, so the version you tested against is not necessarily the
one that runs. It self-updated mid-pass on both 2026-08-22 and 2026-08-27.

**Where agy sits on the fast / default / strong ladder**, for a caller routing by complexity
hint the way `models.md` describes for the other two: the Gemini 4 / Helium / Hydrogen slugs
above replaced `gemini-3.8-flash-*` on 1.6.4, and their rung mapping has not yet been
benchmarked here.

## Verifying this file

The core one-shot probes (stdin+`-p` discard, plain stdin, `--conversation` resume, denied-tool
`SUCCESS`, bogus-model `.error` control, and JSON envelope keys) live in `verify.md`. Run the
extended argv-error and `stream-json` probes below alongside them on every pass:

```sh
agy update && agy --version    # self-updates on its own schedule; stamp after, not before
agy models                     # slugs, live — and see the stability note above
```

```sh
# are the three argv mistakes still LOUD? Each must exit 2 with stdout empty and a
# diagnostic on stderr. The first two name the offending token; the third reports the mode
# conflict and has no token to name, so do not assert one. Any of them answering instead, or
# exiting 0, means it has gone silent again and the trap above is needed in full.
echo hi | agy --print --model gemini-4-carbon-low --output-format json          # -p ate --model
agy -c "$(uuidgen)" -p "say OK" --model gemini-4-carbon-low --output-format json </dev/null
echo '{"event":"user","message":{"role":"user","content":"say OK"}}' \
  | agy -p "x" --input-format stream-json --output-format stream-json --model gemini-4-carbon-low
# Time the -c one against its own exit, not a pipeline's: it used to hang, and a `sleep`
# feeding the pipe will report timeout 124 as though it still does.

# does a bad event value still cost the turn quietly?
echo '{"event":"userr","message":{"role":"user","content":"say OK"}}' \
  | agy --input-format stream-json --output-format stream-json --model gemini-4-carbon-low
# expected: exit 0, stdout carries the init event only, warning on stderr
# and with --output-format json instead: refused outright, before any turn runs
```
