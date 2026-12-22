> **AI-drafted:** Claude wrote this page from my decisions and test results, and I reviewed it.

The runbook is a list of 14 tests for the alpha on Linux with a TPM. Alpha 2.1 passed them on a physical TPM, and alpha 2 also ran on Windows, macOS and in Docker, with the tests that apply there.
Each test creates one situation, such as a missing secret or a sealed OpenBao, and names the result that the design in the RFC requires.
Together, the tests cover the path from a reference in a Thing to a value in OpenBao, and every failure on the way.

The full runbook is `docs/test-release-linux-tpm.md` on the branch `secrets-phase2-base` of `smitopher/openhab-core`.
Install the alpha first, as [Alpha Setup](Secrets-Alpha-Setup) describes.

## Last Runs

Both runs were on 2026-12-18, on Ubuntu 26.04.1 with systemd 259 and Java 21.0.13, against an OpenBao 2.7.4 dev server with TLS on `127.0.0.1:8200`.

| Host                                                                                      | Result                                                   |
| ----------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| A Hyper-V VM with a virtual TPM and Secure Boot                                           | All 14 tests pass                                        |
| A mini PC with an Intel firmware TPM (PTT), Secure Boot off, next to a production openHAB | 13 tests pass. "Saving keeps the reference" did not run. |

Alpha 2 ran on 2026-12-19 against an OpenBao 2.7.4 dev server with TLS. On each platform, openHAB enrolled with a single-use wrapping token and sealed the `secret_id` with its backend. After a restart, a `${SECRET:}` and an `${ENCRYPTED:}` reference resolved, and no plaintext reached `userdata` or `conf`.

| Platform                                                                | Backend          | Extra result                                                                                                                               |
| ----------------------------------------------------------------------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Windows 11 with a firmware TPM 2.0, as the service `NT SERVICE\openHAB` | `cng`            | Only the service account can read the sealed folder. As LocalSystem, the backend is unavailable, and it works again after the switch back. |
| macOS 27.3 on an M2 Mac                                                 | `secure-enclave` | The key file has mode 600. A user who cannot read the folders gets a warning, and references wait with `UNKNOWN_PROVIDER`.                 |
| Docker 29 in WSL, the alpha image with SoftHSM2 added                   | `pkcs11`         | The add-ons came from the image. A wrapping token that somebody else used first leaves the stored `secret_id` alone.                       |

Alpha 2.1 ran on 2026-12-19 on the same mini PC, with the same versions, against a new OpenBao 2.7.4 dev server. It was installed from the published release, next to the production openHAB 5.3.0.RC1, which kept the same process through the whole run.

| Host                                                                                    | Result                                                                                            |
| --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| A mini PC with an Intel firmware TPM (PTT), Secure Boot off, next to production openHAB | All 13 checks of the test script pass, and "Saving keeps the reference" passes in a separate run. |

In this run, a pending Thing started 10 seconds after its secret was added, and the Things started 10 seconds after OpenBao was unsealed. No file in `userdata` held a secret value.

The test "Saving keeps the reference" needs a Thing that the UI creates. The alpha 2.1 run created one through the REST API, with a test administrator account, and linked a Switch item to the channel `save`. After the item got `ON`, `lastSaved` held a time, and `secret` still held the reference in the REST API and in the JSON database.
In the alpha 1 run on the mini PC, the test "A channel setting resolves" did not pass at first. The cause was the test script: it sent the text `REFRESH` to a String item, which replaced the state of the item. The alpha 2.1 run reads the item without a command, and the test passes.

## The Test Binding

Most tests use the Thing type `secretstest:check` of the test binding.
Its Thing resolves its `secret` setting and compares the SHA-256 hash of the result with `expectedSha256`:

- The Thing is `ONLINE` when the hashes match, and `OFFLINE` with `CONFIGURATION_ERROR` when they do not.
- The channel `fingerprint` shows the first 8 hex digits of the hash, so a tester can compare values but never sees them.
- The channel `channelCheck` does the same for a secret in the channel configuration.
- The channel `save` writes the resolved configuration back, the way a binding does after it changes a setting.

The binding never shows or logs the secret. The tests use the value `correct-horse`, whose hash starts with `9dca666e`.

## The Tests

