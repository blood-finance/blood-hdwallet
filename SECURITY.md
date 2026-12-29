# Security Policy (`blood-hdwallet`)

> **Pre-Alpha / Unaudited — Do NOT Use for Real Mainnet Keys:** `blood-hdwallet` is built on pre-alpha `anomalyco/blood` (`v0.0.26`) using a pure-Blood **variable-time** double-and-add secp256k1 implementation, best-effort local zeroization (`wipe()`), and SHA-256 / HMAC-SHA512 / PBKDF2-HMAC-SHA512 from Blood's unaudited `std.crypto`. It is **not** side-channel hardened and **must not** be used to generate, derive, or store real mainnet wallets, seed phrases, or production private keys.

## Security Scope

High-priority issues for `blood-hdwallet` include:
- BIP-32 / BIP-39 / BIP-44 derivation divergence from official specifications or test vectors
- Acceptance of invalid scalars (`0` or `>= N`), off-curve or non-canonical (`x >= P`) public keys, or point-at-infinity results
- Public-child derivation accepting hardened indices or violating `derive_child_pub(parent.neuter(), i) == derive_child_priv(parent, i).neuter()`
- Base58Check checksum bypass, version confusion (`xprv` vs `xpub`), or BIP-32 header structural validation bypass
- Derivation path parser integer overflow, trailing-garbage acceptance, or depth overflow
- Accidental capability creep out of `caps: []`

## Private Disclosure

Do **not** file public issues for security bugs. Report privately via **GitHub Private Vulnerability Reporting** ("Security" -> "Report a vulnerability") with a minimal reproducer or seeded test case.
