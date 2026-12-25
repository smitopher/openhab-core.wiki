> **AI-drafted:** Claude wrote this page from my decisions and test results, and I reviewed it.

This page is the quickest way to try the Secrets API alpha.
From alpha 9, openHAB encrypts the passwords of Things and channels by itself.
You can then share the configuration, keep it in Git or make a safer backup.
You need no add-on, no server and no special hardware.

The alpha contains unmerged code. Do not use it for a production installation, and use test values only.

## Install the Alpha

You need Java 21, 64-bit.
Download alpha 9 from the [release page](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-9), and check its SHA-256 hash.
The alpha runs next to an existing openHAB, with its own folder and its own ports.

### Linux and macOS

1. Extract the archive into a new folder. On Linux:

   ```bash
   OH=~/openhab-alpha
   mkdir -p "$OH" && tar -xzf openhab-5.3.0-SNAPSHOT-secrets-alpha-9.tar.gz -C "$OH"
   ```

   On macOS:

   ```bash
   OH=~/openhab-alpha
   mkdir -p "$OH" && unzip -q openhab-5.3.0-SNAPSHOT-secrets-alpha-9.zip -d "$OH"
   ```

1. The archive also has the OpenBao add-on, which can start its own server and download about 180 MB. This page does not need it, so delete it before the first start:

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

### Windows

