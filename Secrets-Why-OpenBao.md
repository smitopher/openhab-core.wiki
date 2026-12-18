> **AI-drafted:** Claude wrote this page from my decisions and test results, and I reviewed it.

# Why OpenBao

The Secrets API keeps no secret in core.
Add-ons of the new `secrets` type store and encrypt the secrets, and [OpenBao](https://openbao.org/) is the first one.
This page explains the choice, and why the alpha connects to an external OpenBao server.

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

## Why the Alpha Uses an External Server

The RFC defines two modes. In external mode, openHAB connects to an OpenBao server that the user runs. In embedded mode, the add-on would run `bao server` itself. The alpha uses external mode, for these reasons:

- **Embedded mode does not exist yet.** It is a proposal for phase 4. It needs a supervisor for the `bao` process, storage under `userdata`, an unseal key sealed with the platform secure storage, and recovery key shares for a new host.
- **Embedded mode is an open question.** Open question 5 of the RFC asks whether openHAB wants to download, supervise and patch a security-critical binary.
- **The alpha tests core and the add-on.** Phase 1 and the provider talk to OpenBao through its HTTP API. An external server tests exactly that path, with nothing else in between.
- **OpenBao unseals itself in external mode.** Its own unseal is the job of the operator, and open question 4 asks whether rule 1 of the RFC covers it. A [dev server](https://openbao.org/docs/concepts/dev-server/) starts unsealed and keeps everything in memory, so the tests run unattended and leave nothing behind.
- **Some users already run a server.** External mode is also the production mode for a user who runs OpenBao or Vault for other systems.

A production server needs real storage, TLS certificates from your own CA, and an unseal method. The [server configuration](https://openbao.org/docs/configuration/seal/) describes the seal options.

## Further Reading

- [OpenBao documentation](https://openbao.org/docs/)
- [Install OpenBao](https://openbao.org/docs/install/)
- [`bao server`](https://openbao.org/docs/commands/server/)
- The RFC: [openhab/openhab-core#5990](https://github.com/openhab/openhab-core/issues/5990)
