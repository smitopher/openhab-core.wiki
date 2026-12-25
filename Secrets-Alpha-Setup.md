> **AI-drafted:** Claude wrote this page from my decisions and test results, and I reviewed it.

This page installs the Secrets API alpha on a Linux host with a TPM.
Other platforms have their own pages: [Windows](Secrets-Alpha-Setup-Windows), [macOS](Secrets-Alpha-Setup-macOS), and [PKCS#11 tokens and Docker](Secrets-Alpha-Setup-PKCS11).
The alpha runs next to an existing openHAB installation, with its own directory and its own user data. It moves its ports away from the defaults: HTTP 8081, HTTPS 8444, the language server 5008 and the Karaf console 8102.

**If you only want to encrypt passwords, start with [Built-In Encryption](Secrets-Alpha-Built-In-Encryption).** This page connects the alpha to an OpenBao server, and it was written for alpha 2.1.

The alpha contains unmerged code. Do not use it for a production installation, and use test values only.

**Docker and Kubernetes:** see [PKCS#11 tokens and Docker](Secrets-Alpha-Setup-PKCS11#docker) for the alpha image.

## Prerequisites

### Hardware

- **A TPM 2.0.** A firmware TPM (AMD fTPM or Intel PTT) works. Enable it in the firmware settings if it is off.
- **Without a TPM:** use a VM with a virtual TPM. The alpha passed its tests in a Hyper-V VM on Windows 11 Pro. See [A VM With a Virtual TPM](#a-vm-with-a-virtual-tpm).
- **Tested hardware:** the alpha passed its tests with an Intel firmware TPM (PTT), next to a production openHAB on the same host.
- **WSL 2 does not work.** It gets no TPM device, even when Windows has one.

### Software

- **Linux with systemd 252 or later.** Ubuntu 24.04 has systemd 255. Ubuntu 22.04 has systemd 249, which is too old. The alpha was tested on Ubuntu 26.04.1 with systemd 259.
- **The TPM2 libraries and Java 21.** On Ubuntu:

  ```bash
  sudo apt install tpm2-tools openjdk-21-jre-headless
  ```

  `tpm2-tools` brings the `libtss2` libraries that systemd loads. Their package names change between releases, so install them through `tpm2-tools`.

- **A working TPM.** Run `systemd-analyze has-tpm2`. Before systemd 258, the command is `systemd-creds has-tpm2`. Each line of the output must start with `+`. If the driver line starts with `-`, the kernel has no TPM device.
- **An OpenBao server with TLS,** and the `bao` CLI on the host. [Prepare OpenBao](#prepare-openbao) shows a dev server for a test.
- **The alpha archive** `openhab-5.3.0-SNAPSHOT-secrets-alpha-2.1.tar.gz`. Download it from the pre-release [Secrets API alpha 2.1](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-2.1), and check it against the `.sha256` file next to it. [Secrets API for Maintainers](Secrets-API-for-Maintainers#how-the-alpha-was-built) describes how to build it yourself.

## Prepare OpenBao

The alpha connects to an OpenBao server that you run. [Why OpenBao](Secrets-Why-OpenBao) explains why.

### Install OpenBao

Download the package for your architecture from the [OpenBao releases](https://github.com/openbao/openbao/releases), and check it against the checksum file of the release.
The alpha was tested with OpenBao 2.7.4.
The [installation guide](https://openbao.org/docs/install/) describes the other ways.

### A Dev Server for a Test

A [dev server](https://openbao.org/docs/concepts/dev-server/) keeps everything in memory and starts unsealed.
A restart loses all secrets, keys and roles.
Use it only for a test.

Start one with TLS on the loopback address, as a transient systemd unit:

```bash
sudo install -d -m 0700 /var/lib/bao-dev
openssl rand -hex 16 | sudo tee /root/bao-root > /dev/null
sudo chmod 0600 /root/bao-root
sudo systemd-run --unit=bao-dev -p StandardOutput=append:/var/lib/bao-dev/server.log -p StandardError=append:/var/lib/bao-dev/server.log sh -c 'export BAO_DEV_ROOT_TOKEN_ID=$$(cat /root/bao-root); exec bao server -dev -dev-tls -dev-tls-cert-dir=/var/lib/bao-dev -dev-listen-address=127.0.0.1:8200'
sudo install -m 0644 /var/lib/bao-dev/vault-ca.pem /etc/bao-dev-ca.pem
```

The file `/root/bao-root` holds the root token of the dev server in plaintext. That is acceptable only for a throwaway test server.
systemd reads `$$` as one `$`, so the shell in the unit reads the token from the file.
The token goes into the environment of the server, not its command line, because every local user can read the command line of a process.
The server prints its root token and unseal key, so its output goes to `/var/lib/bao-dev/server.log`, which only root can read, and not to the system journal.

Set the environment for the administrator commands:

```bash
export BAO_ADDR=https://127.0.0.1:8200
export BAO_CACERT=/etc/bao-dev-ca.pem
export BAO_TOKEN=$(sudo cat /root/bao-root)
```

### Configure OpenBao for openHAB

Run the commands of the section "Configure OpenBao" in the add-on README, which is `addons/README-openbao.md` in the archive.
They enable KV version 2 and Transit, create the Transit key `openhab` with `derived=true`, and create the policy `openhab` and the AppRole `openhab`.
A dev server already has KV version 2 at `secret/`, so leave out the first command there.

Write the role ID to a variable, and write a test secret:

```bash
ROLE_ID=$(bao read -field=role_id auth/approle/role/openhab/role-id)
bao kv put -mount=secret openhab/test/router password=correct-horse
```

## Install the Alpha

1. Create the user and the directory:

   ```bash
   sudo useradd --system --home-dir /opt/openhab-test --shell /usr/sbin/nologin openhab-test
   sudo install -d -o openhab-test -g openhab-test /opt/openhab-test
   ```

1. Extract the archive:

   ```bash
   sudo -u openhab-test tar -xzf openhab-5.3.0-SNAPSHOT-secrets-alpha-2.1.tar.gz -C /opt/openhab-test
   ```

1. Set the platform storage backend and the add-on settings in `conf/services/runtime.cfg`.
   Replace the URL with the address of your server.
   For the dev server, the URL is `https://127.0.0.1:8200`, and the CA is `/etc/bao-dev-ca.pem`.
   Leave out `caCertificate` if the Java trust store already trusts the server certificate.
   The file does not end with a line break, so the block starts with an empty line.
   The first line moves the language server of the alpha from port 5007 to 5008.

   ```bash
   sudo -u openhab-test tee -a /opt/openhab-test/conf/services/runtime.cfg <<EOF

   org.openhab.lsp:port=5008
   org.openhab.secrets.platform:backend=systemd-creds
   org.openhab.secrets.openbao:url=https://bao.example.net:8200
   org.openhab.secrets.openbao:roleId=$ROLE_ID
   org.openhab.secrets.openbao:caCertificate=$(tr -d '\n' < /path/to/ca.pem)
   EOF
   ```

1. Move the Karaf console of the alpha from port 8101 to 8102, so that it does not clash with an existing installation:

   ```bash
   sudo -u openhab-test sed -i 's/^sshPort = 8101$/sshPort = 8102/' /opt/openhab-test/userdata/etc/org.apache.karaf.shell.cfg
   ```

## Seal the `secret_id` With the TPM

The `systemd-creds` backend is read-only, so root seals the `secret_id` of the AppRole:

```bash
sudo install -d -m 0755 /etc/credstore.openhab
bao write -field=secret_id -f auth/approle/role/openhab/secret-id \
  | sudo systemd-creds encrypt --with-key=tpm2 --name=org.openhab.secrets.openbao - /etc/credstore.openhab/org.openhab.secrets.openbao
sudo chmod 0644 /etc/credstore.openhab/org.openhab.secrets.openbao
```

- The openHAB user must be able to read the encrypted copy, because the backend reads its header to check that only the TPM seals it.
- Only the TPM of this host can decrypt the file.
- `--with-key=tpm2` is required. The backend refuses a credential that the host key also protects.
- The [systemd-creds manual](https://www.freedesktop.org/software/systemd/man/latest/systemd-creds.html) and [systemd credentials](https://systemd.io/CREDENTIALS/) describe the commands.

## Create the Service

The backend reads the credential from `$CREDENTIALS_DIRECTORY`, so openHAB must run as a systemd service:

```bash
sudo tee /etc/systemd/system/openhab-test.service <<'EOF'
[Unit]
Description=openHAB test release (Secrets API)
After=network-online.target
Wants=network-online.target

[Service]
User=openhab-test
Group=openhab-test
WorkingDirectory=/opt/openhab-test
Environment=OPENHAB_HTTP_PORT=8081
Environment=OPENHAB_HTTPS_PORT=8444
LoadCredentialEncrypted=org.openhab.secrets.openbao:/etc/credstore.openhab/org.openhab.secrets.openbao
ExecStart=/opt/openhab-test/start.sh server
SuccessExitStatus=0 143
TimeoutStopSec=120

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
sudo systemctl start openhab-test
```

The first start takes a few minutes.
Open `http://<host>:8081`, and create the administrator account.

## Check the Installation

- **Backend:** Settings → System Services → Secrets Platform Storage shows `systemd-creds`. The log has no warning that the backend is not available.
- **Add-ons:** Settings → Add-on Store shows "OpenBao Secrets" and "Secrets Test Binding" as installed.
- **Log:** `sudo tail -F /opt/openhab-test/userdata/logs/openhab.log`

Continue with the [Alpha Runbook](Secrets-Alpha-Runbook) or the [Alpha Examples](Secrets-Alpha-Examples).

## Remove the Alpha

```bash
sudo systemctl disable --now openhab-test
sudo rm /etc/systemd/system/openhab-test.service
sudo systemctl daemon-reload
sudo rm -r /opt/openhab-test /etc/credstore.openhab/org.openhab.secrets.openbao
sudo userdel openhab-test
```

Destroy the `secret_id` values of the role in OpenBao:

```bash
bao list auth/approle/role/openhab/secret-id
bao write auth/approle/role/openhab/secret-id-accessor/destroy secret_id_accessor=<accessor>
```

Stop a dev server with `sudo systemctl stop bao-dev`, and delete `/root/bao-root`.

## A VM With a Virtual TPM

On Windows 11 Pro, Hyper-V gives a VM a virtual TPM. The alpha used this setup:

- **Hyper-V:** enable the feature `Microsoft-Hyper-V-All`, and restart Windows.
- **VM:** generation 2, 2 virtual CPUs, 4 GB of memory and a 20 GB disk, on the Default Switch.
- **Secure Boot:** on, with the template `MicrosoftUEFICertificateAuthority`, which Linux needs.
- **TPM:** run these commands in an administrator PowerShell before the first start:

  ```powershell
  Set-VMKeyProtector -VMName <name> -NewLocalKeyProtector
  Enable-VMTPM -VMName <name>
  ```

- **Linux:** the Ubuntu 26.04 cloud image, with a cloud-init seed for the user and the SSH key.

Inside the VM, `systemd-analyze has-tpm2` must show `+` on every line.
