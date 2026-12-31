<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
    <img src="assets/banner-dark.svg" alt="blood-hdwallet — Offline BIP-32 / BIP-39 / BIP-44 HD key derivation with linear secret hygiene" width="100%" />
  </picture>
</div>

<p align="center">
  <strong>Offline BIP-32 / BIP-39 / BIP-44 HD key derivation with linear secret hygiene.</strong>
</p>

<p align="center">
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Blood-0.0.28-dc2626?style=flat-square" alt="Blood 0.0.28" /></a>
  <img src="https://img.shields.io/badge/caps-none%20%5B%5D-dc2626?style=flat-square" alt="caps: []" />
  <a href="https://github.com/jackrdye/blood-mutants"><img src="https://img.shields.io/badge/mutants-95.02%25-238636?style=flat-square" alt="Mutation kill rate 95.02%" /></a>
  <a href="LICENSE-MIT"><img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-1f6feb?style=flat-square" alt="MIT OR Apache-2.0" /></a>
</p>

<p align="center">
  <a href="#verification--performance-scorecard">Scorecard</a> ·
  <a href="#install">Quickstart</a> ·
  <a href="#quick-example">Demo</a> ·
  <a href="https://github.com/blood-finance">Blood Finance Org</a>
</p>

> [!WARNING]
> **Pre-alpha / unaudited.** Built on pre-alpha `anomalyco/blood` (`v0.0.28`). Not audited and not intended for production real-money funds — use synthetic data only.

## Verification & Performance Scorecard

