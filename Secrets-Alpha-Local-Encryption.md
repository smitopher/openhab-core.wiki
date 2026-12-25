> **AI-drafted:** Claude wrote this page from my decisions and test results, and I reviewed it.

The add-on Local Encryption was part of alpha 5 to alpha 8. From alpha 9, openHAB has [built-in encryption](Secrets-Alpha-Built-In-Encryption), and the add-on is retired.

## Move From Local Encryption

openHAB does not take the key of the add-on by itself. Your recovery key moves it, so your encrypted passwords stay valid.

1. **In the old alpha,** open Settings → Secrets, and select `Show the recovery key once`. If you already saved the recovery key, use that one.
1. Upgrade as the [release page](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-9) describes, and delete `org.openhab.secrets.local-5.3.0-SNAPSHOT.jar` from `addons`.
1. Open Settings → Secrets over HTTPS or on the openHAB host. Under the built-in encryption, select `Restore a recovery key`, and enter the key.
1. In each encrypted value, change `${ENCRYPTED:local/` to `${ENCRYPTED:openhab/`. The `Code` tab of a Thing shows the value. Change nothing else in it.
1. In Settings → Secrets, open `Settings`, and change `Default Encryption Provider` to `openhab`. The setup of the old alpha stored `local` there, and openHAB does not change it by itself.

The Things go `ONLINE` after step 4. We tested these steps on a Mac with a real alpha 8.

Without the recovery key, enter the passwords again.

On Linux with a TPM, the old key is still in `/etc/credstore.openhab/org.openhab.secrets.local`, and the service still loads it.
After the move, delete the file `/etc/systemd/system/<service>.service.d/secrets-local.conf` first, and then run `sudo systemctl daemon-reload`.
If no other openHAB on the host uses the old add-on, delete the key too.
