# The context window is discovered from the model endpoint

## Status

Accepted (2026-12-07). Replaces the earlier in-progress approach in which
`dsh-agent` read `~/.ai-bridge/.settings.toml` and the selected profile file.

## Context

The launcher needs one number to size pi-ai's context: the window of the model
the configured endpoint actually serves. The first implementation read
ai-bridge's private config directory — `.settings.toml` for the current
profile, then the profile's `context_window`, with a loopback host/port match
to avoid applying an unrelated profile. That worked, but it made `dsh-agent`
depend on one gateway's file layout, TOML syntax and selection bookkeeping.
ai-bridge is the current gateway, not a permanent one; a replacement that
listens on the same URL would leave the launcher reading a directory that no
longer exists, and the parsing duplicated knowledge that belongs to ai-bridge.

The endpoint URL is already the launcher's contract (`DDD_BASE_URL`), so the
number should come from the same place. Both relevant protocols expose a model
list beside their completions path:

- Anthropic `GET /v1/models` documents the window as `max_input_tokens`.
- OpenAI `GET /v1/models` has no window field (`id`, `object`, `created`,
  `owned_by`); OpenAI-compatible gateways add their own, e.g. OpenRouter's
  `context_length` and vLLM's `max_model_len`.

## Decision

At launch, after `DDD_PROTOCOL` is validated and `DDD_BASE_URL` is normalised,
`dsh-agent` sends one bounded request:

- Anthropic: `<root>/v1/models`, `x-api-key` plus `anthropic-version:
  2023-06-01`.
- OpenAI Chat/Responses: `<base>/models`, `Authorization: Bearer`.

It matches the entry whose `id` equals `DDD_MODEL`; if there is no match but the
list holds exactly one model, that entry is used, because a gateway such as
ai-bridge forces its own upstream model and `DDD_MODEL` is only the session
label. Multiple entries with no match are not guessed. The window is the first
positive integer among `max_input_tokens`, `context_window`, `context_length`,
`top_provider.context_length` and `max_model_len`.

Precedence is **endpoint metadata → `DDD_CONTEXT_WINDOW` → 262144**. An
endpoint value that differs from an explicit `DDD_CONTEXT_WINDOW` wins with a
warning, for the same reason the profile used to win: the serving endpoint is
the fact, a hand-written number is a copy that drifts. The request uses
`--connect-timeout 1 --max-time 3`; the Anthropic branch also sends `limit=1000`
(that API pages at 20 by default). Missing `curl` or `jq`, a non-2xx, a timeout,
an empty or unfamiliar body all mean "not discovered" and fall through — the
launch never fails over this, though a black-holed endpoint can delay it by up
to the 3 s cap.

## Consequences

- Switching ai-bridge profiles changes the window after the bridge restarts,
  with no `.env` edit and no size-specific launcher.
- Official Anthropic endpoints work directly. Official OpenAI endpoints do not
  report a window, so a direct OpenAI route needs `DDD_CONTEXT_WINDOW`.
- A gateway that does not implement the route behaves like an endpoint with no
  metadata: the fallback chain applies, with a warning when it ends at the
  262144 default or when endpoint metadata overrides a differing
  `DDD_CONTEXT_WINDOW`.
- The token goes only to the origin that already receives it for completions;
  the probe adds no new secret destination. It appears in the `curl` argv for
  the duration of the request.
- Discovery is deliberately not cached: one request per launch keeps the value
  tied to whatever the bridge currently serves, and a local endpoint answers in
  milliseconds.
- The launcher no longer contains TOML parsing, profile-name validation,
  `.settings.toml` handling or loopback port matching.

## Alternatives rejected

- **Reading `~/.ai-bridge`**: the coupling this ADR removes.
- **Fixed `dsh-agent-256k` / `dsh-agent-1m` variants**: two launchers for two
  sizes, duplicated startup logic and a third size next month; the profile
  already names the model and the window.
- **A hardcoded model-to-window table in the launcher**: drifts from the
  upstream and cannot know gateway-specific models.
- **Making discovery fatal when it fails**: a missing route or old bridge must
  degrade to a conservative window, not prevent the session from starting.
- **Probing the upstream directly from the launcher**: the launcher does not
  know the upstream URL or key policy; the local gateway is the single place
  that does.
