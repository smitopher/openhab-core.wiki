> **AI-drafted:** Claude wrote this page from my decisions and test results, and I reviewed it.

This page is the quickest way to try the Secrets API alpha.
Local encryption encrypts the passwords in the configuration of Things and channels, so that you can share the configuration or keep it in Git.
It needs no server and no account.
From alpha 6, you encrypt passwords and manage the key in the Main UI. The console has the same actions.

The alpha contains unmerged code. Do not use it for a production installation, and use test values only.

## What You Need

- **Java 21**, 64-bit.
- **A place for the key.** openHAB finds the hardware in the first three rows by itself:

  | Host                             | Backend          | Before the first password                             |
  | -------------------------------- | ---------------- | ----------------------------------------------------- |
  | macOS on Apple Silicon           | `secure-enclave` | Nothing                                               |
  | Windows 11 with a TPM 2.0        | `cng`            | Nothing                                               |
  | Linux with a TPM 2.0 and systemd | `systemd-creds`  | [Run the commands from the page](#prepare-the-key)    |
  | A YubiKey 5 on Linux             | `pkcs11`         | [Prepare the YubiKey](#yubikey)                       |
  | A host without such hardware     | `software`       | [Accept that it is NOT SECURE](#no-hardware)          |

## Install the Alpha

Download alpha 8 from the [release page](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-8), and check its SHA-256 hash.
The alpha runs next to an existing openHAB, with its own folder and its own ports.

### macOS, or Linux Without a TPM

1. Extract the archive into a new folder. On macOS:

   ```bash
   OH=~/openhab-alpha
   mkdir -p "$OH" && unzip -q openhab-5.3.0-SNAPSHOT-secrets-alpha-8.zip -d "$OH"
   ```

   On Linux:

   ```bash
   OH=~/openhab-alpha
   mkdir -p "$OH" && tar -xzf openhab-5.3.0-SNAPSHOT-secrets-alpha-8.tar.gz -C "$OH"
   ```

1. The archive also has the OpenBao add-on, which starts its own server and can download about 180 MB. This page does not need it. To use only local encryption, delete it before the first start:

   ```bash
   rm "$OH/addons/org.openhab.secrets.openbao-5.3.0-SNAPSHOT.jar"
   ```

1. Move the console and the language server to free ports:

   ```bash
   sed -i.bak 's/^sshPort = 8101$/sshPort = 8102/' "$OH/userdata/etc/org.apache.karaf.shell.cfg"
   printf '\norg.openhab.lsp:port=5008\n' >> "$OH/conf/services/runtime.cfg"
   ```

1. Start openHAB:

   ```bash
   OPENHAB_HTTP_PORT=8081 OPENHAB_HTTPS_PORT=8444 "$OH/start.sh"
   ```

   The first start takes a few minutes. The console opens in the same terminal.

1. Open `http://localhost:8081`, and create the administrator account.

### Windows

Follow [Alpha Setup: Windows](Secrets-Alpha-Setup-Windows#install-the-alpha) with the alpha 8 archive.
To use only local encryption, delete the OpenBao JAR file from `addons\` before the first start.
Skip the OpenBao server, the three `org.openhab.secrets.openbao` settings and the enrollment.

### Linux With a TPM

Follow [Alpha Setup: Linux with a TPM](Secrets-Alpha-Setup#install-the-alpha) with the alpha 8 archive, and with these changes:

- Skip the parts about the OpenBao server, the AppRole and the `secret_id`.
- In `conf/services/runtime.cfg`, set only `org.openhab.lsp:port=5008`.
- Leave the `LoadCredentialEncrypted` line out of the service file. Without its credential, the service does not start.

Without its own key, the OpenBao add-on starts no server, so you can leave it in `addons/` or delete it.

## Prepare the Key

The setup in Settings → Secrets does this step: select `Set up Local Encryption`. The page shows it when the add-on is installed.
After the setup, openHAB encrypts new passwords with Local Encryption, also if OpenBao runs.
It creates the key and shows the recovery key, so that you can save it offline.

Without the wizard, open Settings → Secrets in the Main UI.
The page shows what protects the key, for example `The TPM of this host`, and the state of the key:

| The page shows                                        | Next step                                                          |
| ----------------------------------------------------- | ------------------------------------------------------------------ |
| `No key yet`                                          | [Encrypt a password](#encrypt-a-password). openHAB makes the key.  |
| `No key`, and commands to copy                        | Run the commands, as the next paragraph describes.                 |
| `Not set up`                                          | See [YubiKey](#yubikey) or [No Hardware](#no-hardware).            |
| `openHAB cannot open the key`                         | Read the reason on the page. The log has more details.             |

On Linux with a TPM, openHAB cannot write the key itself, so root creates it.
Select `Copy the commands`, and run them in a terminal on the host.
They contain the name of your openHAB service, they keep an existing key, and they restart openHAB.
Then load the page again. It shows `Ready` and the id of the key.

## Encrypt a Password

1. Open Settings → Things, and add a Thing of the `Secrets Test Binding` with the type `Secret Check`.
1. Enter `correct-horse` as the `Secret`.
1. Enter its SHA-256 as `Expected SHA-256`:

   ```text
   9dca666eb54730714630d1519264a7bf1eeaad00b8f2edc90d3ecbfad928d163
   ```

1. Leave `Encrypt when I save` on, and save the Thing.

The Thing goes `ONLINE` when openHAB decrypts the value correctly.
Open the Thing again: the field shows `Encrypted`, and `Replace` lets you enter a new password.
The `Code` tab shows the `${ENCRYPTED:local/…}` value.

If openHAB cannot encrypt the password, it does not save the Thing, and the field shows `Save without encryption`.
Enable that only if you accept a password in plaintext.

An encrypted value works only for its own Thing and parameter.
If you duplicate the Thing, the Main UI asks for the password again.

## Encrypt a Value for a File

For a Thing in a `.things` file, encrypt the value in the [console](https://www.openhab.org/docs/administration/console.html).
On Windows and with a Linux service, connect to port 8102.

1. Encrypt a test value. The Thing does not have to exist yet:

   ```text
   openhab:local encrypt secretstest:check:local secret
   ```

   Type `correct-horse` two times. The console shows only `*`, and then the encrypted value.

1. Put the complete `${ENCRYPTED:local/…}` value into `conf/things/local.things`:

   ```java
   Thing secretstest:check:local "Local" [ secret="${ENCRYPTED:local/…}", expectedSha256="9dca666eb54730714630d1519264a7bf1eeaad00b8f2edc90d3ecbfad928d163" ]
   ```

To see that openHAB refuses a copied value, copy the line and change the UID to `secretstest:check:copy`.
The copy stays `UNINITIALIZED` with the reason `DECRYPTION_FAILED`.

## Keep the Recovery Key

The key exists only on this host. To use the encrypted passwords on a new host, you need the recovery key.

The Main UI shows and accepts it only over HTTPS, or in a browser on the openHAB host.
From another computer, select `Open with HTTPS` on the Secrets page.
Your browser warns about the certificate, because openHAB creates it itself.

1. On the Secrets page, select `Show the recovery key once`, and enter your openHAB password.
1. Write the recovery key down and keep it offline. openHAB does not show it again, and anyone with this key and your configuration can read every encrypted password.

On a new host, select `Restore a recovery key` before you encrypt a password there. Things with encrypted passwords then start.
If the host already has a key, type `REPLACE` to confirm. Passwords of the replaced key then do not work anymore.

In the console, the commands are `openhab:local recovery` and `openhab:local restore`.
With `systemd-creds`, root seals the recovery key instead. `addons/README-local.md` in the archive has the command.

## Make a New Key

If you lose the recovery key, select `Make a new key` on the Secrets page and type `RESET`, or run `openhab:local reset`.
Every encrypted password then becomes useless, so enter each password again at once.
A running Thing stays online with its old password, but it fails at its next start.

With `systemd-creds`, root creates the new key. `addons/README-local.md` has the command.

## Move From a Software Key to Hardware

If you used the `software` backend before, the Secrets page shows `An older backup can still open this key` after the move to hardware.
Make a new key, and give your devices new passwords, because the backup also opens the old ones.
Alpha 6 notices only a move that happens with alpha 6. If you moved before, do the same.

## Encrypt Through REST

An administrator can also encrypt a value through REST, for example from a script.
Create an API token on the profile page of the Main UI. The first command reads the token and does not show it:

```bash
read -rs TOKEN
curl -H "Authorization: Bearer $TOKEN" http://localhost:8081/rest/secrets/status
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
    -d '{"uid":"secretstest:check:rest","parameter":"secret","value":"correct-horse"}' \
    http://localhost:8081/rest/secrets/local/encrypt
```

The answer has the encrypted value in the field `reference`.
Use plain `http` only on the same host, because the request contains the value.
No endpoint returns or decrypts a secret.

## YubiKey

A YubiKey 5 can keep the key on Linux.
The section "Use a YubiKey on Linux" in `addons/README-local.md` has the complete steps, from the packages to the settings.
One test ran with a YubiKey 5C NFC on Ubuntu in WSL, so other results help.

If the YubiKey is not plugged in when openHAB starts, plug it in and restart openHAB.

## No Hardware

A host without a TPM or a Secure Enclave, such as a Raspberry Pi, can use the backend `software`.
**It is NOT SECURE.** The key is a file in `userdata/secrets`, so anyone with a copy of `userdata`, a backup included, can read every secret.
It protects only a configuration that you share without `userdata`.

On the Secrets page, select `Use a software key` and type `INSECURE`.
Without the Main UI, add these two lines to `conf/services/runtime.cfg` instead:

```ini
org.openhab.secrets.platform:backend=software
org.openhab.secrets.platform:softwareConfirmation=INSECURE
```

**Wanted: a tester with a Raspberry Pi.** We have no result from a Raspberry Pi or another arm64 Linux host yet.

## Limits

- openHAB decrypts values only in the configuration of Things and channels, not in add-on settings, rules, persistence or transformations.
- The add-on does not resolve `${SECRET:…}`. That needs a store such as OpenBao: see [Alpha Setup: Embedded Mode](Secrets-Alpha-Embedded-Mode). Both add-ons work together.
- The Main UI does not encrypt a password that you type in the `Code` tab.
- A password that you saved before stays as it is until you enable `Encrypt when I save` for it. Older backups still contain it.
- If no secrets add-on runs, the Main UI saves the password of a new Thing unencrypted, as openHAB always did.
- Never put `userdata/secrets` into a Git repository.

## Upgrade From an Older Alpha

- **From alpha 7,** the [release page](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-8) lists the files to replace.
- **From alpha 6,** use the list in the [notes of alpha 7](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-7), and take the files from the alpha 8 archive.
- **From alpha 5 or 5.1,** use the list in the [notes of alpha 6](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-6), and take the files from the alpha 8 archive.
- **From alpha 4,** also replace the files that the [notes of alpha 5](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-5) list. Take all of them from the alpha 8 archive.

If you use OpenBao, keep its JAR file in `addons/`.

## Remove the Alpha

Stop openHAB with `shutdown -f` in the console, and delete its folder.
On Windows and Linux with a TPM, follow the "Remove the Alpha" part of the platform page.
With `systemd-creds`, also delete the file `/etc/systemd/system/<service>.service.d/secrets-local.conf`.
If no other openHAB on the host uses local encryption, delete `/etc/credstore.openhab/org.openhab.secrets.local` too. All openHAB services on a host share that key.

## Report a Result

Report results on the RFC [openhab/openhab-core#5990](https://github.com/openhab/openhab-core/issues/5990).
Remove secret values, tokens and the recovery key from logs first.
