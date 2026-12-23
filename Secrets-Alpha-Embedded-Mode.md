> **AI-drafted:** Claude wrote this page from my decisions and test results, and I reviewed it.

This page tests embedded mode of the OpenBao add-on, which alpha 3 added and alpha 4 makes the default.
In embedded mode, openHAB runs its own OpenBao server on the same host, so you need no OpenBao server and no enrollment.
openHAB starts the server, configures it and unseals it by itself, with a key that the hardware seals.
To use an OpenBao server that you manage, see [Your Own OpenBao Server](Secrets-Alpha-External-OpenBao).

**If you only want to encrypt the passwords in your configuration, you do not need OpenBao.** [Alpha Setup: Local Encryption](Secrets-Alpha-Local-Encryption) is quicker.

The alpha contains unmerged code. Do not use it for a production installation, and use test values only.

## What You Need

- **Hardware for platform secure storage.** Embedded mode uses the same backends as the rest of the alpha:

  | Platform                         | Backend          | Install the alpha with                                         |
  | -------------------------------- | ---------------- | -------------------------------------------------------------- |
  | Linux with a TPM 2.0 and systemd | `systemd-creds`  | [Alpha Setup: Linux with a TPM](Secrets-Alpha-Setup)           |
  | Windows 11 with a TPM 2.0        | `cng`            | [Alpha Setup: Windows](Secrets-Alpha-Setup-Windows)            |
  | macOS on Apple Silicon           | `secure-enclave` | [Alpha Setup: macOS](Secrets-Alpha-Setup-macOS)                |
  | A host with a USB token          | `pkcs11`         | [Alpha Setup: PKCS#11 and Docker](Secrets-Alpha-Setup-PKCS11)  |

  The default backend `auto` finds `systemd-creds`, `cng` or `secure-enclave` by itself. `pkcs11` needs its own settings.
  A host with none of these can use the backend `software`, which is NOT SECURE. See [No Hardware](#no-hardware).

- **The `bao` program, or an internet connection.** The add-on uses the path in the setting `baoPath`, then `bao` on the `PATH`. Without either, it downloads OpenBao 2.7.4 from GitHub, about 180 MB, and refuses the download if its SHA-256 hash differs from the hash in the add-on.
- **Two free ports on `127.0.0.1`**, by default 8210 and 8211.

## Install the Alpha

1. Download alpha 8 from the [release page](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-8), and check its SHA-256 hash.
1. Follow the setup page of your platform from the table above, with these changes:
   - Skip the parts about the OpenBao server, the AppRole and the enrollment.
   - Skip the settings in `conf/services/runtime.cfg`. The backend `auto` and embedded mode are the defaults. Only `pkcs11` needs its settings.
   - Leave the OpenBao add-on in `addons/`.
   - On Linux with a TPM, leave the `LoadCredentialEncrypted` line out of the service file. Without its credential, the service does not start.
1. Start openHAB, open `http://localhost:8081` on the host, and create the administrator account.

## Follow the Wizard

1. In the first-use wizard, go to the step `Protect Your Passwords`, and select `Set Up OpenBao`. If you skipped the wizard, open Settings → Secrets, and select `Set up OpenBao`, then `Next`, and then `On this openHAB host`.
1. **Only on Linux with a TPM:** openHAB cannot write the key itself, so root creates it. The step leads to Settings → Secrets. The wizard there shows the commands with the name of your openHAB service. Run them in a terminal on the host, and then continue in the wizard. The commands restart openHAB.
1. Wait until OpenBao is ready. The first start can take a few minutes, because openHAB may have to download OpenBao.
1. Enter your openHAB password, and save the recovery key in a password manager or on paper. Do not keep it on the openHAB host.

## The Recovery Key

The hardware of the host locks the secrets, so a backup of openHAB alone cannot open them on another host.
Anyone with the recovery key and a copy of the openHAB data can read every secret.

- **openHAB shows the key only once.** Then it deletes its own copy. If you select `Later`, Settings → Secrets still offers the key, and openHAB logs a warning at every start.
- **The Main UI needs HTTPS for this,** or a browser on the openHAB host. Over HTTP from another computer, the popup leads to the HTTPS address.
- **The console also shows the key,** with `openhab:openbao recovery`.
- **openHAB cannot restore OpenBao on other hardware yet.** Save the key anyway, because openHAB does not show it again. The recovery key of local encryption works on a new host.

## Store and Use a Secret

Manage the values with these console commands, or in the web UI, which the next part describes:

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

## The Web UI and Logins

Add a user in the console. The command asks for the password two times and shows only `*`:

```shell
openhab:openbao user alice
```

A user can read, write and delete the secrets of openHAB and encrypt values, but cannot decrypt an `${ENCRYPTED:}` value.
A login has no MFA yet.

To use the OpenBao web UI, add this line to `conf/services/runtime.cfg`:

```ini
org.openhab.secrets.openbao:webUi=true
```

The web UI is then at `https://127.0.0.1:8210/ui`, on the loopback address only.
The browser warns about the certificate, because the add-on makes a new one at each start.
Before you log in, compare the SHA-256 fingerprint in the browser with the one in the log of openHAB.
From another computer, use an SSH tunnel, for example `ssh -L 8210:127.0.0.1:8210 <host>`.
Choose the method "Username", and find the secrets under `secret/openhab/`.

A server that alpha 3 created has no login for people.
The `user` command then says so, and you must reset the server first.

## Audit Log

The server writes an audit log to `userdata/openbao/audit.log`.
OpenBao writes a hash instead of each secret value.
The log is not rotated, and OpenBao refuses every request when the disk is full.

## What to Expect

- **The folder is closed.** Only the account that runs openHAB can open `userdata/openbao`. The key of embedded mode seals its files, so a copy is useless on other hardware.
- **openHAB talks to its server with TLS.** The add-on makes a certificate at each start and trusts only that one. OpenBao reads the private key from the file `userdata/openbao/server.key`, which the add-on deletes when the server answers.
- **Things with secrets start when the server is ready.** Until then, they wait with the reason `UNAVAILABLE`. In alpha 3 to 5.1, they could wait a minute longer.
- **A used port is named in the log.** If another program uses port 8210 or 8211, the add-on tries again every 30 seconds. You can also choose another `port` in its settings.
- **A stopped server starts again.** If the `bao` process ends, the add-on starts it again after 30 seconds and unseals it.
- **A key from other hardware is refused.** After a cleared TPM, or with a `userdata` from another host, the add-on refuses to start the server and says so in the log. It changes nothing in `userdata/openbao`.

## Reset

A reset deletes every secret of the embedded server, its recovery key and its audit log.
Run it in the console, and type `RESET` when it asks:

```shell
openhab:openbao reset
```

Any other answer deletes nothing.
The add-on then creates the server again, with a new recovery key.
It keeps a downloaded `bao`, so it does not download OpenBao again.
With a writable backend, the add-on also replaces the key of embedded mode.
With `systemd-creds`, the key that root sealed stays.

## Upgrade From Alpha 3

1. Stop openHAB.
1. Replace these four files with the files from the alpha 4 archive:
   - `runtime/system/org/openhab/core/bundles/org.openhab.core.secrets/5.3.0-SNAPSHOT/org.openhab.core.secrets-5.3.0-SNAPSHOT.jar`
   - `addons/org.openhab.secrets.openbao-5.3.0-SNAPSHOT.jar`
   - `addons/README-openbao.md`
   - `TEST-RELEASE.txt`
1. Empty the folders `userdata/cache` and `userdata/tmp`. On Windows, create the empty folder `userdata\tmp` again, because the service does not start without it.
1. Start openHAB.

The secrets and the server of alpha 3 stay.
To add a user, reset the server first.

## Upgrade From Alpha 4 or Later

- **From alpha 7,** the [release page](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-8) lists the files to replace.
- **From alpha 6,** use the list in the [notes of alpha 7](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-7), and take the files from the alpha 8 archive.
- **From alpha 5 or 5.1,** use the list in the [notes of alpha 6](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-6), and take the files from the alpha 8 archive. In alpha 5, delete the old folder `addons-optional/` too.
- **From alpha 4,** also replace the files that the [notes of alpha 5](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-5) list. Take all of them from the alpha 8 archive.

Keep the OpenBao JAR file in `addons/`. The secrets and the server stay.

## No Hardware

A host without a TPM or a Secure Enclave can use the backend `software`.
**It is NOT SECURE.** No hardware protects its key, so anyone with a copy of `userdata`, a backup included, can read every secret.
Use it only to try the alpha.
In the Main UI, open Settings → Secrets, select `Use a software key`, and type `INSECURE`.
Without the Main UI, add these two lines to `conf/services/runtime.cfg`:

```ini
org.openhab.secrets.platform:backend=software
org.openhab.secrets.platform:softwareConfirmation=INSECURE
```

Core logs a warning at every start, and it never picks this backend by itself.
When the host gets hardware later, set `backend=auto`.
Core then moves the values to the hardware once and deletes the software key.
An older backup still contains the software key and the old values, so change the passwords after the move.
`systemd-creds` is read-only for openHAB, so core cannot move the values to it.
It logs which folders to delete and uses `systemd-creds`.

## Remove the Alpha

Follow the "Remove the Alpha" part of your platform page.
With `systemd-creds`, also delete `/etc/credstore.openhab/org.openhab.secrets.openbao.embedded`.
A downloaded `bao` is in the alpha's `userdata/openbao`, so it goes with the alpha.

## Report a Result

Report results on the RFC [openhab/openhab-core#5990](https://github.com/openhab/openhab-core/issues/5990).
Remove secret values, tokens and the recovery key from logs first.