| Test                         | What happens                                                                              | Expected result                                                                  | What it proves                                                                                           | PR     |
| ---------------------------- | ----------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | ------ |
| Backend is available         | openHAB starts with `backend=systemd-creds`.                                              | The settings page shows `systemd-creds`, and the log shows no warning.           | Core finds the TPM and the credential, and registers the platform secure storage.                        | B2     |
| Add-ons are installed        | openHAB loads the two JAR files from `addons/`.                                           | Both add-ons show as installed.                                                  | The `secrets` add-on type works, and the add-on resolves against the storage service.                    | C2, B2 |
| A secret resolves            | A file Thing refers to `${SECRET:openbao/test/router#password}`.                          | `ONLINE`, fingerprint `9dca666e`                                                 | The framework resolves a reference for the handler, and the add-on reads a KV field selected by `#`.     | A4, A5 |
| A wrong value fails          | The value in OpenBao changes to `other`, and the Thing restarts.                          | `OFFLINE`, another fingerprint                                                   | The handler gets the current value, and the status never shows the value.                                | A5     |
| A missing secret waits       | A Thing refers to a secret that does not exist.                                           | `UNINITIALIZED`, `HANDLER_CONFIGURATION_PENDING`, the reason `NOT_FOUND`         | The framework holds the Thing and does not give a placeholder to the handler.                            | A6     |
| A pending Thing recovers     | The missing secret is added to OpenBao.                                                   | `ONLINE` without a restart                                                       | The framework retries a held Thing. In the last run, the Thing started about 2 seconds after the change. | A6     |
| An encrypted value resolves  | A Thing has `${ENCRYPTED:openbao/vault:v1:…}`, encrypted with the context `<UID>/secret`. | `ONLINE`                                                                         | Transit decryption works with the context of the Thing and parameter.                                    | B1     |
| A copied ciphertext fails    | The same ciphertext goes into a Thing with another UID.                                   | Held with `DECRYPTION_FAILED`                                                    | Key derivation binds a ciphertext to one Thing and parameter.                                            | B1     |
| A channel setting resolves   | A channel configuration has a reference.                                                  | The item shows `9dca666e match`.                                                 | `getChannelConfig()` resolves references in channel configuration.                                       | A8     |
| Saving keeps the reference   | A UI Thing saves its resolved configuration through the channel `save`.                   | `lastSaved` has a time, and `secret` still holds the reference.                  | Core turns a saved resolved value back into the reference, so no plaintext reaches storage.              | A7     |
| OpenBao outage               | OpenBao is sealed with `bao operator seal`, and openHAB restarts.                         | Held with `UNAVAILABLE`, then `ONLINE` within about a minute after the unseal    | An outage is not a missing secret, and the Things recover by themselves.                                 | A6, B1 |
| A missing credential         | The unit has no `LoadCredentialEncrypted=` line.                                          | A warning that `CREDENTIALS_DIRECTORY` is not set, the reason `UNKNOWN_PROVIDER` | Without hardware-backed storage, the add-on does not start, and core uses no fallback.                   | B2     |
| A credential without the TPM | The `secret_id` is sealed with `--with-key=host`.                                         | "The TPM alone does not protect the credential", the reason `UNAVAILABLE`        | Core refuses a credential that a key file on disk also protects.                                         | B2     |

After each failure test, the runbook restores the working state, and every Thing goes `ONLINE` again.

Alpha 3 ran on 2026-12-20 in embedded mode, with no external OpenBao server. Its test scripts follow this runbook, with console commands instead of the OpenBao command line, and add checks for embedded mode: a killed server, the recovery key, and a key from other hardware. [Alpha Setup: Embedded Mode](Secrets-Alpha-Embedded-Mode) describes the mode.

| Platform                                                                | Backend          | Result                                                               |
| ----------------------------------------------------------------------- | ---------------- | -------------------------------------------------------------------- |
| The same mini PC, next to production openHAB                            | `systemd-creds`  | 23 of 23 checks pass. The add-on downloaded OpenBao.                 |
| Windows 11 with a firmware TPM 2.0, as the service `NT SERVICE\openHAB` | `cng`            | 14 of 16 checks pass. The 2 failures were faults of the test script. |
| macOS 27.3 on an M2 Mac                                                 | `secure-enclave` | 19 of 19 checks pass. The add-on used `bao` from Homebrew.           |

Alpha 4 ran on 2026-12-20 as an upgrade of the alpha 3 installations, on the same mini PC and the same Windows 11 host. Its test scripts add checks for automatic detection, a reset, logins, the web UI and, on Linux, the `software` backend. Linux passed 23 of 23 checks and Windows 18 of 18, each after fixes of the test script. [Alpha Setup: Embedded Mode](Secrets-Alpha-Embedded-Mode) describes the new parts.

## What the Runbook Does Not Cover

- **The TPM-sealed PIN of `pkcs11`** (B4). A separate test of alpha 6 ran `pkcs11` with a YubiKey 5C NFC (B3), outside this runbook.
- **A TPM-bound credential across a kernel or firmware update,** and a discrete TPM chip
- **A production OpenBao server,** with real storage, unsealing and TLS certificates
- **Real bindings.** The tests use only the test binding.

## Report a Result

Comment on the RFC [openhab/openhab-core#5990](https://github.com/openhab/openhab-core/issues/5990) with the test, your Linux release, systemd version, TPM type, and the log lines.
Remove secret values and tokens from the log first.
