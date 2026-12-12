# Liquidity Lock V2 (X1 Mainnet)

This branch holds the V2 source of `liquidity_lock_program` that is deployed on X1 Mainnet.

| Item | Value |
|---|---|
| Program ID | `BLM1UpG3ZJQnini6sG3oqznTQnsZCCuPUaLDVHEH4Ka1` |
| Deploy slot | 97466360 |
| sha256 of the built `target/deploy/liquidity_lock_program.so` | `5c20697ee5377bbfb3044927d63eef223fb17bdb15e0b312977edd813c050409` |
| Base commit | `50f2fd9` (the previous version on `main`) |

The on-chain program data was read on 2026-12-12 and matches this sha256.

## Rebuild

Toolchain: Agave/Solana CLI 2.1.21, `cargo build-sbf` (platform-tools v1.43, rustc 1.79), using the committed `Cargo.lock`.

```
cargo build-sbf
sha256sum target/deploy/liquidity_lock_program.so
```

Older documents in this repository (README, verification notes, any committed `.so` file) describe the earlier version.
