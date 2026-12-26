# Models and effort tiers

Cached recommendations. **The alias, cache and slug readings below are from 2026-12-26**; the
thinking-off note under effort was measured on 2026-11-20, and the other Claude effort and
fast-mode notes carry no newer measurement (fast-mode state re-read 2026-12-26). All of it will
rot — if a suffix matters, re-read them from the CLI first (`verify.md`).

## Claude Code — `--model <alias|id>`

Re-read on 2026-12-26 with Claude Code 2.1.358 using `verify.md`’s alias loop and
`modelUsage` across all four aliases (`haiku`, `sonnet`, `opus`, `fable`). **Explicit `5-6` IDs
are live ahead of the aliases**: `claude-opus-5-6` and `claude-sonnet-5-6` both returned `OK`
(`is_error: false`), while the `opus` and `sonnet` aliases still resolved to `5-5`
(`claude-haiku-5-6` is unrecognized and returned `is_error: true`).

| Alias | Resolved ID (via alias) | Newer explicit ID (verified 2026-12-26) |
|---|---|---|
| `opus` | `claude-opus-5-5` | `claude-opus-5-6` |
| `sonnet` | `claude-sonnet-5-5` | `claude-sonnet-5-6` |
| `haiku` | `claude-haiku-5-5` | — (`claude-haiku-5-6` unrecognized) |
| `fable` | `claude-fable-5-2` | — |

Aliases are stable while the full IDs roll forward, so prefer the alias when you want the CLI's
current default for a tier — but **aliases can lag a newly released ID**, as `opus` and
`sonnet` do for `5-6` here, so pass the explicit ID when you specifically want the newer build.
**Each row was read back from `modelUsage` in the `json` envelope of a real run**, which
is the cheapest source that states the mapping — `--help` names three aliases as examples and
no ids at all, so it cannot produce this table.

Effort is a separate flag: `--effort low|medium|high|xhigh|max`. Neither it nor
`MAX_THINKING_TOKENS=0` reliably turns thinking off: on 2026-11-20, with `haiku` resolving to
`claude-haiku-5-5`, the variable beside `--effort low` read zero thinking on four runs of eight
and was no faster. Read `thinking_tokens` back, as `verify.md`'s latency block does, rather than
trusting either knob.
`CLAUDE_EFFORT` in the environment does **not** select effort — Claude Code emits that
variable, exposing the current turn's effort to hook commands and Bash-tool children, and
never reads it back. A driver spawned from inside Claude Code inherits it and must still
pass `--effort` to choose anything.
`--fallback-model <comma-list>` sets an overload retry chain (print mode only).
Fast mode is interactive-only; in non-interactive JSON it still reports
`fast_mode_state:"off"`, `fast_mode_disabled_reason:"sdk_opt_in_required"` (re-read 2026-12-26).

## Codex — `-m <id>` or `-c model="<id>"`

Read from `~/.codex/models_cache.json` with `verify.md`’s cache reader on 2026-12-26, under
codex-cli 0.180.0, `fetched_at` the same day. **`gpt-6.3-astra` arrived at priority 1** with a
new `persistent` effort level, demoting `gpt-6.2-astra` to *previous generation*.
`gpt-6-chat-thinking` left the cache and is retired on ChatGPT accounts (re-probed below). The
priorities run one to thirteen with no ties:

| Priority | ID | Note |
|---|---|---|
| 1 | `gpt-6.3-astra` | our most capable and intuitive model |
| 2 | `gpt-6.2-astra` | previous generation model for complex coding and professional work |
| 3 | `gpt-6.2-sol` | fast, go-to model for coding and everyday work |
| 4 | `gpt-reserve` | fast and affordable agentic coding model |
| 5 | `gpt-6.1-terra` | efficient model that excels at visual understanding and computer use |
| 6 | `gpt-6.1-sol` | previous generation model for coding and everyday work |
| 7 | `gpt-6-astra` | previous generation model for complex coding and professional work |
| 8 | `gpt-6-sol` | legacy model for coding and everyday work |
| 9 | `gpt-6-luna` | fast and affordable model for easier tasks |
| 10 | `gpt-5.6-sol` | legacy model for coding and everyday work |
| 11 | `gpt-5.6-terra` | legacy balanced model for agentic coding |
| 12 | `gpt-5.6-luna` | legacy fast model for simpler tasks |
| 13 | `codex-auto-review` | automatic approval review model for Codex |

**Priority numbers do not follow the tiers.** Read the cache's descriptions, not its integers,
to choose a tier — e.g. `gpt-reserve` sorts above `gpt-6.1-terra` and `gpt-6.1-sol`.

**A model absent from the cache may still run.** The rows with a priority are the local cache,
and the cache is a listing rather than a contract: on 2026-10-19, with a `fetched_at` minutes
old, `gpt-6.1-sol` and `gpt-6-astra` carried no row there and each returned a completed turn at
exit 0 with no fallback-metadata warning, as two ids left unnamed had on 2026-10-03. Both had
cache rows on subsequent passes.
An id the binary genuinely does not know is loud instead — exit 1, `Model metadata for ... not
found. Defaulting to fallback metadata` as an error item on stdout, then a 400 from the server.
**So settle a slug by invoking it, not by its absence here**, and do not read a dropped row as
a retirement. `gpt-6-chat-thinking` left the cache between 2026-11-18 and 2026-12-26 and *was*
re-probed: exit 1, the fallback-metadata warning, then *"The 'gpt-6-chat-thinking' model is not
supported when using Codex with a ChatGPT account"* — retired for a subscription login,
measured, and not checked under an API key. `gpt-5.5` showed the same result on 2026-10-19.
`gpt-5.4`, `gpt-5.4-mini`, and the `gpt-5.1`–`5.3` family were never re-probed after leaving
the cache, so their status is unknown rather than removed.

