# xzwgit's patches for NVIDIA Flare (hyperflare-inference)

Fork of [NVIDIA/hyperflare-inference](https://github.com/NVIDIA/hyperflare-inference). `main` stays a
mirror of upstream. The `patches` branch only adds this directory: small local patches that upstream has not
merged (yet), each kept as a `git am`-able patch file so it can be put on a new upstream release
in one command.

Apache-2.0, same as upstream.

## Patches

| File | What it does | Status |
|---|---|---|
| `0001-helios-accept-x-api-key-on-every-authenticated-route.patch` | With a serving key set, `x-api-key` is accepted on every authenticated route (OpenAI chat/completions, Ollama discovery, admin), not only `/v1/messages`. With both headers present, both must still match. | Iterated internally for now; no upstream pull request opened yet. Branch `x-api-key-all-routes`. |

Checked live on 2026-12-11 on the patched build (4 cards, serving key set): `x-api-key` is accepted on `/v1/chat/completions`, `/v1/completions`, `/v1/models`, `/api/tags`, `/api/show` and `/v1/messages`; `/v1/messages` also needs the `anthropic-version: 2023-06-01` header, otherwise the engine answers 400 regardless of the key. A missing or wrong key is 401 everywhere. |

## Apply onto a new upstream version

In a checkout of upstream at the tag/commit you want to run:

```bash
git checkout -b local v0.7.3
git am https://raw.githubusercontent.com/xzwgit/hyperflare-inference/patches/patches/0001-*.patch
```

(with several patches, apply them in file-name order; clone this fork and `git am patches/*.patch` does that.)

If upstream has changed the same lines and the patch no longer applies, `git am -3` or `git apply --3way`
leaves the conflict in `helios/src/server.rs` (`authorize`); resolve, then `git am --continue`.

## Build and check after applying

```bash
cargo build --locked --release --manifest-path flare-cli/Cargo.toml --bin flare
cargo test -p helios --features server ollama_discovery_uses_bearer_auth
./target/release/flare run <core> --api-key-file <file> ...
curl -H "x-api-key: <key>" http://127.0.0.1:8000/v1/models
```

## When upstream takes a patch

Delete its row and file here; nothing else refers to it.


Rebased onto upstream release v0.7.4 on 2026-12-12: branch `x-api-key-v0.7.4`, release `x-api-key-v0.2.0`. The patch below is the v0.7.4 version (applies cleanly on tag v0.7.4); the `x-api-key-all-routes` branch was moved to the same commit on 2026-12-12 (its earlier main-based tip is kept as the tag `archive-x-api-key-all-routes-pre-074`).


Added 2026-12-12, branch `metrics-074` (= `x-api-key-v0.7.4` + this patch): upstream PRs #548 and #560 (per-request latency histograms on /metrics, and per-request metrics in the response behind `--enable-per-request-metrics`), neither merged upstream, carried onto v0.7.4. Verified on one machine against the build without them: same single-request, burst and prefill throughput, same auth behaviour. Known limits: the histograms use the default bucket edges (coarse above 0.5 s), `/v1/messages` responses carry no per-request metrics object, and `flare_parked_requests` is declared but never updated on v0.7.4.


Added 2026-12-12, branch `all-074` (default; = tag v0.7.4 + this patch, everything in one): the x-api-key change, upstream PRs #548 + #560 and upstream PR #1002. Responses carry both objects — `timings` (llama.cpp-style, on every protocol incl. `/v1/messages`) and, behind `--enable-per-request-metrics`, `metrics` (vLLM-style); `/metrics` gains 21 request-latency histograms. Verified on one 4-card machine against the build without the two metric PRs: same single-request, burst and prefill throughput, same auth behaviour. Known limits: default bucket edges (coarse above 0.5 s); `flare_parked_requests` is declared but never updated on v0.7.4. Start-up flag for the metrics object: `--enable-per-request-metrics`.
