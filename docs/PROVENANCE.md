# Provenance and recovery

## SP1 6.10.0

The upgrade changed the SP1 dependencies, lockfiles, and Docker build image.
The Rust sources for the RandomX implementation and its standalone guest
wrapper match `v0.1.1`. The 6.10.0 build produced a different ELF and
verification key. [Upgrade diff](https://github.com/chainjump/randomx-sp1/compare/v0.1.1...af41b2c51b19d7a540ecbae781ad24ed569900d8) ·
[Standalone artifacts](../artifacts/sp1-6.10.0/) · [Checksums](../artifacts/SHA256SUMS)

The November 12 reproduction of **Chainjump's guest** used RandomX checkout
`6efd6ec399e270877ea447473c6d3566859cd398`. The November 18 deployment used
`af41b2c51b19d7a540ecbae781ad24ed569900d8`. Both used SP1 6.10.0. The
intervening commit changed the host proof requester's build profile and its
README. [Change between the two checkouts](https://github.com/chainjump/randomx-sp1/commit/af41b2c51b19d7a540ecbae781ad24ed569900d8) ·
[Deployed source pin](https://docs.chainjump.org/solvers/setup/installation/)

## SP1 6.3.1 releases

The optimized implementation and its development history live entirely in
this Git repository. The public library is `randomx-sp1`; its internal fork
lineage and licenses are recorded in `ATTRIBUTION.md`.

The canonical public remote is
[`https://github.com/chainjump/randomx-sp1`](https://github.com/chainjump/randomx-sp1).
Release `v0.1.0` is identified by its signed Git tag. The guest source and
`Cargo.lock` did not change between reviewed source commit
`9eeaf6349e4f2cdd2576dc79b5629f05e197e6bb`, the reproducible build, the live
proof, and the release.

The subsequent superscalar correctness fix is committed in
`48e096823fd332076c2b5ab0e272beee27b2b473`. The retained `v0.1.0` ELF, vkey and
proof below all predate that fix. The
[2026-09-05 review](../evidence/randomx-review-2026-09-05/README.md) records the
host-side evidence. The corrected `v0.1.1` guest's Groth16 proof passed local
SP1 verification and an Ethereum-mainnet `eth_call`.
[Production record](../evidence/production-2026-09-05/README.md)

### Retained identities

These artifacts belong to `v0.1.0`.

- `artifacts/randomx-sp1-program` is the reproducible SP1 ELF with SHA-256
  `d3a15025cf7619615b1be5d35c7d8e3910aac8a399f009319a44235910518940`.
- `artifacts/randomx-sp1-program.vkey` is the vkey derived from that ELF.
- `evidence/network-proof/` retains the fulfilled request ID, serialized
  Groth16 proof, public values, verifier-ready EVM encoding, and checksums.
- The [v0.1.0 checksum manifest](https://github.com/chainjump/randomx-sp1/blob/v0.1.0/release/SHA256SUMS)
  covers the flat files attached to that release.

The exact build inputs, Docker image digest, lockfile hash, ELF hashes,
disassembly review, execution measurements, and vkey are recorded in
`evidence/reproducible-build-2026-07-30.md`. The request, proof, public output,
cost, local verification, and Ethereum-mainnet verification are recorded in
`evidence/network-proof/README.md`.

## Recovery

The source and retained binary data can be recovered from the signed release
or this Git history. The ELF can also be rebuilt from the pinned source and
Docker image and checked byte-for-byte; its vkey can then be derived locally.
Rebuilding source does not recreate the paid network proof, so the proof data
is retained both in Git and as release assets. A downstream parent program has
a different ELF and must establish and retain its own identity and proof.
