> **AI-drafted:** Claude wrote this page from my decisions and test results, and I reviewed it.

This page is the quickest way to try the Secrets API alpha.
Local encryption, new in alpha 5, encrypts the passwords in the configuration of Things and channels, so that you can share the configuration or keep it in Git.
It needs no server and no account.

The alpha contains unmerged code. Do not use it for a production installation, and use test values only.

## What You Need

- **Java 21**, 64-bit.
- **A place for the key.** openHAB finds the hardware in the first three rows by itself:

  | Host                             | Backend          | Before the first value                           |
  | -------------------------------- | ---------------- | ------------------------------------------------ |
  | macOS on Apple Silicon           | `secure-enclave` | Nothing                                          |
  | Windows 11 with a TPM 2.0        | `cng`            | Nothing                                          |
  | Linux with a TPM 2.0 and systemd | `systemd-creds`  | [Root creates the key](#linux-with-a-tpm)        |
  | A host without such hardware     | `software`       | [Accept that it is NOT SECURE](#no-hardware)     |

  A USB token with `pkcs11` should also work, but it is not tested with local encryption.

## Install the Alpha

Download alpha 5.1 from the [release page](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-5.1), and check its SHA-256 hash.
The alpha runs next to an existing openHAB, with its own folder and its own ports.

### macOS, or Linux Without a TPM

1. Extract the archive into a new folder. On macOS:

   ```bash
   OH=~/openhab-alpha
   mkdir -p "$OH" && unzip -q openhab-5.3.0-SNAPSHOT-secrets-alpha-5.1.zip -d "$OH"
   ```

   On Linux:

   ```bash
   OH=~/openhab-alpha
   mkdir -p "$OH" && tar -xzf openhab-5.3.0-SNAPSHOT-secrets-alpha-5.1.tar.gz -C "$OH"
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

1. On a host without hardware, add the two lines from [No Hardware](#no-hardware).
1. Start openHAB:

   ```bash
   OPENHAB_HTTP_PORT=8081 OPENHAB_HTTPS_PORT=8444 "$OH/start.sh"
   ```

   The first start takes a few minutes. The console opens in the same terminal.

### Windows

Follow [Alpha Setup: Windows](Secrets-Alpha-Setup-Windows#install-the-alpha) with the alpha 5.1 archive.
To use only local encryption, delete the OpenBao JAR file from `addons\` before the first start.
Skip the OpenBao server, the three `org.openhab.secrets.openbao` settings and the enrollment.

### Linux With a TPM

Follow [Alpha Setup: Linux with a TPM](Secrets-Alpha-Setup#install-the-alpha) with the alpha 5.1 archive, and skip the OpenBao parts.
Without its own key, the OpenBao add-on starts no server, so you can leave it in `addons/` or delete it.
The backend `systemd-creds` is read-only for openHAB, so root creates the key once, before the first start:

```shell
sudo mkdir -p /etc/credstore.openhab
head -c 32 /dev/urandom | sudo systemd-creds encrypt --with-key=tpm2 \
    --name=org.openhab.secrets.local - /etc/credstore.openhab/org.openhab.secrets.local
```

In the service file, use this line in place of the `LoadCredentialEncrypted` line for OpenBao:

```ini
LoadCredentialEncrypted=org.openhab.secrets.local:/etc/credstore.openhab/org.openhab.secrets.local
```

## Encrypt a Value

1. Open the [console](https://www.openhab.org/docs/administration/console.html). On Windows and with a Linux service, connect to port 8102.
1. Check the backend:

   ```text
   openhab:local status
   ```

1. Encrypt a test value for a Thing of the test binding. The Thing does not have to exist yet:

   ```text
   openhab:local encrypt secretstest:check:local secret
   ```

   Type `correct-horse` two times. The console shows only `*`, and then the encrypted value.

1. Put the complete `${ENCRYPTED:local/…}` value into `conf/things/local.things`. The hash is the SHA-256 of `correct-horse`:

   ```java
   Thing secretstest:check:local "Local" [ secret="${ENCRYPTED:local/…}", expectedSha256="9dca666eb54730714630d1519264a7bf1eeaad00b8f2edc90d3ecbfad928d163" ]
   ```

The Thing goes `ONLINE` when openHAB decrypts the value correctly.

To see that a value works only for its own Thing, copy the line and change the UID to `secretstest:check:copy`.
The copy stays `UNINITIALIZED` with the reason `DECRYPTION_FAILED`.

## Keep the Recovery Key

The key exists only on this host. To use the encrypted values on a new host, you need the recovery key:

```text
openhab:local recovery
```

The command shows it only once. Write it down and keep it offline, because anyone with the recovery key and your configuration can read every encrypted value.

On a new host, run `openhab:local restore` and type the recovery key. Things with encrypted values then start.
With `systemd-creds`, root seals the recovery key instead. `addons/README-local.md` in the archive has the command.

## Make a New Key

If you lose the recovery key, make a new key and type `RESET` when the command asks:

```text
openhab:local reset
```

Every existing `${ENCRYPTED:local/…}` value then becomes useless, so encrypt each value again at once.
A running Thing stays online with its old value, but it fails at its next start.
With `systemd-creds`, root runs the `systemd-creds` command again and restarts openHAB instead.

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

## No Hardware

A host without a TPM or a Secure Enclave, such as a Raspberry Pi, can use the backend `software`.
**It is NOT SECURE.** The key is a file in `userdata/secrets`, so anyone with a copy of `userdata`, a backup included, can read every secret.
It protects only a configuration that you share without `userdata`.
openHAB uses it only with these two lines in `conf/services/runtime.cfg`:

```ini
org.openhab.secrets.platform:backend=software
org.openhab.secrets.platform:softwareConfirmation=INSECURE
```

**Wanted: a tester with a Raspberry Pi.** We have no result from a Raspberry Pi or another arm64 Linux host yet.

## Limits

- openHAB decrypts values only in the configuration of Things and channels, not in add-on settings, rules, persistence or transformations.
- The add-on does not resolve `${SECRET:…}`. That needs a store such as OpenBao: see [Alpha Setup: Embedded Mode](Secrets-Alpha-Embedded-Mode). Both add-ons work together.
- The Main UI has no page to encrypt a value yet.
- Never put `userdata/secrets` into a Git repository.

## Upgrade From Alpha 4

The [release page](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-5) lists the files to replace.
If you use OpenBao, keep its JAR file in `addons/`.

## Remove the Alpha

Stop openHAB with `shutdown -f` in the console, and delete its folder.
On Windows and Linux with a TPM, follow the "Remove the Alpha" part of the platform page.
With `systemd-creds`, also delete `/etc/credstore.openhab/org.openhab.secrets.local`.

## Report a Result

Report results on the RFC [openhab/openhab-core#5990](https://github.com/openhab/openhab-core/issues/5990).
Remove secret values, tokens and the recovery key from logs first.
