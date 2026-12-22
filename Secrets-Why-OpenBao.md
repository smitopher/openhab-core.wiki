> **AI-drafted:** Claude wrote this page from my decisions and test results, and I reviewed it.

The Secrets API keeps no secret in core.
Add-ons of the new `secrets` type store and encrypt the secrets, and [OpenBao](https://openbao.org/) is the first one.
This page explains the choice, and the two modes of the OpenBao add-on.

## What OpenBao Is

OpenBao is a secrets manager. It started as the community fork of the last open-source release of HashiCorp Vault.
[What is OpenBao?](https://openbao.org/docs/what-is-openbao/) gives an overview, and the source is on [GitHub](https://github.com/openbao/openbao).

The alpha uses these parts of OpenBao:

| Part                                                                      | Use in openHAB                                                          |
| ------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| [KV version 2](https://openbao.org/docs/secrets/kv/kv-v2/)                | Stores the values of `${SECRET:}` references.                           |
| [Transit](https://openbao.org/docs/secrets/transit/)                      | Encrypts and decrypts `${ENCRYPTED:}` values. The key stays in OpenBao. |
| [AppRole](https://openbao.org/docs/auth/approle/)                         | openHAB logs in with a `role_id` and a hardware-sealed `secret_id`.     |
| [Response wrapping](https://openbao.org/docs/concepts/response-wrapping/) | Gives openHAB a `secret_id` in a single-use token.                      |
| [Policies](https://openbao.org/docs/concepts/policies/)                   | Limit openHAB to its own path and its own Transit key.                  |
| [Seal and unseal](https://openbao.org/docs/concepts/seal/)                | OpenBao keeps its storage encrypted until it is unsealed.               |

## Why OpenBao

**History.** In August 2023, HashiCorp moved Vault from the Mozilla Public License 2.0 to the Business Source License 1.1, which is not an open-source license.
The community forked the last MPL-licensed release as OpenBao, which started under the Linux Foundation in late 2023.
IBM bought HashiCorp in early 2025.
OpenBao moved to the [OpenSSF](https://openssf.org/projects/) as a Sandbox project in 2025, and a Technical Steering Committee of member companies runs it.

**Reasons:**

- **License and governance.** OpenBao uses MPL 2.0, and several companies share control under a foundation. A license change by one company, like the change to Vault, is unlikely.
- **Self-hosted and offline.** OpenBao is one binary with built-in Raft storage. It runs on a Raspberry Pi, and it needs no cloud account or internet access.
- **Both providers in one product.** KV serves `${SECRET:}`, and Transit serves `${ENCRYPTED:}`. A Transit policy can permit encryption and refuse decryption, so a person or a CI job can create values that only openHAB can read.
- **A key that never leaves.** Transit with key derivation binds each value to one Thing parameter, so a copied value does not decrypt. Key rotation and rewrap never show the plaintext.
- **Scope and audit.** Policies give openHAB, and later each add-on, its own path. The audit log records each access.
- **No bearer token later.** OpenBao supports TLS certificate authentication with a private key that stays in hardware. The add-on can use it when core has an API for it.
- **Compatibility.** The add-on uses only the API that OpenBao shares with HashiCorp Vault, so Vault may also work. That is not tested.

**Limits.** OpenBao is at the OpenSSF Sandbox stage, the earliest stage. OpenBao must also unseal itself, and unattended unsealing needs hardware, the same as openHAB.

## Without OpenBao

From alpha 5, a user who only wants to encrypt the passwords in the configuration does not need OpenBao. [Local encryption](Secrets-Alpha-Local-Encryption) does that with a key that the platform secure storage seals. It has no store, so it does not resolve `${SECRET:}`, and it has no logins for people and no audit log. From alpha 5.1, the archive installs both add-ons, and a user can delete the one that they do not need.

## Two Modes

The add-on has two modes:

- **External mode**, the default up to alpha 3. openHAB connects to an OpenBao server that the user runs. It is the mode for a user who already runs OpenBao or Vault for other systems. Alpha 1 to 2.1 tested only this mode, with a [dev server](https://openbao.org/docs/concepts/dev-server/), which starts unsealed and keeps everything in memory. The unseal of an external server is the job of its operator, and open question 4 of the RFC asks whether rule 1 covers it.
- **Embedded mode**, from alpha 3, and the default from alpha 4. The add-on runs `bao server` on `127.0.0.1` itself. It initializes and configures the server on the first start, and unseals it at every start with a key that the platform secure storage seals. So a user needs no OpenBao knowledge. [Alpha Setup: Embedded Mode](Secrets-Alpha-Embedded-Mode) describes it.

Embedded mode answers part of open question 5 of the RFC, which asks whether openHAB wants to download, supervise and patch a security-critical binary. The add-on pins one OpenBao version with SHA-256 hashes, so a patch of OpenBao needs a new add-on release. An admin who wants to patch sooner installs `bao` and enters its path in the setting `baoPath`.

**Planned for alpha 8:** in external mode, openHAB can log in with a TLS client certificate instead of an AppRole. openHAB creates the key, the platform secure storage seals it, and the admin of the server registers the certificate. Then no `secret_id` exists. Embedded mode keeps its AppRole. The alpha 7 archives do not contain this login yet.

In external mode, a production server needs real storage, TLS certificates from your own CA, and an unseal method. The [server configuration](https://openbao.org/docs/configuration/seal/) describes the seal options.

## Further Reading

- [OpenBao documentation](https://openbao.org/docs/)
- [Install OpenBao](https://openbao.org/docs/install/)
- [`bao server`](https://openbao.org/docs/commands/server/)
- The RFC: [openhab/openhab-core#5990](https://github.com/openhab/openhab-core/issues/5990)
