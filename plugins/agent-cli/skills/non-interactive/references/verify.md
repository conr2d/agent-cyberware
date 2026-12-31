# Getting the current truth yourself

> **Updating this skill rather than just using it? Read `maintenance.md` in this
> directory first** — it carries the editorial rules, the reasoning behind each judgment
> call, and the re-verification checklist.

Every fact in `../SKILL.md` and `models.md` came from one of the commands below. Run the
relevant one instead of trusting a cached value.

Scope: the three CLIs in `../SKILL.md` (Claude Code, Codex, and agy), on a bare machine.
**`opencode.md`, `hermes.md`, `grok.md`, `devin.md`, `pi.md` and `sandboxed.md` each carry
their own probes**, deliberately not here — a standard pass does not run them, and their facts
going stale does not make this file wrong. `agy.md` holds `agy`'s `stream-json` and argv-error
probes; the core one-shot `agy` probes are below.

## Versions

```sh
claude --version && codex --version && agy --version
```

## The agy terms tripwire

Not a behaviour probe: this reads a document, and the verdict it can carry is narrower than it
looks. `agy`'s place in `../SKILL.md` rests on one sentence of the published terms rather than on
anything runnable, so the sentence is watched — and a watch on a phrase sees wording, never meaning.

```sh
hdr=$(mktemp); body=$(mktemp); rc=0
curl -fsSL --compressed -D "$hdr" -o "$body" -H 'Cache-Control: no-cache' \
  "https://antigravity.google/terms/?v=$(date +%s)" || rc=$?
printf 'fetch=%s bytes=%s age=%s\n' "$rc" "$(wc -c <"$body")" \
  "$(sed -n 's/^[Aa][Gg][Ee]: *\([0-9]*\).*/\1/p' "$hdr" | tail -n 1)"
if [ "$rc" -ne 0 ]; then echo "fetch failed: says nothing about the clause"
else
  tr '\r\n\t' '   ' <"$body" | sed -e 's/<[^>]*>/ /g' | tr -s ' ' \
    | grep -Fo "running the unmodified Antigravity harness through its supported interfaces" | wc -l || true
fi
rm -f "$hdr" "$body"
# expected on 2026-12-31: fetch=0, bytes in the hundreds of KB, an integer age (or empty if uncached), then 1.
# fetch non-zero (6 offline, 22 for a 4xx) says nothing about the clause. A count of 0 while fetch=0
# means the phrase was not matched, not that the permission changed — read the clause that begins
# "Do not abuse, harm, interfere with, or disrupt the Service" to see whether the permission moved.
```

**Read the count as "the phrase is on the page", never as "unchanged" or "permitted".** The phrase
would also match inside a quotation of the clause, inside a changelog, or inside a sentence that
grants it and then withdraws it, and the block counts occurrences after flattening, so it cannot see
any of that. It is a tripwire for a maintainer who is about to rely on the permission, not a
substitute for reading it.

The fetch is written the way it is for three measured reasons: `/terms` without the trailing slash is
a 301 with an empty body, so no `-L` means a silent `fetch=0` and nothing matched; `--compressed`
matters the day the CDN decides to gzip, because raw bytes in a shell variable match nothing;
and `|| rc=$?` rather than a bare assignment, because the pass is often run under `set -e` and a
failed `curl` would otherwise abort before the diagnostic printed. Whitespace is normalised before
tags are stripped, so a sentence re-wrapped with CRLF or tabs still matches.

**The age is the honest part of the output.** The page comes off a shared cache
(`s-maxage=3600`, `stale-while-revalidate=3600`) that ignores the query string and an
unauthenticated `Cache-Control: no-cache`: measured on 2026-12-31, `age` climbed 556 → 568 across
requests carrying distinct cache-busters. So what this reads can be an hour old. Print the age rather
than assume freshness; the buster stays because it costs nothing, not because it was measured to work.

## Model catalogs