On 2026-12-26, `verify.md`’s slug probe with a ChatGPT sign-in returned exit 0 and no metadata
warning for `gpt-6.2-sol`, `gpt-6.1-sol`, `gpt-6.1-terra`, `gpt-reserve`, `gpt-6-sol` and
`gpt-6-luna`. Both `gpt-6-chat-thinking` and the control `no-such-model-9x` returned exit 1
with `Model metadata for ... not found`. **No astra was invoked in this pass.** `gpt-6.3-astra`
and `gpt-6.2-astra` have cache rows and level lists and have not been invoked here;
`gpt-6-astra` last returned `OK` on 2026-10-30. The 5.6 family and `codex-auto-review` have not
been invoked.

Effort — `--effort <level>` on codex-cli 0.180.0 (`-c model_reasoning_effort=<level>` still
works but now prints a deprecation warning on stderr pointing to `--effort`), per the same
2026-12-26 cache's own `supported_reasoning_levels`:

| Models | Levels |
|---|---|
| `gpt-6.3-astra` | low, medium, high, xhigh, max, **ultra**, **persistent** |
| `gpt-6.2-astra`, `gpt-6.2-sol`, `gpt-6.1-terra`, `gpt-6.1-sol`, `gpt-6-astra`, `gpt-6-sol`, `gpt-5.6-sol`, `gpt-5.6-terra` | low, medium, high, xhigh, max, **ultra** |
| `gpt-reserve`, `gpt-6-luna`, `gpt-5.6-luna`, `codex-auto-review` | low, medium, high, xhigh, max |

Per the 2026-12-26 cache descriptions (read from `supported_reasoning_levels`, not invoked),
`ultra` is described as maximum reasoning plus automatic task delegation, and `persistent` as
keep working on long-running tasks. A model with no row in the cache has no published level
list either, so an effort passed to one is unchecked — the stderr header is where the value
that applied is named.

Subscription quota is enforced per account and surfaces mid-run, not at launch: the turn
comes back as an `error` event followed by `turn.failed` with a reset time in the message,
exit 1. Model choice does not route around it.

## agy — `--model <id>` (and optional `--effort`)

Read from `agy models` on 2026-12-26 under agy 1.6.4 (`gemini-4-carbon-low` invoked across
probes; other listed slugs not individually invoked). `gemini-3.8-flash-*`, `claude-*-4-6` and
`gpt-oss-120b-medium` are absent from the catalogue (`gemini-3.8-flash-low` confirmed rejected
with exit 1). Always pin `--model` explicitly — an unpinned `stream-json` run omits the model
from `init` (last observed on 1.5.13), and agy self-updates on its own schedule. Effort is
baked into the slug or passed via `--effort <level>` (check `agy --help`; 1.6.4 help lists
`none`, `low`, `medium`, `high`, `xhigh`, `max`); a suffixed slug with a different `--effort`
exits 1 (measured on 1.5.13).

- Gemini 4 / Helium / Hydrogen: `gemini-4-neon-{low,medium,high,xhigh}`,
  `gemini-4-carbon-{low,medium,high}`, `gemini-helium-{low,medium,high,xhigh}`,
  `gemini-4-hydrogen-{low,medium,high,xhigh}`
- Orchestrators: `gemini-pro-orchestrator-neon`, `gemini-pro-orchestrator`
- Third-party on Antigravity: `claude-opus-5-5-{low,medium,high}`,
  `claude-sonnet-5-5-{low,medium,high}`

See `agy.md` for catalogue stability notes and full `agy` probes.

## Complexity-hint routing

For a driver that classifies work as fast / default / strong:

| Hint | Claude | Codex | agy |
|---|---|---|---|
| `fast` | `haiku` | `gpt-6-luna` (or `gpt-reserve`) | unbenchmarked (see `agy.md`) |
| `default` | `sonnet` (or explicit `claude-sonnet-5-6`) | `gpt-6.2-sol` | unbenchmarked (see `agy.md`) |
| `strong` | `opus` (or explicit `claude-opus-5-6`) | `gpt-6.3-astra` (listed with a level list; not yet invoked here — fallback `gpt-6-astra`, last `OK` 2026-10-30) | unbenchmarked (see `agy.md`) |

**Each tier picks a model, on Claude and Codex.** Both ship a three-rung ladder and the hint
maps onto it directly — Codex's cache descriptions name *most capable* / *go-to, everyday work*
/ *fast and affordable, easier tasks*. `gpt-6.1-terra` is left out of this routing table
because its description names a specialty — visual understanding and computer use — rather than
a rung. Routing a tier by holding the model fixed and moving effort throws that distinction
away and substitutes a guess for it. agy's Gemini 4 / Helium / Hydrogen rungs have not yet been
benchmarked here.

**Effort is a second, orthogonal dial, and all three expose one** — `--effort` on Claude, Codex
(since codex-cli 0.180.0; previously `-c model_reasoning_effort=`), and agy (or baked into
agy's slug). Use it to trim cost and latency *within* a tier, and keep it free for whatever
second knob the driver needs. It is not the tier mechanism.

**Only Claude's ladder continues above `strong`.** Claude's `fable` sits above `opus`, so a
driver with a fourth hint has a model to send it to there. Codex lists no model above its
strong rung; `gpt-6.3-astra` listing `ultra` and `persistent` is the effort dial turned up
*within* `strong`, not a fourth rung.

The two-axis structure outlives the slugs, which have rolled repeatedly: **pick the rung,
then trim within it.** Swap the names, keep that.
