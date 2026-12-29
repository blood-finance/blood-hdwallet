# Contributing to `blood-hdwallet`

`blood-hdwallet` is a pure, deterministic, zero-capability (`caps: []`), zero-FFI BIP-32 / BIP-39 / BIP-44 hierarchical deterministic key derivation library written in Blood.

## Non-Negotiable Invariants

- **`caps: []` stays empty:** Never add `.Fs`, `.Net`, `.Clock`, `.Env`, `.Process`, or `.Random` to `package.blood` or add host-service `needs` to production functions.
- **Zero FFI & zero floats:** All secp256k1 `U256`/curve arithmetic, RIPEMD-160, and Base58Check encoding/decoding stay pure Blood integer arithmetic (using only Blood's `std.crypto` for SHA-256, HMAC-SHA512, and PBKDF2-HMAC-SHA512).
- **Strict BIP-32 / BIP-39 validation:** Reject invalid private scalars (`0` or `>= N`), invalid/off-curve or non-canonical (`x >= P`) compressed public keys, hardened public derivation, depth `> 255`, non-canonical derivation paths, and malformed Base58Check/xprv/xpub payloads.
- **Keep benchmarks in `bench_tests.blood`:** Never import `std.perf.Bencher` in production files so downstream `caps: []` consumers pass `blood check`.

## Local Verification

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
blood-mutants --repo . --workers 4 --fail-under 85
```

Contributions are dual-licensed under **`MIT OR Apache-2.0`**.
