> **AI-drafted:** Claude wrote this page from my decisions and test results, and I reviewed it.

This page tests embedded mode of the OpenBao add-on, which alpha 3 adds.
In embedded mode, openHAB runs its own OpenBao server on the same host, so you need no OpenBao server and no enrollment.
openHAB starts the server, configures it and unseals it by itself, with a key that the hardware seals.

The alpha contains unmerged code. Do not use it for a production installation, and use test values only.

## What You Need

- **Hardware for platform secure storage.** Embedded mode uses the same backends as the rest of the alpha:

  | Platform                         | Backend          | Install the alpha with                                         |
  | -------------------------------- | ---------------- | -------------------------------------------------------------- |
  | Linux with a TPM 2.0 and systemd | `systemd-creds`  | [Alpha Setup: Linux with a TPM](Secrets-Alpha-Setup)           |
  | Windows 11 with a TPM 2.0        | `cng`            | [Alpha Setup: Windows](Secrets-Alpha-Setup-Windows)            |
  | macOS on Apple Silicon           | `secure-enclave` | [Alpha Setup: macOS](Secrets-Alpha-Setup-macOS)                |
  | A host with a USB token          | `pkcs11`         | [Alpha Setup: PKCS#11 and Docker](Secrets-Alpha-Setup-PKCS11)  |

- **The `bao` program, or an internet connection.** The add-on uses the path in the setting `baoPath`, then `bao` on the `PATH`. Without either, it downloads OpenBao 2.7.4 from GitHub, about 180 MB, and refuses the download if its SHA-256 hash differs from the hash in the add-on.
- **Two free ports on `127.0.0.1`**, by default 8210 and 8211.

## Install the Alpha

1. Download alpha 3 from the [release page](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-3), and check its SHA-256 hash.
1. Follow the setup page of your platform from the table above, with these changes:
   - Skip the parts about the OpenBao server, the AppRole and the enrollment.
   - In `conf/services/runtime.cfg`, set the backend, and set embedded mode instead of `url`, `roleId` and `caCertificate`:

     ```ini
     org.openhab.secrets.platform:backend=secure-enclave
     org.openhab.secrets.openbao:mode=embedded
     ```

     Use `systemd-creds`, `cng` or `pkcs11` instead of `secure-enclave` on the other platforms.
1. **Only with `systemd-creds`:** root seals the key of embedded mode once, before the first start, because openHAB cannot write to this backend:

   ```shell
   sudo mkdir -p /etc/credstore.openhab
   head -c 32 /dev/urandom | sudo systemd-creds encrypt --with-key=tpm2 \
       --name=org.openhab.secrets.openbao.embedded - /etc/credstore.openhab/org.openhab.secrets.openbao.embedded
   ```

   Then add this line to the `[Service]` section of the openHAB unit, next to any other credential:

   ```ini
   LoadCredentialEncrypted=org.openhab.secrets.openbao.embedded:/etc/credstore.openhab/org.openhab.secrets.openbao.embedded
   ```

1. Start openHAB. Within about a minute, the log shows `The embedded OpenBao server is ready`.

## Show the Recovery Key

openHAB keeps the unseal key as the recovery key until you show it.
Until then, it logs a warning at every start.
Open the [console](https://www.openhab.org/docs/administration/console.html) on port 8102 and run:

```shell
openhab:openbao recovery
```

The command shows the key once and deletes openHAB's copy.
For a test, you can skip this step, or show the key and throw it away.
A restore on other hardware with the recovery key is not available in alpha 3.

## Store and Use a Secret

Embedded mode has no web UI and no token for a person.
Manage the values with these console commands:

| Command                                     | Result                                                                  |
| ------------------------------------------- | ----------------------------------------------------------------------- |
| `openhab:openbao put <name>`                | Stores a value, which you can then use as `${SECRET:openbao/<name>}`.   |
| `openhab:openbao remove <name>`             | Deletes a secret.                                                       |
| `openhab:openbao list`                      | Shows the names of the secrets, but not their values.                   |
| `openhab:openbao encrypt <UID> <parameter>` | Shows an `${ENCRYPTED:}` value for one parameter of a Thing or channel. |

`put` and `encrypt` ask for the value two times and show only `*`.

For example, store a test value and use it in a Thing of the test binding:

```shell
openhab:openbao put test/router#password
```

```java
Thing secretstest:check:router "Router" [ secret="${SECRET:openbao/test/router#password}", expectedSha256="<SHA-256 of your test value>" ]
```

The Thing goes online when the SHA-256 of the resolved value matches.
The [Alpha Examples](Secrets-Alpha-Examples) and the [Alpha Runbook](Secrets-Alpha-Runbook) have more references and tests.
They also apply to embedded mode, except the steps that use the OpenBao command line.

## What to Expect

- **The folder is closed.** Only the account that runs openHAB can open `userdata/openbao`. The key of embedded mode seals its files, so a copy is useless on other hardware.
- **Things with secrets can start about a minute late.** The add-on registers its providers while the server starts, so the first resolution fails and the Thing waits for the next retry of the framework. Open question 11 of the RFC asks how to close this gap.
- **A stopped server starts again.** If the `bao` process ends, the add-on starts it again after 30 seconds and unseals it.
- **A key from other hardware is refused.** After a cleared TPM, or with a `userdata` from another host, the add-on refuses to start the server and says so in the log. It changes nothing in `userdata/openbao`.

## Start Over

To start with an empty server, stop openHAB, delete the folder `userdata/openbao`, and start openHAB.
All secrets in the embedded server are then lost.
With `systemd-creds`, the sealed key in `/etc/credstore.openhab` can stay.

## Remove the Alpha

Follow the "Remove the Alpha" part of your platform page.
With `systemd-creds`, also delete `/etc/credstore.openhab/org.openhab.secrets.openbao.embedded`.
A downloaded `bao` is in the alpha's `userdata/openbao`, so it goes with the alpha.

## Report a Result

Report results on the RFC [openhab/openhab-core#5990](https://github.com/openhab/openhab-core/issues/5990).
Remove secret values, tokens and the recovery key from logs first.
