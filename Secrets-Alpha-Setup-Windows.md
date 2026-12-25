> **AI-drafted:** Claude wrote this page from my decisions and test results, and I reviewed it.

This page installs the Secrets API alpha on Windows 11 with a TPM 2.0.
The platform storage backend is `cng`, which keeps an ECDH key in the TPM through the Microsoft Platform Crypto Provider.
The alpha runs next to an existing openHAB installation, with its own folder and its own user data. It moves its ports away from the defaults: HTTP 8081, HTTPS 8444, the language server 5008 and the Karaf console 8102.

**If you only want to encrypt passwords, start with [Built-In Encryption](Secrets-Alpha-Built-In-Encryption).** This page connects the alpha to an OpenBao server, and it was written for alpha 2.1.

The alpha contains unmerged code. Do not use it for a production installation, and use test values only.

## Prerequisites

- **Windows 11 with a TPM 2.0.** In an administrator PowerShell, `Get-Tpm` must show `TpmPresent : True` and `TpmReady : True`, and `(Get-CimInstance -Namespace root\cimv2\security\microsofttpm -ClassName Win32_Tpm).SpecVersion` must start with `2.0`. The backend refuses a TPM 1.2. Earlier Windows versions and Windows Server are not tested.
- **Java 21.** The alpha was tested with Eclipse Temurin 21.0.13.
- **An administrator PowerShell** for the service commands.
- **An OpenBao server with TLS**, which the Windows host can reach. [Alpha Setup](Secrets-Alpha-Setup#prepare-openbao) shows how to prepare one. The dev server there runs on Linux. The test used one in Docker on the same host.
- **The alpha archive** `openhab-5.3.0-SNAPSHOT-secrets-alpha-2.1.zip`, from the pre-release [Secrets API alpha 2.1](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-2.1). Check it against the `.sha256` file next to it.

## Why openHAB Runs as a Service

The TPM key of `cng` belongs to the Windows account that runs openHAB.
Only that account can use the key, and only that account can read the folder of the sealed values, `userdata\secrets\platform`.
So openHAB runs as a Windows service with the virtual account `NT SERVICE\openHAB`.
LocalSystem also works, but every service that runs as LocalSystem can then use the key.

If a secrets add-on runs while openHAB runs as another account, openHAB creates a key for that account.
The automatic detection of the backend, from alpha 4, does this too.
So the add-ons stay out of the first start, and step 6 below puts them back.

## Install the Alpha

The commands use the folder `C:\opt\openhab-alpha`. Another folder works too.

1. Extract the archive, and copy the add-ons into place:

   ```powershell
   $OH = 'C:\opt\openhab-alpha'
   Expand-Archive -Path openhab-5.3.0-SNAPSHOT-secrets-alpha-2.1.zip -DestinationPath $OH
   ```

   The add-ons are already in `$OH\addons`.

1. Move the Karaf console from port 8101 to 8102, and set the language server port and the add-on settings in `conf\services\runtime.cfg`.
   Replace the URL and the CA file with those of your server.
   `$ROLE_ID` is the role ID of the AppRole `openhab`.

   ```powershell
   $shell = "$OH\userdata\etc\org.apache.karaf.shell.cfg"
   (Get-Content $shell) -replace '^sshPort = 8101$', 'sshPort = 8102' | Set-Content $shell
   $ca = (Get-Content C:\path\to\ca.pem) -join ''
   Add-Content "$OH\conf\services\runtime.cfg" @"

   org.openhab.lsp:port=5008
   org.openhab.secrets.openbao:url=https://bao.example.net:8200
   org.openhab.secrets.openbao:roleId=$ROLE_ID
   org.openhab.secrets.openbao:caCertificate=$ca
   "@
   ```

1. Start openHAB once in a console, to install the Windows service wrapper of Karaf. The first two lines keep the add-ons out of this start:

   ```powershell
   Rename-Item "$OH\addons" addons-later
   New-Item -ItemType Directory "$OH\addons" | Out-Null
   $env:OPENHAB_HTTP_PORT = '8081'
   $env:OPENHAB_HTTPS_PORT = '8444'
   & "$OH\start.bat"
   ```

   When the console prompt shows, run these commands in it:

   ```text
   feature:install wrapper
   wrapper:install -n openHAB -d openHAB -D "openHAB Secrets alpha" -s DEMAND_START
   shutdown -f
   ```

   The service starts only on demand, so it does not start with Windows.

1. The wrapper expects the layout of a plain Karaf, so edit `userdata\etc\openHAB-wrapper.conf`:

   - Change the first two classpath lines to `%KARAF_HOME%`, because openHAB keeps the Karaf libraries in `runtime\lib`:

     ```text
     wrapper.java.classpath.1=%KARAF_HOME%/lib/boot/*.jar
     wrapper.java.classpath.2=%KARAF_HOME%/lib/jdk9plus/*.jar
     ```

   - After the line `set.default.KARAF_VERSION=...`, add the folders of openHAB. Use your folder:

     ```text
     set.default.OPENHAB_HOME=C:\opt\openhab-alpha
     set.default.OPENHAB_CONF=C:\opt\openhab-alpha\conf
     set.default.OPENHAB_RUNTIME=C:\opt\openhab-alpha\runtime
     set.default.OPENHAB_USERDATA=C:\opt\openhab-alpha\userdata
     set.default.OPENHAB_LOGDIR=C:\opt\openhab-alpha\userdata\logs
     ```

   - After the line `wrapper.java.additional.11=...`, add the Java options that `start.bat` sets:

     ```text
     wrapper.java.additional.12=-Dopenhab.home="%OPENHAB_HOME%"
     wrapper.java.additional.13=-Dopenhab.conf="%OPENHAB_CONF%"
     wrapper.java.additional.14=-Dopenhab.runtime="%OPENHAB_RUNTIME%"
     wrapper.java.additional.15=-Dopenhab.userdata="%OPENHAB_USERDATA%"
     wrapper.java.additional.16=-Dopenhab.logdir="%OPENHAB_LOGDIR%"
     wrapper.java.additional.17=-Dfelix.cm.dir="%OPENHAB_USERDATA%/config"
     wrapper.java.additional.18=-Djdk.util.zip.disableZip64ExtraFieldValidation=true
     wrapper.java.additional.19=-Djetty.host=0.0.0.0
     wrapper.java.additional.20=-Djetty.http.compliance=RFC2616
     wrapper.java.additional.21=-Dorg.ops4j.pax.web.listening.addresses=0.0.0.0
     wrapper.java.additional.22=-Dorg.osgi.service.http.port=8081
     wrapper.java.additional.23=-Dorg.osgi.service.http.port.secure=8444
     wrapper.java.additional.24=-XX:-UseBASE64Intrinsics
     wrapper.java.additional.25=-Djava.awt.headless=true
     wrapper.java.additional.26=-Dfile.encoding=UTF-8
     ```

   - After the line `wrapper.java.library.path.1=...`, add:

     ```text
     wrapper.java.library.path.2=%OPENHAB_USERDATA%/tmp/lib
     ```

   - Change `wrapper.java.maxmemory=512` to `1024`.

1. Install the service, run it as `NT SERVICE\openHAB`, and give that account write access to the folder:

   ```powershell
   & "$OH\userdata\bin\openHAB-service.bat" install
   sc.exe config openHAB obj= "NT SERVICE\openHAB"
   icacls $OH /grant "NT SERVICE\openHAB:(OI)(CI)M" /T /C /Q
   ```

1. Put the add-ons back, set the backend, and start the service:

   ```powershell
   Remove-Item "$OH\addons" -Recurse
   Rename-Item "$OH\addons-later" addons
   Add-Content "$OH\conf\services\runtime.cfg" 'org.openhab.secrets.platform:backend=cng'
   Start-Service openHAB
   ```

   The first start takes a few minutes.
   The log `userdata\logs\openhab.log` shows `Created the TPM key 'openHAB Platform Secure Storage'`.
   Open `http://localhost:8081`, and create the administrator account.

## Enroll With OpenBao

`cng` can store values, so openHAB enrolls itself with a single-use wrapping token.
Create the token on the OpenBao side:

```bash
bao write -wrap-ttl=10m -field=wrapping_token -f auth/approle/role/openhab/secret-id
```

Within 10 minutes, give the token to openHAB in the Karaf console. The default password of the console is `habopen`.

```powershell
& "$OH\runtime\bin\client.bat" -a 8102
```

```text
config:edit org.openhab.secrets.openbao
config:property-set wrappingToken <token>
config:update
```

The log then shows `openHAB is enrolled with OpenBao, and the secret_id is sealed with 'cng'`, and the token is gone from the settings.

If the log says that the token cannot be unwrapped, the token expired or somebody already used it.
If you did not use it yourself, revoke all `secret_id` values of the role, and enroll again with a new token.

Continue with the [Alpha Runbook](Secrets-Alpha-Runbook) or the [Alpha Examples](Secrets-Alpha-Examples).
The runbook tests that need `systemd-creds` do not apply on Windows.

## What to Expect

- **Administrators cannot read the sealed values.** Only `NT SERVICE\openHAB` has access to `userdata\secrets\platform`. An administrator who must open the folder has to take ownership first.
- **The service account must not change.** As another account, openHAB cannot use the key or read the folder. The log says `Platform secure storage backend 'cng' is not available`, and references wait with `UNKNOWN_PROVIDER`. Set the account back, and restart the service.
- **The service stops slowly.** A stop took about 50 seconds in the test.

## Remove the Alpha

In an administrator PowerShell:

```powershell
Stop-Service openHAB
& "C:\opt\openhab-alpha\userdata\bin\openHAB-service.bat" remove
Remove-Item -Recurse -Force C:\opt\openhab-alpha
```

The TPM key stays in the profile of the virtual account, `C:\Windows\ServiceProfiles\openHAB`.
Windows keeps that profile loaded until the next restart. After the restart, delete the folder to delete the key.

Destroy the `secret_id` values of the role in OpenBao, as [Alpha Setup](Secrets-Alpha-Setup#remove-the-alpha) describes.
