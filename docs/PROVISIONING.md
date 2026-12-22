# Provisioning Guide: fido2prf Identity

This guide covers provisioning a FIDO2 authenticator with an
`age-encryption.org/fido2prf` identity using
[age-plugin-fido2prf](https://github.com/FiloSottile/typage).

---

## Prerequisites

- **FIDO2 authenticator** with `hmac-secret` support and user verification
- **PIN configured** on the authenticator (required by `-generate`)
- **Go 1.25+** and **libfido2** (to build the plugin)
- **`age`** v1.4.0+ (download from [FiloSottile/age releases](https://github.com/FiloSottile/age/releases))
- **`age-plugin-fido2prf`** v0.4.0+ from [typage](https://github.com/FiloSottile/typage)
- USB connection for the security key

---

## Provisioning

### Generate the identity

```bash
age-plugin-fido2prf -generate example.com > identity.txt
```

The argument is the relying party ID. Use the website's origin hostname (or a
parent domain) if the credential will be used in a browser.

The command prompts for the security key PIN, creates a non-discoverable
credential with `hmac-secret` enabled, and prints the identity:

```
AGE-PLUGIN-FIDO2PRF-1...
```

### Options

| Setting | Description | Default |
|---------|-------------|---------|
| `-generate <RPID>` | Create a credential for the relying party ID | Required |
| Credential type | Non-discoverable (non-resident) | Fixed |
| User verification | PIN or built-in UV, required for every use | Fixed |

### Examples

Generate an identity for use on `https://app.example.com`:

```bash
age-plugin-fido2prf -generate app.example.com > identity.txt
```

### Save the output

Save the single-line identity as `identity.txt`. It contains **no secret key
material**: no credential private key, `hmac-secret` secret, or PIN. It is safe
to store in a dotfile or password manager.

It is also not optional. The credential is non-discoverable, so the identity
is required to select it and cannot be regenerated if lost.

### Verify the identity

There is no list command. Perform a round trip:

```bash
age -e -i identity.txt -o test.txt.age test.txt
age -d -i identity.txt -o test.txt.out test.txt.age
cmp test.txt test.txt.out
```

### Encrypt and decrypt

```bash
# Encrypt
age -e -i identity.txt -o secret.txt.age secret.txt

# Decrypt
age -d -i identity.txt -o decrypted.txt secret.txt.age
```

Both operations require the security key and user verification. `-e` is
required when `-i` is used for encryption.

---

## Browser-Created Identities

A `security-key` credential created in the browser with typage can be used by
the CLI. Save the returned `AGE-PLUGIN-FIDO2PRF-1...` string as `identity.txt`:

```ts
const identity = await age.webauthn.createCredential({
    type: "security-key", keyName: "age encryption key" })
```

The credential must be held by an attached FIDO2 authenticator. Conversely, a
CLI-generated credential works in the browser only if its relying party ID
matches the website's origin. See the
[Security Model](SECURITY.md#identity-storage-and-user-verification) for what
the identity contains.

---

## Verify FIDO2 Encryption

After encrypting a file, verify the stanza type:

```bash
grep -am1 '^-> ' secret.txt.age | awk '{print $2}'
# Should output: age-encryption.org/fido2prf
```

The stanza has one argument: a 16-byte nonce encoded as unpadded base64 (22
characters). Its body is 32 bytes: the encrypted 16-byte file key plus the
ChaCha20-Poly1305 authentication tag.

---

## Relying Party Reference

| Context | Relying Party ID |
|---------|------------------|
| CLI only | Any stable WebAuthn RP ID, such as `example.com` |
| Browser | The origin hostname, such as `app.example.com` |
| Subdomains | A parent domain such as `example.com` is also valid |
| CLI → browser | The CLI `-generate` RP ID must match the website origin |

The credential is scoped to its relying party ID and cannot be used with a
different one.

---

## Troubleshooting

### age can't find age-plugin-fido2prf

Ensure the plugin binary is on your `PATH`. age discovers plugins by looking
for `age-plugin-<name>`:

```bash
# Option 1: Install system-wide
sudo cp "$(go env GOPATH)/bin/age-plugin-fido2prf" /usr/local/bin/

# Option 2: Add to PATH for this session
export PATH="$PATH:$(go env GOPATH)/bin"
```

### no FIDO2 devices found / multiple FIDO2 devices found

`-generate` requires exactly one connected authenticator. Remove the others
and retry. For encryption and decryption, the plugin searches all connected
devices for the credential ID.

### FIDO2 device doesn't support HMACSecret extension

The authenticator does not support the CTAP2 `hmac-secret` extension. Use an
authenticator with `hmac-secret` and user verification support.

### no matching FIDO2 device

The credential ID is not present on any connected authenticator. Connect the
original security key; a non-discoverable credential cannot be recovered from
a different device.

### PIN is not set or user verification fails

If `-generate` fails with `failed to make credential: pin not set`, the
authenticator has no FIDO2 client PIN. The plugin cannot create one. On a
YubiKey, set or change the PIN with
[YubiKey Manager (`ykman`)](https://www.yubico.com/support/download/yubikey-manager/):

```bash
ykman fido access change-pin
```

### The identity works in the CLI but not the browser

The relying party ID must match the website's origin hostname, or a parent
domain. A credential generated with `-generate example.com` cannot be used on
an unrelated origin. The browser also needs WebAuthn PRF support.

### age version too old

Install `age` v1.4.0+ and typage v0.4.0+ if encryption with `-i` is rejected
or recipient labels are inconsistent.