| Axis | Verified Status (`Blood 0.0.28 #43475fb3` check/lint/test/fuzz; baseline mutants/benches `0.0.26`, Apple Silicon) |
| :--- | :--- |
| **Capability Isolation** | `caps: []` · zero production `needs {}` · zero FFI · zero floats |
| **Checks & Sanitizers** | `blood check --all-errors` · `0` lint (`{"lexicon": true}`) · 11/11 VM & `-O3` · `--guard=underflow` · `--asan` |
| **Timed VM Fuzzing** | `blood test --fuzz 5s` — **0 failures** (1,405 cases / 26 corpus / 797 edges) |
| **Mutation Testing** | [`blood-mutants`](https://github.com/jackrdye/blood-mutants) unfiltered: **95.02%** (191/201 killed, **0 unviable**, 0 timeouts) |
| **Golden Vectors** | Official BIP-32 TV1 (6/6 `xprv`+`xpub`), TV2 (6/6 `xprv`+`xpub`), 5 BIP-39 PBKDF2-HMAC-SHA512 vectors, BIP-44 `m/44'/60'/0'/0/0`, 8 RIPEMD-160 vectors |
| **Native `-O3` Speed** | `bench_bip32_derive_path` (`m/44'/60'/0'/0/0`): **765.2 µs/iter** (1.8 MiB RSS) · `bench_bip39_seed_12w`: **355.1 µs/iter** (1.8 MiB RSS) |

## Features (`v0.1.0`)

- **Minimal self-contained secp256k1 (`secp256k1.blood`):** Pure-Blood 256-bit unsigned limb arithmetic (`U256`), fast secp256k1 prime-field reduction, Jacobian point doubling/addition, compressed SEC1 public-key derivation (`privkey_to_compressed_pubkey`), scalar addition modulo `N` (`scalar_add_mod_n`, rejecting zero or `>= N`), and compressed public-key tweaking (`point_add_compressed`, rejecting off-curve, non-canonical `x >= P`, invalid scalars, and point-at-infinity results).
- **Strict BIP-39 utilities (`bip39.blood`):**
  - `entropy_checksum_bits(entropy)` & `validate_entropy_checksum(entropy, checksum_bits)` for exact 128/160/192/224/256-bit entropy via SHA-256.
  - `mnemonic_to_seed(mnemonic, passphrase) -> [u8; 64]` implementing exact PBKDF2-HMAC-SHA512 (`2048` rounds, salt `"mnemonic" + passphrase`, callers pass UTF-8 NFKD-normalized strings).
- **Strict BIP-32 / BIP-44 key derivation (`bip32.blood`):**
  - `ExtendedPrivKey` (intentionally omitting `Show`, with best-effort `wipe()`) & `ExtendedPubKey`.
  - `master_from_seed(seed)` (16..=64-byte seeds via HMAC-SHA512 key `"Bitcoin seed"`, rejecting `IL == 0 || IL >= N`).
  - `derive_child_priv(parent, index)` (hardened `>= 0x8000_0000` and normal `< 0x8000_0000`, rejecting `depth == 255` and invalid child scalars).
  - `derive_child_pub(parent_pub, index)` (watch-only normal derivation; strictly rejects hardened indices and `depth == 255`).
  - Strict `parse_derivation_path(path)` & `derive_path(master, path)` supporting `'` / `h` / `H` hardened markers and rejecting empty paths, trailing/duplicate slashes, leading zeros, non-digits, indices `>= 2^31`, and depths `> 255`.
  - Pure-Blood RIPEMD-160 (`ripemd160` / `hash160`) and bounded Base58Check (`base58check_decode` capped at `MAX_BASE58CHECK_LEN = 128`; `encode_xprv` / `encode_xpub` / `decode_xprv` / `decode_xpub`, exact 111-byte mainnet `0x0488ADE4` / `0x0488B21E` check, double-SHA-256 checksum, and BIP-32 depth-0 structural validation on both encode and decode).

## Install

```sh
blood pkg add github:blood-finance/blood-hdwallet@v0.1.0 --name blood_hdwallet
```

Or pin directly in `package.blood` with zero ambient capabilities:

```blood
deps: [
    Dep {
        name: "blood_hdwallet"
        source: .Git {
            url: "https://github.com/blood-finance/blood-hdwallet"
            tag: "v0.1.0"
        }
        caps: []
    }
]
```

```sh
blood pkg lock && blood map blood_hdwallet
```

## Quick Example

```blood
namespace demo

pub fn derive_eth_account_zero() -> str fails { blood_hdwallet.Error } {
    let seed: [u8; 64] = blood_hdwallet.mnemonic_to_seed(
        "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about",
        "",
    )?
    let master: blood_hdwallet.ExtendedPrivKey = blood_hdwallet.master_from_seed(seed)?
    let child: blood_hdwallet.ExtendedPrivKey = blood_hdwallet.derive_path(master, "m/44'/60'/0'/0/0")?
    let xpub: str = blood_hdwallet.encode_xpub(child.neuter()?)?
    child.wipe()
    master.wipe()
    xpub
}
```

> Star `blood-hdwallet` to keep pure-Blood BIP-32/39/44 derivation and official TV1/TV2 test vectors handy.

## Verification & Benchmarks

Verified on Apple Silicon (`macos-arm64`, Blood `0.0.26` `#26b18274`; benchmark timings vary with CPU model and machine load):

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

| Benchmark | Sampled Median (`-O3`) | p95 | Peak RSS | Notes |
| :--- | ---: | ---: | ---: | :--- |
| `blood_hdwallet.bench_bip32_derive_path` | **765,234 ns/iter** (765.2 µs) | 774,137 ns/iter | 1.8 MiB | Master + 5-level BIP-44 derivation (`m/44'/60'/0'/0/0`) in pure zero-FFI Blood |
| `blood_hdwallet.bench_bip39_seed_12w` | **355,127 ns/iter** (355.1 µs) | 358,870 ns/iter | 1.8 MiB | 12-word BIP-39 PBKDF2-HMAC-SHA512 (2,048 rounds) -> 64-byte seed |

## Contributing & Security

See [AGENTS.md](AGENTS.md) (for coding agents & fast repo orientation), [CONTRIBUTING.md](CONTRIBUTING.md), and [SECURITY.md](SECURITY.md).

## License

Dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE)).
