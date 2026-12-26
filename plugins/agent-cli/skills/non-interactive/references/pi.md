# Pi coding agent as a local diff reviewer

Open this reference when the caller names Pi. Use a fresh review prompt containing the
relevant contract, diff, and any context the reviewer needs to substantiate a finding.
Treat its findings as input to the integrating review.

## Connect to Strata

With the intended model already serving, run `strata connect pi` to print the Pi provider
setup. Copy the provider into `models.json` in a dedicated Pi agent directory. Use the local
server's `/v1` base URL, the `openai-completions` adapter, and the served model ID from
`/v1/models`. Check the ID before sending the diff, especially after switching models.
Match Pi's context setting to the running server.

For an authenticated server, set the provider's `apiKey` to `$STRATA_API_KEY` in
`models.json` and export `STRATA_API_KEY` in the driver. The leading dollar sign is Pi's
environment interpolation syntax. A server without authentication can use a dummy key.
See [Pi's model configuration](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/models.md).

## Run one review

Set `review_dir` to an empty scratch directory, `agent_dir` to the dedicated Pi
configuration directory, and `model_id` to the advertised model ID. Keep the prompt and
output files in the driver's working directory. Redirect the review prompt on stdin.

```sh
(
  cd "$review_dir" || exit
  pi --agent-dir "$agent_dir" --mode json --offline --no-approve --no-session \
    --no-tools --no-mcp --no-extensions --no-skills --no-context-files \
    --no-prompt-templates --model "strata/$model_id"
) < review.txt > review.jsonl
```

Use absolute paths for `review_dir` and `agent_dir`. The only project material this review
needs is what you put into the prompt. Have the prompt specify a verdict format the driver
can validate, including an explicit verdict for a clean diff.

## Check the verdict

Read stdout as LF-delimited JSON. Require exit zero, a final `agent_settled` with
`aborted: false`, and a final assistant `message_end` with `message.provider` set to
`strata`, `message.model` matching the requested ID, and `message.stopReason` set to
`stop`. Extract the `text` blocks from
`message.content` and validate them against the requested verdict format. Treat a missing
or invalid verdict as a failed review. `agent_end` can arrive before automatic recovery
or retry finishes. See [Pi's JSON event stream](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/json.md).

**A failed request can exit zero.** An invalid key returned HTTP 401 in the final
assistant message with `stopReason: "error"` and an empty answer. Pi emitted
`agent_end` and `agent_settled`, exited zero, and left stderr empty. On an
authenticated local server, repeat the command once with a deliberately wrong key to
check that the driver rejects this result.

**A completed request can still return an invalid review.** With the tools disabled,
one run emitted literal `<tool_call>` text with `stopReason: "stop"`. The event stream
contained no tool execution. Validate the answer before recording a review as complete.

Last verified 2026-12-26 (smoke-checked on Pi 1.12.0 and Strata 0.2.28). Record the CLI versions
with `pi --version` and `strata --version`. See
[the Pi measurement in the history](history.md#2026-12-07--pi-can-exit-zero-without-a-review).