```sh
# Claude — which alias resolves to which id. `--help` names a few aliases as examples and no
# ids at all, so it cannot answer this; the envelope can, for the price of one haiku turn.
for a in haiku sonnet opus fable; do printf '%-8s ' "$a"
  echo hi | claude -p --output-format json --model $a --no-session-persistence \
    | python3 -c "import json,sys; print(' '.join((json.load(sys.stdin).get('modelUsage') or {}).keys()))"
done

# Codex — the cache the CLI itself reads. Any run that gets past the trust check rewrites it
# (`codex exec`, `codex exec resume`) — including one whose turn then fails, so a completed
# turn is not what triggers the write. `--version`, `--help`, `exec --help`, a run stopped by
# the trust check, and reading it the way this block does all leave it byte-identical. Start a
# session first if you need it current, and read the fetched_at this prints before trusting a
# row. A fresh fetched_at does not make the listing complete — see below.
python3 -c "
import json; d=json.load(open('$HOME/.codex/models_cache.json'))
print('fetched_at:', d['fetched_at'])
for m in d['models']:
    print(m['priority'], m['slug'], '|', m['display_name'],
          '|', [l['effort'] for l in m['supported_reasoning_levels']],
          '|', m.get('description'))
"
# agy — live model listing (verify any pinned slug by invoking it, not by listing alone)
agy models
```

**The cache is a listing, not a contract, so absence from it settles nothing.** Verify a slug by
invoking it:

