---
title: Route to remote peers
summary: Expose models from another host or API, with catalog discovery and X-Local-Only local targets.
category: guides
tags: [peers, remote, networking, discovery, catalog, local-only]
config_keys: [peers, peers.*.proxy, peers.*.apiKey, peers.*.models, peers.*.catalog, peers.*.catalog.path, peers.*.catalog.refresh, peers.*.catalog.limit, peers.*.catalog.transitive, peers.*.trust]
updated: 2026-12-09
---

# Route to remote peers

Declare a peer with the other llama-swap `proxy` URL and its model list. Its models are addressed as
`peer-name/model-id`, so a peer named `sippy` serving `gemma-4-12B` appears as
`sippy/gemma-4-12B`.

```yaml
peers:
  sippy:
    proxy: http://sippy:8080
    apiKey: ${env.SIPPY_API_KEY}
    trust: local
    models: [gemma-4-12B]
  openrouter:
    proxy: https://openrouter.ai/api
    apiKey: ${env.OPENROUTER_API_KEY}
    models: [openai/gpt-4o]
```

The peer must be reachable from this host and its API key must match the remote
server. See `guides/api-integration/api-keys-and-auth` for keeping it out of
the committed file.

## Discover models automatically

Instead of listing every model, let llama-swap read the peer's model list
(`GET /v1/models`) and pick models with `add <regex>` and `remove <regex>`
rules, written as plain strings in `models`:

```yaml
peers:
  kitchen:
    proxy: http://kitchen:8080
    catalog:
      refresh: 120   # seconds between fetches (default 120, minimum 10)
      limit: 512     # most models kept from this peer (default 512)
    models:
      - gemma-4-12B      # plain ID: always routable
      - add qwen         # add catalog models whose ID contains "qwen"
      - remove embed     # then remove the ones containing "embed"
```

- Rules run top to bottom like `grep qwen | grep -v embed`. A `remove` only
  drops models added by earlier `add` rules, so a list cannot start with
  one. Regexes match anywhere in the ID; use `^...$` for an exact match.
- The keyword and regex are separated by whitespace. Quote the entry if the
  regex contains `: ` or starts with a YAML symbol such as `[` or `*`, for
  example `- "add ^qwen: "`. A rule with no regex is an error.
- Plain model IDs are never removed and route even when the peer is down.
- Omitting `models` discovers everything the peer lists, like
  `add .*`. Any `add` or `remove` rule, or a `catalog` block, turns
  discovery on. A peer with only
  plain IDs and no `catalog` is never fetched.
- Discovered models appear in `/v1/models` with the peer's name, description,
  context length and capabilities, and update without a restart.
- Peers that are themselves llama-swap list their own peers' models and
  aliases. Those are skipped unless `catalog.transitive: true`, so two hosts
  that peer with each other do not loop.

## trust

`trust` is `local` or `remote`. Only `local` (any case, surrounding space
ignored) is a local target. Omit the key, or set anything else, and the peer
is remote. A typo such as `locla` is remote, so it cannot receive a flagged
request. Models this instance runs itself are always local and have no `trust`
field.

Use `local` for another llama-swap you run. Leave a hosted API as remote.
Marking a hosted API `local` is an operator assertion: llama-swap will send
flagged requests there.

## X-Local-Only

Send `X-Local-Only` to refuse remote targets. The header is on when it is
present, including an empty value, `1`, or `true`. `0` and `false` (any case,
surrounding space ignored) turn it off. Any other value, such as `yes` or
`maybe`, counts as on because the header is present. If the header is
repeated, one value that is not `0` or `false` is enough.

A flagged request is served by a local model or a `trust: local` peer. If the
only target is remote, llama-swap does not call that peer. The response is
HTTP 503:

```json
{"src":"llama-swap","error":{"message":"rejected: local_only, no local target available","type":"server_error","param":null,"code":"service_unavailable"}}
```

The proxy log records `rejected: local_only, no local target available`. A
request without the header, or with `0` or `false`, is routed as before.

A model that no peer and no local config serves is still HTTP 404. The 503 is
only the refusal to use a remote target.

The header is forwarded on a peer hop. `Origin`, `Referer`, and `Sec-Fetch-*`
are stripped before the hop; `X-Local-Only` is not, so the next llama-swap
applies the same rule to its own peers. A `trust: local` peer that would
itself have to use a remote peer returns 503 rather than continuing onward.

A spillover selector can still name a remote target. The gate then rejects
that choice with 503. It does not skip back to an earlier local target.

## What goes wrong

- **A model is missing.** Check `GET /api/peers`: it shows when each catalog
  was fetched, the last error, how many models were listed and kept, and any
  names dropped by `catalog.limit` or collisions. To fetch a catalog now
  instead of waiting for `catalog.refresh`, use the refresh button beside the
  peer on the Models page, or `POST /api/peers/<peer>/refresh`. It fetches
  at most once every 5 seconds per peer; sooner requests get the last
  result. It does nothing for a peer without discovery.
- **Name collisions.** A discovered `peer/model` that matches a local model,
  alias, selector, profile pin or another peer's model is skipped with a
  warning. Local names always win.
- **Peer offline.** The last good list is kept and cached in the store, so
  discovered models still route after a restart; requests fail only when they
  reach the peer.
- **Selectors and profile pins** can name `kitchen/some-model` before it has
  been discovered. If the model never shows up, the request fails like any
  unknown model.
- **X-Local-Only against a remote peer.** The request is refused with HTTP 503
  and never reaches the peer. Mark the peer `trust: local` only when that is
  intentional.
