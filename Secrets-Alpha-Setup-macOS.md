> **AI-drafted:** Claude wrote this page from my decisions and test results, and I reviewed it.

This page installs the Secrets API alpha on a Mac with Apple Silicon.
The platform storage backend is `secure-enclave`, which keeps a P-256 key in the Secure Enclave of the Mac.
The alpha runs next to an existing openHAB installation, with its own folder and its own user data. It moves its ports away from the defaults: HTTP 8081, HTTPS 8444, the language server 5008 and the Karaf console 8102.

**If you only want to encrypt passwords, start with [Built-In Encryption](Secrets-Alpha-Built-In-Encryption).** This page connects the alpha to an OpenBao server, and it was written for alpha 2.1.

The alpha contains unmerged code. Do not use it for a production installation, and use test values only.

## Prerequisites

- **A Mac with Apple Silicon.** The alpha was tested on an M2 Mac with macOS 27.3. Intel Macs are not supported: they have no TPM, and only those with a T2 chip have a Secure Enclave. On an Intel Mac, use `pkcs11` with a USB token, as [Alpha Setup With PKCS#11](Secrets-Alpha-Setup-PKCS11) describes.
- **Java 21.** The alpha was tested with Eclipse Temurin 21.0.13.
- **An OpenBao server with TLS**, which the Mac can reach. [Alpha Setup](Secrets-Alpha-Setup#prepare-openbao) shows how to prepare one.
- **The alpha archive** `openhab-5.3.0-SNAPSHOT-secrets-alpha-2.1.zip`, from the pre-release [Secrets API alpha 2.1](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-2.1). Check it against the `.sha256` file next to it.

## How the Key Is Kept

A Secure Enclave key in the keychain needs an entitlement that `java` does not have.
So the backend keeps an opaque handle of the key in the file `userdata/secrets/secure-enclave/key`.
Only the Secure Enclave of the same Mac can use that handle. A copy of the file on another Mac is useless.

The key has no PIN. Any process that runs as your user and can read the key file can use the key.

## Install the Alpha

The commands use the folder `~/openhab-alpha`. Another folder works too.

1. Extract the archive:

   ```bash
   OH=~/openhab-alpha
   mkdir -p "$OH" && unzip -q openhab-5.3.0-SNAPSHOT-secrets-alpha-2.1.zip -d "$OH"
   ```

   The add-ons are already in `$OH/addons`.

1. Move the Karaf console from port 8101 to 8102, and set the backend, the language server port and the add-on settings in `conf/services/runtime.cfg`.
   Replace the URL and the CA file with those of your server.
   `$ROLE_ID` is the role ID of the AppRole `openhab`.

   ```bash
   sed -i '' 's/^sshPort = 8101$/sshPort = 8102/' "$OH/userdata/etc/org.apache.karaf.shell.cfg"
   cat >> "$OH/conf/services/runtime.cfg" <<EOF

   org.openhab.lsp:port=5008
   org.openhab.secrets.platform:backend=secure-enclave
   org.openhab.secrets.openbao:url=https://bao.example.net:8200
   org.openhab.secrets.openbao:roleId=$ROLE_ID
   org.openhab.secrets.openbao:caCertificate=$(tr -d '\n' < /path/to/ca.pem)
   EOF
   ```

1. Start openHAB:

   ```bash
   OPENHAB_HTTP_PORT=8081 OPENHAB_HTTPS_PORT=8444 "$OH/start.sh"
   ```

   The first start takes a few minutes.
   The log `userdata/logs/openhab.log` shows that the backend created its key.
   Open `http://localhost:8081`, and create the administrator account.

## Enroll With OpenBao

`secure-enclave` can store values, so openHAB enrolls itself with a single-use wrapping token.
Create the token on the OpenBao side:

```bash
bao write -wrap-ttl=10m -field=wrapping_token -f auth/approle/role/openhab/secret-id
```

Within 10 minutes, give the token to openHAB in the Karaf console. The default password of the console is `habopen`.

```bash
"$OH/runtime/bin/client" -a 8102
```

```text
config:edit org.openhab.secrets.openbao
config:property-set wrappingToken <token>
config:update
```

The log then shows `openHAB is enrolled with OpenBao, and the secret_id is sealed with 'secure-enclave'`, and the token is gone from the settings.

If the log says that the token cannot be unwrapped, the token expired or somebody already used it.
If you did not use it yourself, revoke all `secret_id` values of the role, and enroll again with a new token.

Continue with the [Alpha Runbook](Secrets-Alpha-Runbook) or the [Alpha Examples](Secrets-Alpha-Examples).
The runbook tests that need `systemd-creds` do not apply on macOS.

## Remove the Alpha

Stop openHAB with `shutdown -f` in the Karaf console, or with Ctrl+D in the console of `start.sh`.
Then delete the folder:

```bash
rm -r ~/openhab-alpha
```

The key file goes with the folder, and the Secure Enclave key becomes unusable.
Destroy the `secret_id` values of the role in OpenBao, as [Alpha Setup](Secrets-Alpha-Setup#remove-the-alpha) describes.
