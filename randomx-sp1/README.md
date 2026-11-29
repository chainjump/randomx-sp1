# randomx-sp1

`randomx-sp1` is the supported library interface for the repository's
SP1-optimized RandomX implementation. It accepts both the RandomX key and
hashing blob at runtime and returns the canonical 32-byte hash.

```rust
let digest: [u8; 32] = randomx_sp1::hash(&randomx_key, &hashing_blob);
```

The function constructs the complete 256 MiB Argon2d cache, derives light-mode
dataset items on demand, executes all eight RandomX programs, and implements
all four `CFROUND` modes in software on SP1. It does not embed a key or blob.
Each call constructs a fresh cache and is intentionally expensive. Consumers
must impose any application-specific input-length and resource limits.

Canonical compatibility is reviewed for RandomX's specified 0–60-byte key
domain. Longer-key behavior is implementation-defined. The September review
documents the superscalar fix and the known large-key difference. Release
`v0.1.1` includes a verified standalone proof for the corrected SP1 6.3.1
guest. Chainjump subsequently proved its own guest on SP1 6.10.0.
[Source review](../evidence/randomx-review-2026-09-05/README.md) ·
[Standalone proof](../evidence/production-2026-09-05/README.md) ·
[SP1 6.10.0 status](../README.md#sp1-6100-status)

The `randomx-sp1-core`, `randomx-sp1-argon2`, and `randomx-softfp` crates are
implementation details. Their public Rust items support repository audit and
profiling tools but are not part of this crate's stable consumer API. The
default `randomx-sp1` feature set exposes only `hash`; audit features have no
compatibility guarantee.

This crate is GPL-3.0-only because it incorporates code derived from
RustDom-X. See the repository-level `ATTRIBUTION.md` for the complete lineage.