```sh
for m in <slug-you-mean> no-such-model-9x; do
  printf '%-20s ' "$m"
  echo "Reply with exactly: OK" | codex exec - -m "$m" --json --strict-config \
      -c approval_policy=never >/tmp/m.jsonl 2>/dev/null
  echo "exit=$?  $(grep -o 'Model metadata for `[^`]*` not found' /tmp/m.jsonl || echo 'no warning')"
done
# expected: a real id — exit 0, no warning, even when the block above gave it no row.
#           the bogus one — exit 1, the metadata warning as an error item on stdout.
```

The control is the point: a clean exit 0 means the model answered, and an id the binary has no
metadata for cannot reach one. `models.md` carries what this returned on its last full re-read, and
the 2026-10-19 evidence that a listing can omit ids that run and drop one that no longer does.

## Whether a Codex config key is real

`-c` silently accepts unknown keys; `--strict-config` rejects them. This is the only way to
tell a working override from a no-op. A key counts as accepted only when the run also
succeeded — a run that fails for any other reason (auth, quota, a bad value) says nothing
about the key, and the last row is the control that proves the third branch is reachable:

```sh
for k in 'model_reasoning_effort="low"' 'approval_policy=never' 'suspected_key=1' \
         'model="no-such-model-9x"'; do
  out=$(echo hi | codex exec - --skip-git-repo-check --strict-config -c "$k" 2>&1); rc=$?
  if grep -q 'unknown configuration field' <<<"$out"; then echo "REJECTED  $k"
  elif [ "$rc" -eq 0 ]; then echo "accepted  $k"
  else echo "FAILED($rc) $k  (says nothing about the key)"; fi
done
# expected: accepted, accepted, REJECTED, FAILED
```

## Behaviour probes

These assert the traps in `../SKILL.md` still hold. Each should reproduce the documented
failure; if one stops failing, the trap has been fixed and the guide needs an edit.

```sh
# codex: refusal outside a git repo — needs a directory with no .git ABOVE it either.
# $TMPDIR is the wrong place: one stray `.git` there — an empty directory that git itself
# rejects still counts — marks every mktemp dir trusted and this probe passes silently.
D=$(TMPDIR=/var/tmp mktemp -d) && cd "$D" && echo hi | codex exec - >out.txt 2>err.txt
echo "exit=$?"; wc -c out.txt; cat err.txt
cd - >/dev/null; rm -rf "${D:?}"
# expected: exit 1, out.txt 0 bytes, message on stderr

# claude: does a caller-pinned session id survive a resume round trip?
# Do NOT phrase this as "remember X" — see the note below the block.
SID=$(uuidgen)
echo "The code word is LARCH. Reply with exactly: OK" \
  | claude --session-id "$SID" -p --output-format json --model haiku \
  | python3 -c "import json,sys; print(json.load(sys.stdin)['session_id'])"
echo "What was the code word? Reply with that word only." \
  | claude --resume "$SID" -p --output-format json --model haiku \
  | python3 -c "import json,sys; print(json.load(sys.stdin)['result'])"
# expected: first prints $SID, second recalls the word

# agy: stdin dropped beside -p, plain stdin works, --conversation resume round-trips,
# a tool requiring approval reports SUCCESS at exit 0, and a bogus model sets .error
echo "The secret word is LARCH." \
  | agy -p "What secret word came in on stdin? If none did, reply exactly NOSTDIN." \
        --model gemini-4-carbon-low --output-format json
echo "Reply with exactly: PLAIN_STDIN_OK" \
  | agy --model gemini-4-carbon-low --output-format json
CID=$(echo "The code word is LARCH. Reply with exactly: OK" \
  | agy --model gemini-4-carbon-low --output-format json \
  | python3 -c "import json,sys; print(json.load(sys.stdin)['conversation_id'])")
agy --conversation "$CID" -p "What was the code word? Reply with that word only." \
  --model gemini-4-carbon-low --output-format json \
  | python3 -c "import json,sys; d=json.load(sys.stdin); print(d['conversation_id'] == '$CID', repr(d['response']))"
agy -p "Run the shell command: echo TOOLRAN. Then reply with its output." \
  --model gemini-4-carbon-low --output-format json >/tmp/agy_deny.json; rc=$?
python3 -c "import json; d=json.load(open('/tmp/agy_deny.json')); print('rc=$rc', d.get('status'), repr(d.get('response')), d.get('error'), d.get('denied_actions'))"
rm -f /tmp/agy_deny.json
agy -p "say OK" --model no-such-model-9x --output-format json
# expected: first NOSTDIN (exit 0); second PLAIN_STDIN_OK\n (exit 0); resume prints True 'LARCH\n';
# denied-tool (under a policy requiring approval for shell) prints rc=0 SUCCESS '' None with
# .denied_actions populated; bogus model exits 1 with status ERROR and .error populated.
# Run outside any outer sandbox; see agy.md for extended stream-json and argv-error probes.
```

**A `-p` subprocess can write to the invoking project's memory, and the envelope never says
so.** The Claude resume probe above asked the author to *remember* a word until 2026-10-03, and the run
persisted it as a memory file in the project the driver was invoked from — exit 0, nothing on
either stream, no field in the envelope naming the write. Running this pass therefore left a
junk entry behind, which is how the behaviour was found. The phrasing is now declarative for
that reason. **A driver whose prompts carry anything memory-shaped should expect the same**, and
the only place the write shows is the project's own memory directory.

## Output envelopes

To re-derive the field lists in `../SKILL.md`:

```sh
echo hi | claude -p --output-format json --model haiku --no-session-persistence \
  | python3 -c "import json,sys; print(sorted(json.load(sys.stdin)))"

echo hi | codex exec - --json --skip-git-repo-check \
  | python3 -c "
import json,sys
for l in sys.stdin: print(json.loads(l).get('type'))"

agy -p hi --model gemini-4-carbon-low --output-format json \
  | python3 -c "import json,sys; print(sorted(json.load(sys.stdin)))"
```

Note `claude --output-format stream-json` requires `--verbose`, and emits additional event
types the single-object `json` form does not.

## Latency, if it matters for your caller

Numbers rot faster than anything else here; measure rather than cite. Claude's envelope
already splits first token from the whole turn, so this needs no stream:

```sh
# one call, thinking off — compare against your own budget
MAX_THINKING_TOKENS=0 \
  claude -p --output-format json --model haiku --effort low < prompt.txt \
  | python3 -c 'import json,sys; d=json.load(sys.stdin); print("ttft", d["ttft_ms"], "total", d["duration_ms"], d["usage"]["output_tokens_details"])'
```

`ttft_ms` is first token and `duration_ms` the whole turn; **startup is whatever wall time
remains beyond `duration_ms`**, and it is proportional to what the invoking user has
installed, not to the model. Read `thinking_tokens` back as `0` to confirm the knob applied
— `--effort low` on its own does not get you there.
