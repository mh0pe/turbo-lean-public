# PastaLean CAS & Pin-Free Mode

This document covers two additions for real-world Lean 4 workspaces such as
[`PastaLean`](https://github.com/siddhartha-gadgil/PastaLean) (which targets
`leanprover/lean4:v4.37.0-rc2` and includes Verso docs, `subverso`, and standalone FFI directories)
and forks that do not have access to `https://cas.lean.ci`:

## 1. Pin-free mode (`--pin-free`, `TURBO_LEAN_PIN_FREE=1`, `[kernel] pin_free = true`)

By default, `turbo-lean` enforces exact pins:
- `build.rs` verifies `lean/lakefile.lean`, `lean/lake-manifest.json`, and `.lake/packages/lean-sys`
  all match one 40-hex commit.
- `con-leche` requires `leanprover/lean4:v4.37.1` and (when requested) receipt SHA-256 pinning.
- `dep_cone` requires every dependency revision in `lake-manifest.json` to be a 40-hex commit.

When pin-free mode is explicitly opted into:
- `TURBO_LEAN_PIN_FREE=1` during `cargo build` downgrades `lean-sys` pin drift/non-40-hex errors to
  `cargo:warning=` messages.
- `--pin-free` (on `build`, `check`, `ci-verify`, `pr-verify`), `TURBO_LEAN_PIN_FREE=1`, or
  `[kernel] pin_free = true` in `turbo-lean.toml`:
  - Allows `con-leche` and `alien` probing across non-pinned toolchains (e.g. `v4.37.0-rc2`) while
    still enforcing checkout-boundary checks, `--help` capability probing, and any explicit
    `TURBO_CON_LECHE_ALLOWLIST_SHA256` / `TURBO_ALIEN_SHA256` allowlist.
  - Records `pin_free: true` and `kernel_pinned: false` in JSON provenance, binds `pin_free` into
    `schema_version = 2` verification receipts (`receipt_blake3`), and appends `:pin-free` to
    `shard_cache_digest()` and `ci_action_kernel_tag()` so pin-free and pinned cache entries never
    collide.
  - For `dep_cone`, resolves clean git checkouts whose manifest ref is not 40-hex (via the pure-Rust
    `.git/index` verifier) and binds the exact resolved 40-hex `HEAD` OID into `DepConeKey`.
- In `pr-verify` and `ci-verify --base`, `[kernel] pin_free` is read strictly from the trusted
  `--base` revision; `ci-verify` without `--base` clears config-derived `TURBO_LEAN_PIN_FREE`.

## 2. Portable GitHub-Release `TLCP` v1 dependency-cone bundles

When `cas.lean.ci` is not configured, `turbo-lean cache push --dep-cones` now encodes dependency
cones into deterministic `TLCP` v1 shards, compresses them with zstd, and uploads them to the
GitHub Release alongside `cas-<tree12>.tlpack`, `manifest-<tree12>.json`, and `latest.json` as
`depcone-<key16>-s<shard_idx>.tlcp.zst`.

- `CacheManifestEntry` keeps `schema = 1` and adds an optional `dep_cones` list of
  `{ key, package, shards: [{ asset, sha256, size_bytes, shard_idx }] }`.
- Release uploads skip a shard only when it is already present on the Release *and* `prev_latest`
  attests the exact `(asset, sha256, size_bytes)`.
- Release pruning (`--keep`) retains every `depcone-*.tlcp.zst` referenced by kept entries.
- `turbo-lean cache pull --dep-cones` verifies `manifest.dep_cones == latest.json`, checks each
  shard's exact `size_bytes` and SHA-256 before bounded zstd decompression, decodes with
  `decode_dep_cone_pack_shard`, and installs cones via `install_dep_cones`.
- Untrusted Release pulls install `dep-cones/pinned/` only when pinned via `--base` or explicit
  `--dep-cones --repo <owner/repo> --tag <tag>`, and remain disabled when
  `TURBO_LEAN_PACK_TRUSTED_PUBKEY` is set.

## 3. Running for `PastaLean`

The workflow [`.github/workflows/pastalean-cas.yml`](../.github/workflows/pastalean-cas.yml) builds
`PastaLean`'s core targets (`TypeInfer`, `PastaLean`, `Libraries`, `PALC`, `py2lean`, `typeinfer`)
with `[project] exclude = ["docs", "docbuild", "FFI", "cp_harness"]` and publishes the resulting
`.tlpack` + `.tlcp.zst` bundles to the `pastalean-cas-cache` pre-release tag.

See also [`docs/dependency-cones.md`](dependency-cones.md).
