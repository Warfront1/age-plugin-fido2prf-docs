# age-plugin-fido2prf-docs

Documentation for [FIDO2](https://www.yubico.com/authentication-standards/fido2/ "Fast Identity Online 2")
hmac-secret (`age-encryption.org/fido2prf`) identities in
[typage](https://github.com/FiloSottile/typage).

## Why this exists

The `fido2prf` identity type adds hardware-backed symmetric encryption to age
using the WebAuthn PRF extension. FIDO2 authenticators expose this as
`hmac-secret`, which uses HMAC (hash-based message authentication code) without
revealing the authenticator's secret. It combines:

- **Fast Identity Online 2 (FIDO2) security keys**: non-discoverable
  credentials with non-exportable secrets
- **WebAuthn pseudorandom function (PRF)**: deterministic outputs for each file
  nonce, available in the browser and from the CLI plugin

Because there is no public-key recipient, the identity string is used for both
encryption and decryption, and the security key is required for both.

## Compatibility

| Component | Requirement |
|-----------|-------------|
| `age` client | **v1.4.0+** |
| `typage` | **v0.4.0+** (plugin and Go library) |
| Go toolchain | **1.25+** (to build the plugin) |
| Authenticator | FIDO2 with `hmac-secret` and PIN or built-in user verification |
| OS | Linux, macOS, or Windows (`libfido2` required) |
| Browser (optional) | WebAuthn PRF support (e.g. Chrome 132+, macOS 15+) |

### Installing age

Download `age` v1.4.0+ from [FiloSottile/age releases](https://github.com/FiloSottile/age/releases).
The `age` package in some Linux distributions may ship an older version.
Verify with `age --version`.

## Install

Install `libfido2`, then build the plugin:

```bash
# Debian / Ubuntu
sudo apt install libfido2-dev golang-go

# macOS
brew install libfido2

go install filippo.io/typage/fido2prf/cmd/age-plugin-fido2prf@latest

# Add the plugin to your PATH
export PATH="$PATH:$(go env GOPATH)/bin"
```

Make sure `$(go env GOPATH)/bin` is on your `PATH`.

## Quick Start

### Generate an identity

```bash
age-plugin-fido2prf -generate example.com > identity.txt
```

This creates a non-discoverable credential on the security key and prints an
`AGE-PLUGIN-FIDO2PRF-1...` identity. The PIN is requested on the terminal. Keep
the identity file: it is required for both encryption and decryption and cannot
be recovered from the authenticator if lost.

If `-generate` reports `pin not set`, [set a FIDO2 PIN on the
authenticator](docs/PROVISIONING.md#pin-is-not-set-or-user-verification-fails)
first.

The RP ID (relying party ID) is a WebAuthn label for the service a credential
belongs to, not proof of domain ownership. It is chosen when the credential is
created and cannot be changed. In `-generate example.com`, `example.com` is the
RP ID.

| Use case | RP ID |
|----------|------|
| CLI only | A stable value such as `example.com`; no DNS or hosting required |
| Website-created identity, used in the browser and/or CLI | The page hostname by default, or a parent domain; stored in the identity so the CLI uses the same RP ID automatically |
| CLI-created identity → webpage | The RP ID chosen with `-generate`; it must match the page hostname or a parent domain, enforced by the browser |

### Encrypt

```bash
age -e -i identity.txt -o secret.txt.age secret.txt
```

`-e` is required when using an identity as a recipient.

### Decrypt

```bash
age -d -i identity.txt -o decrypted.txt secret.txt.age
```

## Browser demo

`demo/index.html` is a minimal WebAuthn/age demo. It creates an identity,
encrypts text, and decrypts it entirely in the browser. It loads typage v0.4.0
from jsDelivr, so an internet connection is required. Serve it over HTTPS or
from localhost, for example:

```bash
python3 -m http.server -d demo 8000
# Open http://localhost:8000
```

## Documentation

- [Provisioning Guide](docs/PROVISIONING.md): credential generation, browser
  interoperability, relying party IDs
- [Security Model](docs/SECURITY.md): PRF construction, identity storage,
  threat analysis

## CLI Reference

| Command | Description |
|---------|-------------|
| `age-plugin-fido2prf -generate <RPID>` | Generate a credential and print an identity |
| `age -e -i identity.txt` | Encrypt to the identity |
| `age -d -i identity.txt` | Decrypt with the identity |

## Background

The `age-encryption.org/fido2prf` recipient type uses:

- **WebAuthn PRF / CTAP2 hmac-secret**: two PRF evaluations per 16-byte nonce
- **HKDF-SHA256**: derives a 32-byte wrapping key from the 64-byte PRF output
- **ChaCha20-Poly1305**: wraps the 16-byte age file key with an all-zero nonce
- **Non-discoverable credential**: `RK=false`, `UV=true`, `hmac-secret` enabled
- **Identity encoding**: Bech32 `AGE-PLUGIN-FIDO2PRF-` with a CTAP2 CBOR
  payload: version, credential ID, relying party ID, and transports
- **Symmetric**: no `age1...` recipient and no secret key in the identity file

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or
[MIT License](LICENSE-MIT) at your option.

The `typage` software is copyright The age Authors and licensed under the
[BSD 3-Clause License](https://github.com/FiloSottile/typage/blob/main/LICENSE).