# Security Model: fido2prf

> **Peer review wanted.**
> This security analysis has not been independently verified. If you find errors or inaccuracies, please open an issue.

This document explains the security properties of the
`age-encryption.org/fido2prf` identity used by
[age-plugin-fido2prf](https://github.com/FiloSottile/typage) and typage's
WebAuthn support.

---

## PRF Construction

The `fido2prf` identity derives a file-wrapping key from the WebAuthn PRF
extension, implemented by FIDO2 authenticators as `hmac-secret`. It does not
use public-key encryption.

| Input | Source | Size |
|-------|--------|------|
| Credential secret | Authenticator, created with `hmac-secret` | Device-dependent |
| Nonce | Random per encryption | 16 bytes |
| PRF output | Two `hmac-secret` evaluations | 64 bytes |
| File key | age | 16 bytes |

Let `L = "age-encryption.org/fido2prf"`. The two PRF inputs are:

```
input_1 = L || 0x01 || nonce
input_2 = L || 0x02 || nonce
```

WebAuthn maps each input to a FIDO2 `hmac-secret` salt:

```
salt_n = SHA-256("WebAuthn PRF" || 0x00 || input_n)
```

The resulting secret and wrapping key are:

```
prf = hmac-secret(salt_1) || hmac-secret(salt_2)
key = HKDF-Extract-SHA256(salt = L, IKM = prf)
body = ChaCha20-Poly1305(key, nonce = 0^96, file_key)
```

`prf` is 64 bytes and `key` is 32 bytes. The body is 32 bytes: the encrypted
file key and the authentication tag. The all-zero AEAD nonce is safe because
the key is derived from a fresh random nonce for each encryption. The CLI
plugin reproduces the WebAuthn salt mapping directly, which is what makes
browser and CLI ciphertexts interoperable.

### Primitives and locations

| Operation | Primitive | Where it runs |
|-----------|-----------|---------------|
| Map PRF inputs to `hmac-secret` salts | SHA-256 | Browser or CLI |
| Evaluate `hmac-secret` using CredRandom | HMAC-SHA-256 | Authenticator |
| Derive the wrapping key | HKDF-SHA256 | PC software |
| Wrap/unwrap the age file key | ChaCha20-Poly1305 | PC software |
| Encrypt/decrypt the payload | age's symmetric payload encryption | PC software |

### Why two PRF evaluations

A single FIDO2 assertion can return two `hmac-secret` outputs. If only one were
used, a malicious client could put two files' inputs in the two slots and
unwrap both with one user presence check. Both outputs are required and bound
to the same nonce, so one assertion yields key material for one nonce only.

---

## What Ends Up on the Authenticator

When a credential is created, the authenticator generates a credential scoped
to the relying party ID, with `hmac-secret` enabled and user verification
required. The CLI creates a non-discoverable credential (`RK=false`).

| Component | Location | Access |
|-----------|----------|--------|
| Credential secret | Authenticator | Non-exportable; `hmac-secret` output requires UV |
| Credential ID | Identity file | Non-secret; needed to select the credential |
| Relying party ID | Identity file | Non-secret; scopes the credential |
| Transport hint | Identity file | `usb` for CLI-generated identities |
| PRF output and wrapping key | Host RAM | Ephemeral; recreated for each operation |
| PIN | Typed by the user | Not stored by the plugin |

No per-file state is stored on the authenticator. The nonce travels in the age
header, and the same credential unwraps any file made for its identity. No
attestation is requested and the assertion signature is not used; the AEAD tag
validates the derived key.

<details>
<summary>Example identity and stanza</summary>

```text
identity.txt
└── AGE-PLUGIN-FIDO2PRF-1...
    ├── version: 1
    ├── credential ID
    ├── relying party ID
    └── transports: ["usb"]

age header
└── -> age-encryption.org/fido2prf <nonce>
    └── ChaCha20-Poly1305 wrapped file key
```

</details>

---

## Encryption and Decryption

Only user verification and the two `hmac-secret` evaluations happen on the
authenticator. The browser or CLI handles the age format, key derivation, and
payload encryption and decryption.

### Encryption

| Step | Hardware security key | PC software: browser/CLI, typage, age |
|------|-----------------------|----------------------------------------|
| Generate values | Nothing | Generates a random 16-byte age file key and a separate random 16-byte nonce |
| Prepare PRF inputs | Nothing | Hashes the nonce into two `hmac-secret` salts |
| Evaluate PRF | Verifies user presence/PIN and computes two HMACs with its internal secret; returns 64 bytes | Sends the salts and receives the 64-byte PRF output |
| Derive wrapping key | Nothing | HKDF-SHA256 derives a 32-byte wrapping key |
| Wrap file key | Nothing | ChaCha20-Poly1305 encrypts the 16-byte file key; the wrapped key and authentication tag go in the age header |
| Encrypt payload | Nothing | Encrypts the file using the age file key and writes the nonce and wrapped key into the header |

### Decryption

| Step | Hardware security key | PC software: browser/CLI, typage, age |
|------|-----------------------|----------------------------------------|
| Read inputs | Nothing | Reads the identity, nonce, wrapped file key, and encrypted payload from the age header |
| Prepare PRF inputs | Nothing | Reconstructs the same two salts from the nonce |
| Evaluate PRF | Verifies user presence/PIN and computes the same two HMACs; returns the same 64 bytes | Sends the salts and receives the PRF output |
| Recover file key | Nothing | HKDF-SHA256 derives the same wrapping key; ChaCha20-Poly1305 authenticates and unwraps the 16-byte file key |
| Decrypt payload | Nothing | Verifies and decrypts the payload using the recovered file key |

The nonce is additional random data stored in plaintext in the age header. It
is not part of the file key and is not the ChaCha20-Poly1305 nonce. The wrapping
operation uses a 96-bit all-zero nonce because the wrapping key is derived
freshly for each encryption.

---

## Identity Storage and User Verification

The identity string is **not a private key**. It contains no credential private
key, `hmac-secret` secret, or PIN. Copying it does not let an attacker decrypt
files without the authenticator and successful user verification.

For non-discoverable credentials, however, the identity is required to locate
the credential. It cannot be enumerated from the authenticator, so losing it
means losing access to files encrypted to that credential, even if the security
key still works.

At use time, the CLI plugin probes connected authenticators without user
presence to find the credential ID, then performs an assertion with
`hmac-secret`. It tries built-in user verification first (for example, an
on-device fingerprint reader). If a client PIN is required, it requests one
through age's secret prompt and caches it in memory per device path for the
rest of the unwrap operation. The PIN is never written to disk.

The browser uses `userVerification: "required"` and the WebAuthn PRF extension
for the same operation.

---

## Threat Analysis

| Component | Classical Security | Quantum Security | Stored Where |
|-----------|--------------------|------------------|--------------|
| Credential secret | `hmac-secret`; non-exportable | No Shor-style public-key recovery | Authenticator |
| Identity string | Not secret | Not secret | `identity.txt` |
| Nonce | Public; random per file | Public | age header |
| PRF output | HMAC-SHA256 output | Symmetric | Host RAM |
| Wrapped file key | ChaCha20-Poly1305 | Symmetric | age header |

The plugin returns the `postquantum` label to age so this recipient can be
mixed with post-quantum recipients. This is a statement about age's
recipient-mixing policy, not the FIDO2 assertion signature algorithm; the
file-key construction has no ECDH leg.

The nonce and body are pseudorandom, and the header does not identify the
credential, so files cannot be linked to an identity or to each other without
decryption.

### Limits

- **Loss of the identity.** A non-discoverable credential cannot be enumerated
  from the authenticator. Without the identity, the original credential cannot
  be selected and its files become undecryptable.

- **Compromise of the authenticator plus user verification.** An attacker who
  obtains the security key and satisfies its UV check can decrypt recorded
  files. There is no forward secrecy against later authenticator compromise.

- **Compromise of the host during an operation.** The PRF output, wrapping key,
  and file key are present in RAM. The authenticator cannot protect values
  after they leave it.

- **A malicious relying party.** A party controlling the RP ID's origin can ask
  the browser for PRF evaluations for that origin. Choose the RP ID as carefully
  as the website origin it represents.