Follow [Alpha Setup: Windows](Secrets-Alpha-Setup-Windows#install-the-alpha) with the alpha 9 archive.
Delete the OpenBao JAR file from `addons\` before the first start.
Skip the OpenBao server, the three `org.openhab.secrets.openbao` settings, the setting `backend=cng` and the enrollment.

## Enable the Encryption

1. Open `http://localhost:8081` on the host, and create the administrator account.
1. In the step `Protect Your Passwords`, select `Encrypt My Passwords`.
1. Select `Save the Recovery Key`, enter your openHAB password, and save the key in a password manager or on paper.

The step then shows the hardware that openHAB found. You can ignore it, or [use it later](#protect-the-key-with-hardware).

If you select `Set Up Later`, openHAB asks you when you save the first password of a Thing or channel.
Settings → Secrets has the same choice under `Encrypt new passwords`.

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
The `Code` tab shows the `${ENCRYPTED:openhab/…}` value.

An encrypted value works only for its own Thing and parameter.
If you duplicate the Thing, the Main UI asks for the password again.

If openHAB cannot encrypt the password, it does not save the Thing, and the field shows `Save without encryption`.
Enable that only if you accept a password in plaintext.

## What It Protects

- **Protected:** the passwords in the REST API, in the Main UI, in exports, in a Git repository, and in a backup from the backup script of openHAB.
- **Not protected with the default setting:** a copy of the complete `userdata` folder. It has the key and the random master password that opens the key. Never put `userdata/secrets` into a Git repository.
- **Never protected:** someone with root access or with the account of openHAB can read every password. A malicious add-on can too.

## Choose What Protects the Key

A master password protects the key. In Settings → Secrets, select `Protected by`, and choose another source under `Master Password`:

| Choice                                              | Use it when                                                               |
| --------------------------------------------------- | ------------------------------------------------------------------------- |
| `Random password in the user data of openHAB`       | You want no setup. This is the default.                                   |
| `A file that I choose, for example a Docker secret` | You want the password outside `userdata`. Set `Master Password File` too. |
| `The environment variable OPENHAB_SECRETS_PASSWORD` | You start openHAB with Docker Compose or a similar tool.                  |
| `The TPM, Secure Enclave or USB token of this host` | You want a copy of `userdata` to be useless. See the next part.           |

- Your encrypted passwords stay valid after a change.
- Your own master password needs at least 12 characters: English letters, digits, spaces and the usual punctuation.
- Keep a password file outside `conf` and `userdata`, because a backup contains both folders.
- If the source fails, openHAB shows the problem on the Secrets page. It never uses another source by itself.
- To change your own password, choose the random password first. Then change the file or the variable, and choose it again.

The same settings work in `conf/services/runtime.cfg`:

```ini
org.openhab.secrets:masterPasswordSource=file
org.openhab.secrets:masterPasswordFile=/run/secrets/openhab-master-password
```

### Protect the Key With Hardware

Settings → Secrets shows under `Hardware` whether openHAB can use a TPM, a Secure Enclave or a USB security key, and what is missing.

| Hardware                      | What to do                                                                                                |
| ----------------------------- | --------------------------------------------------------------------------------------------------------- |
| Secure Enclave of a Mac       | Choose the hardware as the master password.                                                               |
| TPM of Windows 11             | Run openHAB as a [Windows service](Secrets-Alpha-Setup-Windows), and choose the hardware.                 |
| TPM of a Linux host           | Run openHAB as a systemd service, choose the hardware, and run the commands that the page shows for root. |
| YubiKey                       | [Prepare the YubiKey](Secrets-Alpha-Setup-PKCS11#yubikey-on-linux), and choose the hardware.              |
| TPM of a host, in a container | openHAB cannot use it.                                                                                    |

After the change, the Secrets page shows `An older copy can still open this key`.
If someone else can have an older copy of `userdata`, make a new key, and give your devices new passwords.

## Keep the Recovery Key

You need the recovery key on a new host and for a backup, because a backup does not contain the master password.
Anyone with this key and your configuration can read every encrypted password.

- openHAB shows it only once. Until then, it logs a warning at every start.
- The Main UI shows and accepts it only over HTTPS, or in a browser on the openHAB host. From another computer, select `Open with HTTPS` on the Secrets page. Your browser warns about the certificate, because openHAB creates it itself.
- For a container with a port mapping, always use HTTPS, because the browser is not on the same host.

On a new host, select `Restore a recovery key` in Settings → Secrets. Things with encrypted passwords then start.
If the host already has a key, type `REPLACE` to confirm. Passwords of the replaced key then do not work anymore.

If you lose the recovery key, select `Make a new key`, and type `RESET`.
Every encrypted password then becomes useless, so enter each password again at once.

## Back Up and Restore

The scripts `backup` and `restore` in `runtime/bin` know the encryption:

- **A backup leaves out the random master password.** To include it, use `--include-secrets-password`, or `-IncludeSecretsPassword` in PowerShell. Keep that backup in a safe place.
- **A restore on the same host** needs no recovery key, because it keeps the master password of the host.
- **A restore on a new host** needs the recovery key.
- **On Windows with a service account,** run the scripts in a PowerShell as administrator. After a restore on a new host, make the service account the owner of `userdata\secrets`.

## The Console

| Command                                     | Result                                                           |
| ------------------------------------------- | ---------------------------------------------------------------- |
| `openhab:secrets status`                    | Shows what protects the key, and what to do next.                |
| `openhab:secrets encrypt <UID> <parameter>` | Asks for a value, and shows an `${ENCRYPTED:}` value for a file. |
| `openhab:secrets recovery`                  | Shows the recovery key once.                                     |
| `openhab:secrets restore`                   | Asks for a recovery key, and uses it on this host.               |
| `openhab:secrets reset`                     | Makes a new key.                                                 |

For a Thing in a `.things` file, encrypt a test value. The Thing does not have to exist yet:

```text
openhab:secrets encrypt secretstest:check:file secret
```

Type `correct-horse` two times, and put the complete value into `conf/things/file.things`:

```java
Thing secretstest:check:file "File" [ secret="${ENCRYPTED:openhab/…}", expectedSha256="9dca666eb54730714630d1519264a7bf1eeaad00b8f2edc90d3ecbfad928d163" ]
```

To see that openHAB refuses a copied value, copy the line and change the UID to `secretstest:check:copy`.
The copy stays `UNINITIALIZED` with the reason `DECRYPTION_FAILED`.

## Encrypt Through REST

An administrator can also encrypt a value through REST, for example from a script.
Create an API token on the profile page of the Main UI. The first command reads the token and does not show it:

```bash
read -rs TOKEN
curl -H "Authorization: Bearer $TOKEN" http://localhost:8081/rest/secrets/status
curl -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
    -d '{"uid":"secretstest:check:rest","parameter":"secret","value":"correct-horse"}' \
    http://localhost:8081/rest/secrets/openhab/encrypt
```

The answer has the encrypted value in the field `reference`.
Use plain `http` only on the same host, because the request contains the value.

## Limits

- openHAB decrypts values only in the configuration of Things and channels, not in add-on settings, rules, persistence or transformations.
- It does not resolve `${SECRET:…}`. That needs a store such as OpenBao: see [Alpha Setup: Embedded Mode](Secrets-Alpha-Embedded-Mode).
- The Main UI does not encrypt a password that you type in the `Code` tab.
- A password that you saved before stays as it is until you enable `Encrypt when I save` for it. Older backups still contain it.

**Wanted: a tester with a Raspberry Pi.** We have no result from a Raspberry Pi or another arm64 Linux host yet. The default setting needs no extra hardware.

## Upgrade From an Older Alpha

The [release page](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-9) has the steps from alpha 8.
If you used the add-on Local Encryption, also follow [Move From Local Encryption](Secrets-Alpha-Local-Encryption).

## Remove the Alpha

Stop openHAB with `shutdown -f` in the console, and delete its folder.
On Windows, follow the "Remove the Alpha" part of [Alpha Setup: Windows](Secrets-Alpha-Setup-Windows#remove-the-alpha).

## Report a Result

Report results on the RFC [openhab/openhab-core#5990](https://github.com/openhab/openhab-core/issues/5990).
Remove secret values, tokens and the recovery key from logs first.
