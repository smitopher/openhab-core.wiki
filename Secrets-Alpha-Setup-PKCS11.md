> **AI-drafted:** Claude wrote this page from my decisions and test results, and I reviewed it.

This page configures the `pkcs11` backend of the Secrets API alpha, on a host or in a Docker container.
`pkcs11` keeps an EC key on a token, such as a YubiKey, a secure element or an HSM, and reaches it through the `SunPKCS11` provider of Java.
From alpha 9, the key can protect the [built-in encryption](Secrets-Alpha-Built-In-Encryption) or OpenBao.
Use it where no other backend fits: in a container, on a Raspberry Pi without a TPM board, or on an Intel Mac.

The alpha contains unmerged code. Do not use it for a production installation, and use test values only.

**Test status.** A YubiKey 5C NFC worked with `libykcs11` on Ubuntu in WSL in alpha 6, and with the built-in encryption in the Debian and Alpine images of openhab-docker in alpha 9. openHAB ran as root in those containers. The backend of alpha 9 also worked with a key in slot `82` on Ubuntu in WSL. Slots `83` to `95` are not tested. The alpha 2 tests ran with SoftHSM2, a software token, on Linux and in Docker. A report from another token, or from a Raspberry Pi, helps.

**For a YubiKey on Linux, start with [YubiKey on Linux](#yubikey-on-linux).** The rest of this page is for other tokens and for containers.

## YubiKey on Linux

openHAB can use a YubiKey 5 with the backend `pkcs11`.
The commands are for Ubuntu and Debian, and for a service that runs as the user `openhab`.

1. Install the smart card service and the YubiKey tools, and then plug in the YubiKey:

   ```bash
   sudo apt install pcscd ykcs11 yubikey-manager
   sudo systemctl restart systemd-udevd
   ```

1. If the YubiKey is new, change its factory PIN `123456`, its factory PUK `12345678` and its management key.
   The PUK unlocks the YubiKey after three wrong PINs, so write it down.

   ```bash
   sudo ykman piv access change-pin
   sudo ykman piv access change-puk
   sudo ykman piv access change-management-key --algorithm AES256 --protect
   ```

1. Find a free slot. openHAB needs only one, for any number of secrets.
   Start with slot `9d`:

   ```bash
   sudo ykman piv keys info 9d
   sudo ykman piv info
   ```

   Slot `9d` is free if the first command answers `No key stored in slot 9D` and the second command does not list the slot.
   If slot `9d` is in use, check slot `82` in the same way, and then `83` to `95`.

   **Use only a free slot.** The next step replaces a key that is already in the slot, and nothing can bring the old key back. openHAB does not check this, because it never writes to the YubiKey.
1. Create a key and its certificate in the free slot.
   If you use another slot than `9d`, replace `9d` in both `ykman` commands.
   With this touch policy, openHAB can start when nobody is there.

   ```bash
   sudo ykman piv keys generate --algorithm ECCP256 --pin-policy ONCE --touch-policy NEVER 9d /root/openhab.pem
   sudo ykman piv certificates generate --subject "CN=openHAB" --valid-days 3650 9d /root/openhab.pem
   sudo rm /root/openhab.pem
   ```

   Keep this key for openHAB only. If another program replaces or deletes it, openHAB cannot open the values that it protected. The built-in encryption then needs its recovery key.

1. Allow openHAB to use the smart card service.
   Without this rule, only a person who is logged in at the host can use it.
   Save the rule as `/etc/polkit-1/rules.d/50-openhab-pcscd.rules`:

   ```javascript
   polkit.addRule(function(action, subject) {
       if ((action.id == "org.debian.pcsc-lite.access_pcsc" || action.id == "org.debian.pcsc-lite.access_card")
               && subject.user == "openhab") {
           return polkit.Result.YES;
       }
   });
   ```

1. Give openHAB the PIN, because it logs in to the YubiKey at every start.
   This command asks for the PIN and does not show it:

   ```bash
   read -rsp "PIN: " PIN && printf %s "$PIN" | sudo sh -c 'umask 077; cat > /etc/openhab-yubikey.pin'; unset PIN
   sudo chown openhab:openhab /etc/openhab-yubikey.pin
   ```

   On a host with a TPM, openHAB refuses a PIN file.
   Seal the PIN with the TPM there, as the description of the setting `PKCS#11 PIN Credential` explains.
1. Open Settings → Secrets → Hardware settings in the Main UI, and enter these values:

   | Setting           | Value                                    |
   |-------------------|------------------------------------------|
   | Backend           | `PKCS#11 token (YubiKey PIV, HSM)`       |
   | PKCS#11 Library   | `/usr/lib/x86_64-linux-gnu/libykcs11.so` |
   | PKCS#11 Key Alias | `X.509 Certificate for Key Management`   |
   | PKCS#11 PIN File  | `/etc/openhab-yubikey.pin`               |

   The key alias depends on the slot:

   | Slot         | PKCS#11 Key Alias                                                               |
   |--------------|---------------------------------------------------------------------------------|
   | `9d`         | `X.509 Certificate for Key Management`                                          |
   | `82`         | `X.509 Certificate for Retired Key 1`                                           |
   | `83` to `95` | `X.509 Certificate for Retired Key 2` to `X.509 Certificate for Retired Key 20` |

   On a Raspberry Pi with a 64-bit system, the library is in `/usr/lib/aarch64-linux-gnu`.

1. For the built-in encryption, open Settings → Secrets → `Protected by`, and choose the hardware as the `Master Password`.

The Secrets page then shows the YubiKey as `Ready`.
If it does not, the page and the log of openHAB name the cause.
Each start with a wrong PIN uses one of the three attempts, so correct the PIN before you restart openHAB.

Things that run stay online when you remove the YubiKey.
After you plug it in again, restart openHAB or save the settings again.

## Prerequisites

- **A token with an EC P-256 key** that has the `CKA_DERIVE` attribute, which allows ECDH. See [Create the Key](#create-the-key).
- **The PKCS#11 library of the token**, for example `libykcs11.so` for a YubiKey, or `opensc-pkcs11.so` from OpenSC for another token. OpenSC of Debian 13 did not work with a YubiKey.
- **The PIN of the token in a file** that only the openHAB user can read. On a Linux host with a TPM and systemd, seal the PIN with `systemd-creds` instead, as [The PIN on a Host With a TPM](#the-pin-on-a-host-with-a-tpm) describes.
- **Only for OpenBao in external mode:** an OpenBao server with TLS, as [Alpha Setup](Secrets-Alpha-Setup#prepare-openbao) describes.

## Create the Key

The backend needs an EC P-256 key with `CKA_DERIVE`.
A key without it seals values that it cannot open, so the backend seals and opens a test value at every start and refuses such a key.

`keytool -genkeypair` makes a key without `CKA_DERIVE`.
To make a key that works, give `keytool` a `SunPKCS11` configuration with the attribute:

```text
name = Token
library = /path/to/the/pkcs11/library.so
slotListIndex = 0
attributes(generate, CKO_PRIVATE_KEY, CKK_EC) = {
  CKA_DERIVE = true
}
```

```bash
keytool -genkeypair -alias openhab -keyalg EC -groupname secp256r1 -dname CN=openhab -validity 3650 \
  -keystore NONE -storetype PKCS11 -addprovider SunPKCS11 -providerArg token.cfg -storepass:file pin.txt
```

Some tokens create keys only with their own tools. Check that the key has `CKA_DERIVE`, for example with `pkcs11-tool --list-objects`.

## Settings

Add the backend settings to `conf/services/runtime.cfg`:

```text
org.openhab.secrets.platform:backend=pkcs11
org.openhab.secrets.platform:pkcs11Library=/path/to/the/pkcs11/library.so
org.openhab.secrets.platform:pkcs11KeyAlias=openhab
org.openhab.secrets.platform:pkcs11PinFile=/path/to/pin
```

The backend refuses a PIN file that every user can read or change.
It allows read access for the group of the file.
It logs in once at each start, and never retries a refused PIN, because each failed login uses one PIN attempt.

## Enroll With OpenBao

`pkcs11` can store values, so openHAB enrolls itself with a single-use wrapping token, as [Alpha Setup on Windows](Secrets-Alpha-Setup-Windows#enroll-with-openbao) describes.
The log then shows `openHAB is enrolled with OpenBao, and the secret_id is sealed with 'pkcs11'`.

## The PIN on a Host With a TPM

On a Linux host with a TPM and systemd, the backend refuses a PIN file.
Seal the PIN as a `systemd-creds` credential, the same way as the `secret_id` in [Alpha Setup](Secrets-Alpha-Setup#seal-the-secret_id-with-the-tpm), and name the credential in the setting `pkcs11PinCredential` instead of `pkcs11PinFile`.

## Docker

Alpha 9 has no published image. The newest alpha image is still alpha 2.1, which has no built-in encryption: `ghcr.io/smitopher/secrets-alpha:2.1`. It is an unofficial test build of unmerged code, based on the openhab-docker image for Debian.
It runs openHAB as the user and group 9001, like the official image.
It contains the OpenBao add-on and the test binding, and Docker copies them into the `addons` volume at the first start. Do not mount a host folder on `/openhab/addons`, because that hides them.
The image is built for x86-64 only.

- **The PKCS#11 library.** The image contains OpenSC and the YubiKey library `libykcs11`. For another token, build an image on top of it.
- **The token.** A USB token needs the PC/SC service of the host. Mount its socket with `-v /run/pcscd:/run/pcscd`. If the host uses polkit for `pcscd`, it refuses the user 9001 of the container until you add a rule for that user on the host. We did not test such a rule. Without a reachable token, `libykcs11` fails with `CKR_DEVICE_ERROR`, and openHAB logs `Cannot load the PKCS#11 library`.
- **The PIN file** comes in as a secret. Its mode decides whether the backend accepts it:
  - **Docker Compose** mounts a file secret from the host and keeps the owner and the mode of the host file. Give the host file the owner 9001 and mode 0400, or the group 9001 and mode 0440.
  - **Docker Swarm** gives a secret the mode 0444 by default, which the backend refuses. Set `mode: 0440` and `gid: "9001"` on the secret.
  - **Kubernetes** gives a secret the mode 0644 by default. Set `defaultMode: 0440` on the volume and `fsGroup: 9001` in the security context of the pod.
- **SoftHSM2** keeps its token in a directory. Give that directory to the user 9001. Otherwise the library fails with `CKR_GENERAL_ERROR`, and openHAB logs `Cannot load the PKCS#11 library`.

A Compose example for a YubiKey on the host:

```yaml
services:
  openhab:
    image: ghcr.io/smitopher/secrets-alpha:2.1
    ports:
      - "127.0.0.1:8081:8080"
    volumes:
      - ./conf:/openhab/conf
      - ./userdata:/openhab/userdata
      - addons:/openhab/addons
      - /run/pcscd:/run/pcscd
    secrets:
      - pkcs11-pin
volumes:
  addons:
secrets:
  pkcs11-pin:
    file: ./pin
```

With this file, `pkcs11PinFile` is `/run/secrets/pkcs11-pin`.

## SoftHSM2

SoftHSM2 is a software token. It can stand in for a token in a test, but it is not supported, because its keys and its PIN are files on disk.
Anyone who copies both can open every sealed value.
[RFC: Platform support](https://github.com/openhab/openhab-core/issues/5990) describes the limits.
