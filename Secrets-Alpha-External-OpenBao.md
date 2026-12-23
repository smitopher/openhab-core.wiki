> **AI-drafted:** Claude wrote this page from my decisions and test results, and I reviewed it.

This page connects the alpha to an OpenBao server that you manage outside openHAB.
From alpha 8, the setup in the Main UI does this.

**If you have no OpenBao server, you do not need this page.** In [Embedded Mode](Secrets-Alpha-Embedded-Mode), openHAB runs its own server.

The alpha contains unmerged code. Do not use it for a production installation, and use test values only.

## Who Does What

| Task                                                        | Who           |
| ----------------------------------------------------------- | ------------- |
| Install, update, unseal and back up the server              | You           |
| Create the engines, the policy and the AppRole for openHAB  | You           |
| Log in, and encrypt and read the values of openHAB          | openHAB       |
| Protect the login on the openHAB host                       | The hardware  |

openHAB has no recovery key for your server, because you are responsible for its keys.

## Before You Start

**Your secrets do not move.** If openHAB already uses another OpenBao server, the stored secrets and the encrypted passwords stay there.
They do not work with the new server until you enter them again.

You need:

- **An installation of the alpha.** Follow [Alpha Setup: Embedded Mode](Secrets-Alpha-Embedded-Mode#install-the-alpha), or upgrade an older alpha.
- **An OpenBao server that the openHAB host can reach over HTTPS.** For a test, [start a dev server](Secrets-Alpha-Setup#a-dev-server-for-a-test).
- **The engines, the policy and the AppRole.** Run the commands of the section "Configure OpenBao" in `addons/README-openbao.md` on your server.

## Connect openHAB

1. Read the Role ID as an OpenBao administrator:

   ```shell
   bao read -field=role_id auth/approle/role/openhab/role-id
   ```

1. Open the Main UI over HTTPS, or in a browser on the openHAB host. Over HTTP from another computer, others on your network could read the token.
1. Open Settings → Secrets, and select `Set up OpenBao`. After an earlier setup, the button is `Run the setup of OpenBao again`.
1. Select `Next`, then `On my own server`, and then `Next`.
1. Enter the address, for example `https://openbao.example.org:8200`, and the Role ID.
1. If a private CA signed the certificate of your server, paste the CA certificate.
1. Give openHAB its login. The way depends on the host, as the next two parts describe.

### Windows, macOS, a USB Token or the Software Key

openHAB can store its login here, so you give it a token that works only once.

1. Create a wrapping token on your server:

   ```shell
   bao write -wrap-ttl=10m -field=wrapping_token -f auth/approle/role/openhab/secret-id
   ```

1. Enter it as the `Wrapping token`, and select `Connect`.

openHAB exchanges the token for the `secret_id`, stores that with its platform backend, and removes the token from the settings.

### Linux With a TPM

Only root can store the login here, so the form has no field for a token.

1. Select `Connect`. The wizard shows a command with the name of your openHAB service.
1. Create a `secret_id` on your server:

   ```shell
   bao write -field=secret_id -f auth/approle/role/openhab/secret-id
   ```

1. Run the command from the wizard in a terminal on the openHAB host, and enter the `secret_id` when it asks. The command restarts openHAB.
1. Select `Check again` in the wizard.

### The Result

openHAB logs in and encrypts a test value on your server. Then the wizard shows `OpenBao is ready`.

## If It Does Not Work

- **openHAB returns to the earlier server.** If the new server does not work and the earlier one did, the wizard shows the reason and restores the earlier settings.
- **`OpenBao did not accept the wrapping token`.** A token works once and for a short time. If you did not use the token and it did not expire, it is possible that somebody else used it. Then destroy the `secret_id`, as [Remove the Alpha](Secrets-Alpha-Setup#remove-the-alpha) shows, and create a new token.
- **A refused login.** OpenBao locks a role for 15 minutes after five refused logins. So openHAB waits 20 minutes before it tries the same login again. To try at once, run the setup again with a new token. On Linux with a TPM, run the command again with a new `secret_id`.
- **A server that does not answer.** openHAB tests the connection again while Settings → Secrets asks for the state.

## Return to the Server of openHAB

1. Open Settings → Secrets, and select `Run the setup of OpenBao again`.
1. Select `Next`, then `On this openHAB host`, and then `Set up`.

If openHAB ran its own server before, that server starts again with its old key, and its secrets and encrypted passwords work again.
Values from your own server do not work until you connect to it again.

On Linux with a TPM, also delete the login of the external server. Use the name of your openHAB service instead of `openhab-test`:

```bash
sudo rm /etc/systemd/system/openhab-test.service.d/secrets-openbao-login.conf
sudo systemctl daemon-reload
sudo systemctl restart openhab-test
sudo rm /etc/credstore.openhab/org.openhab.secrets.openbao
```

All openHAB services on a host share the last file. Keep it if another one uses it.

## Report a Result

Report results on the RFC [openhab/openhab-core#5990](https://github.com/openhab/openhab-core/issues/5990).
Remove secret values, tokens and the `secret_id` from logs first.
