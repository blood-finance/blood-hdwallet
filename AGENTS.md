# `blood-hdwallet` — Agent & Contributor Guide

Offline BIP-39 mnemonic, BIP-32/BIP-44 HD key derivation, Base58Check, and `linear struct` secret hygiene (`caps: []`). (Verified on Blood `0.0.28`.)

## 1. Fast Orientation
```sh
blood map .                  # Package modules & public symbols
blood show blood_hdwallet.Error  # Inspect typed error / core definitions
```

## 2. File Map
- `bip39.blood` — BIP-39 2048-word dictionary, entropy checksum validation, and PBKDF2-HMAC-SHA512 seed derivation
- `secp256k1.blood` — Pure-Blood secp256k1 scalar multiplication and compressed public key encoding
- `bip32.blood` — BIP-32/BIP-44 hardened/normal CKD, Base58Check `xpub`/`xprv`, and explicit secret wiping
- `hdwallet_tests.blood / bench_tests.blood` — Official BIP-39/BIP-32/BIP-44 test vectors, fuzz, and benchmarks

## 3. Hard Invariants
- Strict `caps: []` and zero C bindings.
- Preserve `linear struct` / `Wipe.wipe_in_place` secret hygiene and 100% pass on official BIP-39/32/44 vectors.
- Keep `bench_*` functions strictly in `bench_tests.blood` and `blood lint` at `0` findings.

## 4. Mandatory Verification Gate
```sh
blood check --all-errors && blood lint
blood test && blood test --release --engine native
blood test --release --guard=underflow && blood test --release --asan
blood test --fuzz 5s
blood-mutants --repo . --diff origin/main --fail-under 90
```
