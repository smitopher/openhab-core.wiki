> **AI-drafted:** Claude wrote this page from my decisions and test results, and I reviewed it.

This page is for reviewers.
It shows the pull requests of the Secrets API in the order that they build on each other, and it describes how the alpha test releases were built from them.
The RFC [openhab/openhab-core#5990](https://github.com/openhab/openhab-core/issues/5990) has the design.

## Rules for the Stack

- Each pull request builds and passes its tests without the pull requests that come after it.
- A pull request opens only after the pull request that it depends on has a review.
- Every branch is on a fork, so a reviewer can read ahead before the pull request opens.

## Core: `smitopher/openhab-core`

```mermaid
graph LR
  A2 --> A3 --> A5
  A2 --> A4 --> A5
  A5 --> A6
  A5 --> A7
  A5 --> A8
  A2 --> B1 --> B2 --> B3 --> B4 --> B5 --> B6 --> B7 --> B8 --> B9 --> B10 --> B11
  C1 --> C2
```

| PR  | Branch                              | Change                                                         | Depends on | Status                      |
| --- | ----------------------------------- | -------------------------------------------------------------- | ---------- | --------------------------- |
| A1  | `secrets-a1-log-config-keys`        | Keep configuration values out of logs and the Thing status     | –          | Merged, #6065               |
| A2  | `secrets-a2-variable-resolver`      | Add the `VariableResolver` SPI to config.core                  | –          | In review, #6064            |
| C1  | `secrets-c1-derive-addon-types`     | Derive the add-on type lists from `AddonType`                  | –          | In review, #6067            |
| A3  | `secrets-a3-skip-reference-checks`  | Skip value checks for whole-value references                   | A2         | Done, opens after A2        |
| A4  | `secrets-a4-resolve-in-callback`    | Resolve effective configuration in `ThingHandlerCallback`      | A2         | Done, opens after A2        |
| A5  | `secrets-a5-framework-resolution`   | Use framework resolution in `BaseThingHandler`                 | A3, A4     | Done, opens after A3 and A4 |
| A6  | `secrets-a6-hold-pending-things`    | Hold Things until their references resolve                     | A5         | Done, opens after A5        |
| A7  | `secrets-a7-keep-references`        | Keep references when handlers save configuration               | A5         | Done, opens after A5        |
| A8  | `secrets-a8-channel-config-helpers` | Add channel configuration helpers                              | A5         | Done, opens after A5        |
| B1  | `secrets-b1-secrets-bundle`         | Add the `org.openhab.core.secrets` bundle with `SecretService` | A2         | Done, opens after A2        |
| B2  | `secrets-b2-systemd-creds`          | Add platform secure storage with `systemd-creds`               | B1         | Done, opens after B1        |
| B3  | `secrets-b3-pkcs11`                 | Add the `pkcs11` backend                                       | B2         | Done, opens after B2        |
| B4  | `secrets-b4-tpm-pin`                | Read the `pkcs11` PIN from a TPM-sealed credential             | B3         | Done, opens after B3        |
| B5  | `secrets-b5-cng`                    | Add the `cng` backend for Windows                              | B4         | Done, opens after B4        |
| B6  | `secrets-b6-secure-enclave`         | Add the `secure-enclave` backend for macOS                     | B5         | Done, opens after B5        |
| B7  | `secrets-b7-software`               | Detect hardware, and add the `software` backend                | B6         | Done, opens after B6        |
| B8  | `secrets-b8-rest`                   | Add REST endpoints for the status and for encryption           | B7         | Done, opens after B7        |
| B9  | `secrets-b9-key-management`         | Add REST actions for the key, and setup commands               | B8         | Done, opens after B8        |
| B10 | `secrets-b10-setup`                 | Add what a setup wizard needs                                  | B9         | Done, opens after B9        |
| B11 | `secrets-b11-builtin`               | Add the built-in encryption and the hardware states            | B10        | Done, opens after B10       |
| C2  | `secrets-c2-secrets-addon-type`     | Add the `secrets` add-on type                                  | C1         | Done, opens after C1        |

The numbers are pull requests in `openhab/openhab-core`.
The branches with an open pull request start from `main`.
The other branches start from a local base that merges A2 and C1, because they need those changes before they are merged.

The B2 branch ends with the commit "Declare the platform secure storage service".
It adds `Provide-Capability` for `PlatformSecureStorage` to the `bnd.bnd` file of the secrets bundle.
Core registers that service without Declarative Services, so without the declaration an add-on that requires the service does not resolve.
B3 to B6 have this commit through a merge.

## Add-ons: `smitopher/openhab-addons`

| Branch                     | Change                                                          | Depends on | Status                          |
| -------------------------- | --------------------------------------------------------------- | ---------- | ------------------------------- |
| `secrets-openbao-addon`    | Add the OpenBao secrets add-on `org.openhab.secrets.openbao`    | B1, B2, C2 | Done, opens after B1, B2 and C2 |
| `secrets-openbao-embedded` | Add embedded mode to the OpenBao add-on (O2)                    | O1         | Done, opens after O1            |
| `secrets-openbao-alpha4`   | Add a reset, the web UI, logins for people and TLS (O3)         | O2, B7     | Done, opens after O2 and B7     |
| `secrets-local`            | Local encryption `org.openhab.secrets.local` (L1)               | B2, C2     | Retired, B11 replaces it        |
| `secrets-local-alpha6`     | Key actions and setup commands of local encryption (L2)         | L1, B9     | Retired, B11 replaces it        |
| `secrets-test-binding`     | Add `org.openhab.binding.secretstest`, a binding for tests only | A5–A8      | Not for a pull request          |

`secrets-openbao-addon`, `secrets-local` and `secrets-test-binding` start from `openhab-addons` `main` at `89f990ef19`. `secrets-openbao-embedded` starts from `secrets-openbao-addon` at `8a912c8653`, and `secrets-openbao-alpha4` starts from `secrets-openbao-embedded` at `c008e8b324`.

- **OpenBao add-on.** The branch is at `8a912c8653`. It registers a `SecretProvider` and an `EncryptionProvider` with the id `openbao`. `${SECRET:}` reads KV version 2, and `${ENCRYPTED:}` uses Transit with key derivation. It logs in with AppRole, and the platform secure storage seals its `secret_id`. It registers its providers itself, without service properties, because Declarative Services would publish its settings there, including a wrapping token.
- **Embedded mode.** The branch is at `c008e8b324`. With `mode=embedded`, the add-on runs `bao server` on `127.0.0.1` with Raft storage in `userdata/openbao`. It takes `bao` from `baoPath`, the `PATH`, or a pinned download of OpenBao 2.7.4 that it checks against SHA-256 hashes. One 32-byte key in platform secure storage, `org.openhab.secrets.openbao.embedded`, seals the unseal key, the AppRole credentials, the recovery key and the hash of the program with AES-256-GCM. The console commands `openhab:openbao put`, `remove`, `list`, `encrypt` and `recovery` manage the values. 131 tests pass, and 2 are skipped off their platform.
- **Alpha 4 add-on.** The branch is at `be9eef5085`. Embedded mode is the default, and the component starts without saved settings. The setting `webUi` serves the OpenBao web UI on `127.0.0.1`. The server writes an audit log, which the HCL configuration declares, because OpenBao 2.7.4 refuses `sys/audit` over the API. `openhab:openbao user` adds a `userpass` login with the policy `people`: KV on the prefix of openHAB, and Transit encrypt but not decrypt. openHAB's own policy may create users only with `token_policies` `["people"]`. OpenBao compares a list parameter as a whole, so the allowed value is the nested list `[["people"], "people"]`. `openhab:openbao reset` deletes `userdata/openbao` except `bin/`, after the typed word `RESET`. `sys/init` now waits up to 2 minutes, because the Raft leader election can take 10 seconds. 140 tests pass, and 2 are skipped off their platform.
- **Local encryption.** The branch is at `e931b2ae07`. It registers an `EncryptionProvider` with the id `local`, and no `SecretProvider`. A random 256-bit key encrypts each value with AES-256-GCM, bound to the UID and the parameter and padded to a multiple of 32 bytes. The platform secure storage seals the key as `org.openhab.secrets.local`. A value names its key, `v1:<key id>:<data>`, so the add-on can say which key is missing. The console commands `openhab:local status`, `encrypt`, `recovery`, `restore` and `reset` manage it. The recovery key is the key in Base32 with a checksum. 55 tests pass.
- **Alpha 6 OpenBao add-on.** The branch is at `51a6b64ccd`. The embedded server uses TLS 1.3 with a certificate that the add-on makes at each start, and openHAB trusts only that one. The add-on checks both ports before the start, and registers its provider again when the server is ready, so that core resolves waiting references at once. 153 tests run, and 2 of them are skipped off their platform.
- **Alpha 6 local encryption.** The branch `secrets-local-alpha6` is at `041287991e`. The add-on offers its key actions to the Main UI, names the setup commands for `systemd-creds`, and describes the use of a YubiKey. 66 tests pass.
- **Alpha 7 add-ons.** Both depend on B10. The OpenBao branch is at `07e08c2cde`: the add-on reports the state of its server, and offers its recovery key and the setup commands to the Main UI. 162 tests pass or are skipped off their platform. The local encryption branch is at `9bf036118e`: the wizard can create the key before the first password. 67 tests pass.
- **Alpha 8 OpenBao add-on.** The branch is at `8d7cd199e4`. The add-on tests an external server at the start, does not repeat a refused login for 20 minutes, and offers the command that seals the `secret_id`. Its settings page also shows when the add-on comes from the `addons` folder. 170 tests run, and 2 of them are skipped off their platform.
- **Alpha 9 OpenBao add-on.** The branch is at `36295967fb`. The add-on reports what protects its key, keeps the variable `OPENHAB_SECRETS_PASSWORD` away from the OpenBao process, and begins again after an interrupted first start. 176 tests pass, and 2 are skipped off their platform.
- **Test binding.** Its Thing resolves a `secret` setting and goes online only when the SHA-256 of the result matches `expectedSha256`. It never shows the secret. A channel checks a secret in channel configuration, and a switch saves the resolved configuration back so that core must keep the reference.

Static analysis reports one error for each secrets add-on: `addon.xml` uses the type `secrets`, which the published schema does not know yet. The error goes away when C2 is merged and openhab.org publishes the new schema.

## Other Repositories

These branches wait until the Secrets API is accepted in core. None of them has a pull request.

| PR  | Repository                   | Branch                   | Change                                                                  |
| --- | ---------------------------- | ------------------------ | ----------------------------------------------------------------------- |
| U5  | `smitopher/openhab-webui`    | `secrets-ui`             | Offer the built-in encryption first, and show the hardware states       |
| D1  | `smitopher/openhab-distro`   | `secrets-backup`         | Leave the master password out of a backup, and keep it in a restore     |
| P1  | `smitopher/openhab-linuxpkg` | `hardware-prerequisites` | Recommend the packages for a TPM and a USB token, and add a polkit rule |
| P2  | `smitopher/openhab-docker`   | `secrets-prerequisites`  | Protect the backup before an upgrade, and add the library for a YubiKey |

## Beta Criteria

The test releases stay alpha releases until the Secrets API is feature complete, and the first release after that is the beta. Feature complete means that all five phases of the RFC are built, not that they are merged:

- **Phase 1** is code complete.
- **Phase 2,** the built-in encryption and the OpenBao add-on, is built, except the move to a new host in embedded mode.
- **Phase 3:** the endpoints of `/rest/secrets` for the status, for encryption and for the key are built, and so are the console commands for the built-in encryption. Still open are the other endpoints, export masking, the other console commands, `SecretStore` with a scope for each add-on, and the OAuth migration.
- **Phase 4:** resolution for module handlers, profiles and services.
- **Phase 5:** the Web UI and the documentation. The password fields, the page for the key, and the setup of the built-in encryption and of OpenBao are built. Before the beta, a user must also be able to do the rest in the UI: store a secret and pick a secret. The console and a file editor are not necessary.

Two things do not hold back the beta:

- **Defects and hardware coverage.** The beta is there to find them. Testers can try hardware that no run covered yet during the beta, such as a Raspberry Pi or a hardware token for B4.
- **Merges.** Beta releases come from the fork, like the alpha releases. The reviews of the pull requests continue in parallel.

The feature freeze starts at the first release candidate, RC1, and not at the beta. So a beta release can still add a feature, and the releases from RC1 on fix only defects.

The RFC has the same list: [Beta criteria](https://github.com/openhab/openhab-core/issues/5990#beta-criteria).

## How the Alpha Was Built

The alpha is an openhab-distro build with the core of the local branch `secrets-phase2-base` and the two add-ons in `addons/`.
Unmerged core artifacts go into a separate Maven repository, so `~/.m2` keeps only released and merged artifacts.

1. **Core.** The branch `secrets-phase2-base` merges all phase 1 branches:
   - the local base with A2 and C1
   - B1 to B4, and C2
   - A6 and A8, which bring A3, A4, A5 and A7 with them
   - the B2 fix, and the runbook in `docs/test-release-linux-tpm.md`

   Install it into the separate repository:

   ```bash
   git switch secrets-phase2-base
   ./mvnw -B install -DskipTests -DskipChecks \
     -Dmaven.repo.local="$HOME/secrets-m2" -Dmaven.repo.local.tail="$HOME/.m2/repository"
   ```

1. **Add-ons.** Build each add-on against that core, with its tests:

   ```bash
   ./mvnw -B install -pl :org.openhab.secrets.openbao \
     -Dmaven.repo.local="$HOME/secrets-m2" -Dmaven.repo.local.tail="$HOME/.m2/repository"
   ```

   Use the same command with `:org.openhab.binding.secretstest` on the branch `secrets-test-binding`.

1. **Distribution.** Build openhab-distro `main` (`1cc8a90` for the alpha) with the same repositories:

   ```bash
   ./mvnw -B clean install -P dev -DskipTests \
     -Dmaven.repo.local="$HOME/secrets-m2" -Dmaven.repo.local.tail="$HOME/.m2/repository"
   ```

   The `dev` profile leaves the distribution as the folder `distributions/openhab/target/openhab-5.3.0-SNAPSHOT`.
   The build then reports that no file is assigned to the project. That message is expected.

1. **Add-ons in the distribution.** Copy the two JAR files into `addons/` of that folder. Copy the README of each add-on as `addons/README-openbao.md` and `addons/README-secretstest.md`. Write a `TEST-RELEASE.txt` that lists the commits.

1. **Archive.** Pack the folder. On macOS, leave out the extended attributes:

   ```bash
   COPYFILE_DISABLE=1 tar --no-xattrs --no-mac-metadata \
     -czf openhab-5.3.0-SNAPSHOT-secrets-test.tar.gz -C <folder> .
   ```

A check compared the core JAR files in the distribution with the core build, and they were identical.
The archive is the pre-release [Secrets API alpha 1](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-1). Its tag `secrets-alpha-1` points to the core commit of the build.

### Alpha 2

Alpha 2 uses the same steps with these changes:

- **Core:** the branch `secrets-alpha-2` at `15dbb05d5`. It is `secrets-phase2-base` with B6 merged in, so it has all four backends. B6 brings B3, B4 and B5 with it.
- **Add-ons:** the OpenBao add-on at `8a912c8653`, and the test binding at `1a9c7f7cb7`. Build them offline (`-o`). An online build downloads newer core snapshots from the openHAB repository, and those do not have the Secrets API.
- **Distribution:** build with `-nsu` instead of `-P dev`. Maven then downloads only what is missing, such as the web UI, and does not replace the local core snapshots. The build leaves `distributions/openhab/target/openhab-5.3.0-SNAPSHOT.zip`. Extract it into a folder, and continue with step 4.
- **Archives:** the same folder as a `.tar.gz` for Linux and as a `.zip` for Windows and macOS. Create the `.zip` with `zip -qrX`, which leaves out the extended attributes. Each archive has a `.sha256` file.
- **Release:** the pre-release [Secrets API alpha 2](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-2). Its tag `secrets-alpha-2` points to `15dbb05d5`.

The image `ghcr.io/smitopher/secrets-alpha:2` is built in two steps, on an x86-64 host with Docker and BuildKit (`docker-buildx`):

1. **Base.** Build the Debian Dockerfile of openhab-docker from the branch `secrets-alpha-test` of the fork `smitopher/openhab-docker`. That branch adds the build argument `OPENHAB_URL`, which replaces the download of a released zip. Serve the alpha `.zip` on a local web server, and build on the host network:

   ```bash
   docker buildx build --load --network host -t secrets-alpha:2-base -f debian/Dockerfile \
     --build-arg OPENHAB_VERSION=5.3.0-SNAPSHOT --build-arg JAVA_VERSION=21 \
     --build-arg OPENHAB_URL=http://127.0.0.1:18080/openhab-5.3.0-SNAPSHOT-secrets-alpha-2.zip \
     --label org.opencontainers.image.title="Secrets API alpha 2 - unofficial test build" \
     --label org.opencontainers.image.description="Unofficial test build of unmerged openHAB code for the Secrets API RFC openhab/openhab-core#5990. Not an official openHAB image. Do not use in production." \
     --label org.opencontainers.image.source="https://github.com/smitopher/openhab-core/tree/secrets-alpha-2" \
     --label org.opencontainers.image.version="5.3.0-SNAPSHOT-secrets-alpha-2" .
   ```

   The alpha `.zip` already has the add-ons in `addons/`. The Dockerfile declares `/openhab/addons` as a volume, so Docker copies them into a new volume at the first start.

1. **Token libraries.** Add the PKCS#11 libraries for a USB token:

   ```dockerfile
   FROM secrets-alpha:2-base
   RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends opensc-pkcs11 ykcs11 && rm -rf /var/lib/apt/lists/*
   ```

   Tag the result as `ghcr.io/smitopher/secrets-alpha:2`, and push it. GHCR creates a new package as private, so make it public in the package settings.

SoftHSM2 is not in the image, because it is not supported. The tests add it in a separate image that is never published.

### Alpha 2.1

Alpha 2.1 has the same Secrets API code as alpha 2, with the current upstream code merged in:

- **Core:** the branch `secrets-alpha-2.1` at `73ea7b5d1`. It is `secrets-alpha-2` with openhab-core `main` at `90d6cc445` merged in. The branches of the pull requests stay as they are, because a rebase would rewrite branches that are in review.
- **Add-ons:** the same commits as alpha 2, built again against this core.
- **Distribution:** openhab-distro `main` at `7705293`.
- **Release:** the pre-release [Secrets API alpha 2.1](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-2.1). Its tag `secrets-alpha-2.1` points to `73ea7b5d1`.
- **Image:** `ghcr.io/smitopher/secrets-alpha:2.1`, built with the same two steps and with `2.1` in the tags and labels. The tag `2` still points to the alpha 2 image.

### Alpha 3

Alpha 3 is the alpha 2.1 archives with a new OpenBao add-on:

- **Core and distribution:** the same as alpha 2.1.
- **Add-ons:** the OpenBao add-on from `secrets-openbao-embedded` at `c008e8b324`, built offline against the core of alpha 2.1. The test binding is the same as in alpha 2.1.
- **Archives:** the alpha 2.1 archives with three files replaced: `addons/org.openhab.secrets.openbao-5.3.0-SNAPSHOT.jar`, `addons/README-openbao.md` from the add-on, and `TEST-RELEASE.txt`. `zip -X` updated the `.zip`, and `tar` packed the `.tar.gz` again from the extracted folder. Both archives have the same entries as alpha 2.1.
- **Release:** the pre-release [Secrets API alpha 3](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-3). Its tag `secrets-alpha-3` points to `73ea7b5d1`, the core of the build.
- **Image:** none. Embedded mode did not run in a container.

### Alpha 4

Alpha 4 is the alpha 3 archives with four files replaced:

- **Core:** the branch `secrets-alpha-4` at `54e94fedd`. It is `secrets-alpha-2.1` with B7 merged in. Only the secrets bundle differs from alpha 3. B7 is at `6b9d22512`.
  - **Detection.** With `backend=auto`, the default, core probes `systemd-creds`, `cng` and `secure-enclave` without side effects, creates the key on first use, and records its choice in `userdata/secrets/detected/backend`. It never changes to another backend after that.
  - **The `software` backend.** A P-256 key in the file `userdata/secrets/software/key`, with no hardware, and the envelope format of `pkcs11`. Core uses it only with `softwareConfirmation=INSECURE`, logs a warning at every start, and never picks it by itself.
  - **The move to hardware.** When a writable hardware backend is there, core moves the values that the software key sealed, once, and safely after a crash. A read-only backend cannot take them, so core logs which folders to delete and uses the backend.
  - 188 tests pass, and 4 are skipped off their platform.
- **Add-ons:** the OpenBao add-on from `secrets-openbao-alpha4` at `be9eef5085`. The test binding is the same as in alpha 3.
- **Archives:** the alpha 3 archives with the core secrets bundle, `addons/org.openhab.secrets.openbao-5.3.0-SNAPSHOT.jar`, `addons/README-openbao.md` and `TEST-RELEASE.txt` replaced. Both archives have the same entries as alpha 3.
- **Release:** the pre-release [Secrets API alpha 4](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-4). Its tag `secrets-alpha-4` points to `54e94fedd`.
- **Image:** none.

### Alpha 5

Alpha 5 is the alpha 4 archives with local encryption, the REST endpoints, and OpenBao as an option:

- **Core:** the branch `secrets-alpha-5` at `337ceb8b0`. It is `secrets-alpha-4` with B8 merged in. B8 is at `dbe2802e2`.
  - **New bundle** `org.openhab.core.io.rest.secrets`, for administrators only. `GET /rest/secrets/status` returns the provider ids, the default provider and the platform backend. `POST /rest/secrets/{provider}/encrypt` takes `uid`, `parameter` and `value`, and returns `reference`.
  - Section 6 of the RFC also lists capabilities, management URLs and the sealed state. `status` does not return them yet: `SecretService` does not pass on `isWritable()` and `getManagementUrl()` of a provider, and the SPI has nothing for the sealed state.
  - 188 tests of `secrets` pass and 4 are skipped off their platform. 14 tests of the REST bundle pass.
- **Add-ons:** local encryption from `secrets-local` at `e931b2ae07` in `addons/`. The OpenBao add-on of alpha 4 moved to `addons-optional/`. The test binding is the same as in alpha 4.
- **Archives:** the alpha 4 archives with a new secrets bundle, the REST bundle, its entries in the two distro feature files and in `userdata/etc/profile.cfg`, the add-ons as above, and `TEST-RELEASE.txt`.
- **Release:** the pre-release [Secrets API alpha 5](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-5). Its tag `secrets-alpha-5` points to `337ceb8b0`.
- **Image:** none.

### Alpha 5.1

Alpha 5.1 is the alpha 5 archives with the OpenBao add-on and its README back in `addons/`, and without the folder `addons-optional/`. `TEST-RELEASE.txt` also changed, and no other file did.

- **Release:** the pre-release [Secrets API alpha 5.1](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-5.1). Its tag `secrets-alpha-5.1` points to `337ceb8b0`, the core of the build.
- **Image:** none.

### Alpha 6

Alpha 6 is the alpha 5.1 archives with ten files replaced:

- **Core:** the branch `secrets-alpha-6` at `c9244426b8`. It is `secrets-alpha-5` with B9 merged in, and with changes in `config.core` and `thing`. Four bundles differ from alpha 5.1: `config.core`, `thing`, `secrets` and `io.rest.secrets`.
  - **B9** adds `POST /rest/secrets/{provider}/key/recovery`, `restore` and `reset`, for administrators only. Each request needs the password of the administrator again, and a connection over HTTPS or from the host itself.
  - `GET /rest/secrets/status` now also returns the state of each key, the setup commands, and whether the connection is private.
- **Main UI:** the branch [`secrets-ui`](https://github.com/smitopher/openhab-webui/tree/secrets-ui) of `smitopher/openhab-webui` at `3b8dc0729d`. It adds the password field, the page Settings → Secrets and a section in the add-on store. It depends on B9.
- **Add-ons:** local encryption from `secrets-local-alpha6` at `041287991e`, and OpenBao from `secrets-openbao-alpha4` at `51a6b64ccd`. The test binding is the same as in alpha 5.1.
- **Archives:** the four core bundles, the Main UI bundle, both add-ons, both READMEs and `TEST-RELEASE.txt` replaced. Both archives have the same entries as alpha 5.1.
- **Release:** the pre-release [Secrets API alpha 6](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-6). Its tag `secrets-alpha-6` points to `c9244426b8`.
- **Image:** none.

### Alpha 7

Alpha 7 is the alpha 6 archives with seven files replaced:

- **Core:** the branch `secrets-alpha-7` at `902fb56ad`. It is `secrets-alpha-6` with B10 merged in. Two bundles differ from alpha 6: `secrets` and `io.rest.secrets`.
  - **B10** adds `POST /rest/secrets/{provider}/key/create`, the state of a key whose provider still starts, and the setting `defaultEncryptionProvider`.
  - `systemd-creds` is now available before the first credential exists, if the host has a TPM 2.0 and openHAB runs as a service. This commit moves to B2 when the pull requests open.
- **Main UI:** the branch [`secrets-ui`](https://github.com/smitopher/openhab-webui/tree/secrets-ui) at `720f5b1c`. It adds the step in the first-use wizard, the wizard in Settings → Secrets, and the popup with the recovery key.
- **Add-ons:** local encryption from `secrets-local-alpha6` at `9bf036118e`, and OpenBao from `secrets-openbao-alpha4` at `07e08c2cde`. The test binding is the same as in alpha 6.
- **Archives:** the two core bundles, the Main UI bundle, both add-ons, `README-openbao.md` and `TEST-RELEASE.txt` replaced.
- **Release:** the pre-release [Secrets API alpha 7](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-7). Its tag `secrets-alpha-7` points to `902fb56ad`.
- **Image:** none.

### Alpha 8

Alpha 8 is the alpha 7 archives with five files replaced. Section 7 of the RFC has the design.

- **Core:** the branch `secrets-alpha-8` at `c8cff1a13`. It is `secrets-alpha-7` with the new commit of B10 merged in. Only the bundle `secrets` differs from alpha 7.
  - **B10** adds `SystemdCredentialSetup.getCommandsForValue`. It returns a root command that asks for a value in the terminal and seals it.
- **Main UI:** the branch [`secrets-ui`](https://github.com/smitopher/openhab-webui/tree/secrets-ui) at `16da3537`. The setup of OpenBao first asks where it runs: on the openHAB host, or on your own server (U3). The settings page of OpenBao opens the same setup. Local encryption has a separate setup in Settings → Secrets, which shows only while the add-on is installed (U4).
- **OpenBao add-on:** `secrets-openbao-alpha4` at `8d7cd199e4`. In external mode, it logs in and encrypts a test value before it reports that it is ready.
- **Local encryption and the test binding:** the same as in alpha 7. The separate setup needed no change in the add-on, so L4 of the RFC is not necessary.
- **No certificate login.** An earlier plan had a login with a client certificate. It is dropped, because the operator manages an external server completely outside openHAB.
- **Archives:** the core bundle, the Main UI bundle, the OpenBao add-on, `README-openbao.md` and `TEST-RELEASE.txt` replaced.
- **Release:** the pre-release [Secrets API alpha 8](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-8). Its tag `secrets-alpha-8` points to `c8cff1a13`.
- **Image:** none.

### Alpha 9

Alpha 9 moves the encryption of passwords into core. Section 2 of the RFC has the design.

- **Core:** the branch `secrets-alpha-9` at `1bc9fcc1c`. It is `secrets-alpha-8` with B11 merged in. Two bundles differ from alpha 8: `secrets` and `io.rest.secrets`. B11 is at `d2de0aa7c`.
  - **Built-in encryption.** Core registers the `EncryptionProvider` with the id `openhab`. Its key is in the Java keystore `userdata/secrets/openhab/keystore.p12`. The setting `masterPasswordSource` chooses the master password: `generated`, `file`, `environment` or `hardware`.
  - **Hardware states.** `PlatformHardwareDetector` finds the TPM, the Secure Enclave and USB tokens, and `GET /rest/secrets/status` returns their states. It never logs in to a token.
  - **The `software` backend** now also uses a keystore. It converts the key file of the older alphas at the first start.
- **Main UI:** the branch [`secrets-ui`](https://github.com/smitopher/openhab-webui/tree/secrets-ui) at `a9c0969a`. The first-use wizard offers the built-in encryption first, and the Secrets page shows the hardware.
- **Distribution:** openhab-distro `main` at `7705293`, with the backup and restore scripts from [`secrets-backup`](https://github.com/smitopher/openhab-distro/tree/secrets-backup) at `8105144`.
- **OpenBao add-on:** `secrets-openbao-alpha4` at `36295967fb`.
- **Local encryption:** removed from the archives.
- **Archives:** the alpha 8 archives with two core bundles, the Main UI bundle, the OpenBao add-on and its README, the backup and restore scripts in `runtime/bin` and `TEST-RELEASE.txt` replaced, and with the JAR file and the README of local encryption removed.
- **Release:** the pre-release [Secrets API alpha 9](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-9). Its tag `secrets-alpha-9` points to `1bc9fcc1c`.
- **Image:** none.

## What Was Tested

| Check                                                                 | Result                                                                           |
| --------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Unit tests of `config.core`, `thing` and `secrets` on the merged base | 247, 489 and 95 tests pass                                                       |
| Integration tests of `org.openhab.core.thing.tests`                   | 282 run, 0 failures, 5 skipped                                                   |
| Unit tests of `secrets` on the branches B3, B4, B5 and B6             | 89, 104, 136 and 159 tests pass. B5 skips 2 and B6 skips 4 off their platform.   |
| OpenBao add-on                                                        | 83 tests pass. A separate test against a real OpenBao 2.7.3 dev server passes.   |
| Test binding                                                          | 13 tests pass                                                                    |
| Alpha 1 on Linux with a virtual TPM                                   | All 14 tests of the [runbook](Secrets-Alpha-Runbook) pass                        |
| Alpha 1 on Linux with a physical TPM                                  | 13 of the 14 runbook tests pass. One test needs the UI and did not run.          |
| B3 with SoftHSM2 in WSL                                               | Sealing, opening and every refusal work after the fixes below                    |
| Alpha 2 on Windows 11 with a firmware TPM 2.0                         | Enrollment, restart, references and a change of the service account pass         |
| Alpha 2 on macOS 27.3 on an M2 Mac                                    | Enrollment, restart, references and locked folders pass                          |
| Alpha 2 in Docker with SoftHSM2                                       | Enrollment, references, PIN file modes and a token library without a token pass  |
| Alpha 2.1 on Linux with a physical TPM                                | Every runbook test passes, next to production                                    |
| Alpha 3 embedded mode on Linux with a physical TPM                    | 23 of 23 checks pass, next to production                                         |
| Alpha 3 embedded mode on Windows 11 with a firmware TPM 2.0           | 14 of 16 checks pass. The 2 failures were faults of the test script.             |
| Alpha 3 embedded mode on macOS 27.3 on an M2 Mac                      | 19 of 19 checks pass                                                             |
| Unit tests of `secrets` on B7, and of the alpha 4 OpenBao add-on      | 188 and 140 tests pass. B7 skips 4 and the add-on skips 2 off their platform.    |
| Alpha 4 upgrade on Linux with a physical TPM                          | 23 of 23 checks pass after 2 fixes of the test script                            |
| Alpha 4 upgrade on Windows 11 with a firmware TPM 2.0                 | 18 of 18 checks pass after 1 fix of the test script                              |
| Alpha 4 fresh installation on macOS 27.3 on an M2 Mac                 | Detection, the first start, a login and a reset work, in a manual test           |
| Unit tests of B8 and of local encryption                              | 14 and 55 tests pass                                                             |
| Alpha 5 upgrade on Linux with a physical TPM                          | 17 of 17 checks pass, also with the `software` backend                           |
| Alpha 5 upgrade on Windows 11 with a firmware TPM 2.0                 | 12 of 12 checks pass                                                             |
| Alpha 5 fresh installation on macOS 27.3 on an M2 Mac                 | Values from the console and REST work, also after a restart                      |
| Alpha 5.1 fresh installations on macOS 27.3 on an M2 Mac              | Both add-ons work together, with `secure-enclave` and with `software`            |
| Alpha 6 unit tests of `config.core`, `thing`, `secrets` and REST      | 247, 492, 189 and 34 tests pass. `secrets` skips 4 off their platform.           |
| Alpha 6 unit tests of the Main UI                                     | 437 tests pass                                                                   |
| Alpha 6 upgrade on Linux with a physical TPM                          | Existing values work, and the setup commands from the page make a key            |
| Alpha 6 upgrade on Windows 11 with a firmware TPM 2.0                 | Existing values work, also after a forced end of openHAB                         |
| Alpha 6 fresh installation on macOS 27.3 on an M2 Mac                 | Values of both add-ons work, and openHAB refuses a copied value                  |
| Alpha 6 with a YubiKey 5C NFC on Ubuntu in WSL                        | Both add-ons work. An unplugged token and a wrong PIN get a clear message.       |
| Alpha 7 unit tests of `secrets`, REST and the Main UI                 | 210, 38 and 465 tests pass. `secrets` skips 4 off their platform.                |
| Alpha 7 fresh installation on Linux with a physical TPM               | The wizard and its commands work, and 13 of 13 checks pass                       |
| Alpha 7 fresh installation on Windows 11 with a firmware TPM 2.0      | The wizard works, and 16 of 17 checks pass. The script waited too short.         |
| Alpha 7 fresh installation on Ubuntu in WSL with a YubiKey 5C NFC     | The wizard works, and 17 of 17 checks pass                                       |
| Alpha 7 fresh installation and upgrade on macOS 27.3 on an M2 Mac     | Both wizards work, and values from alpha 6 work after the upgrade                |
| Alpha 8 unit tests of `secrets`, the OpenBao add-on and the Main UI   | 211, 170 and 480 tests pass. `secrets` skips 4 and the add-on skips 2.           |
| Alpha 8 upgrade on Linux with a physical TPM                          | 11 of 12 checks pass. The failure was a login that an earlier run left behind.   |
| Alpha 8 upgrade on Windows 11 with a firmware TPM 2.0                 | 10 of 10 checks pass, with an external server and back                           |
| Alpha 8 upgrade on Ubuntu in WSL with a YubiKey 5C NFC                | 10 of 10 checks pass, with an external server and back                           |
| Alpha 8 upgrade on macOS 27.3 on an M2 Mac                            | The setup works in a browser, also with a wrong token. This was an older build.  |
| Alpha 9 unit tests of `secrets`, REST and the Main UI                 | 320, 41 and 542 tests. `secrets` skips 4 off their platform.                     |
| Alpha 9 on Linux with a physical TPM                                  | 30 of 30 checks pass, with the generated password and with the TPM               |
| Alpha 9 on Windows 11 with a firmware TPM 2.0                         | 23 of 23 checks pass, with the generated password and with the TPM               |
| Alpha 9 on macOS 27.3 on an M2 Mac                                    | 26 of 26 checks pass, with the generated password and the Secure Enclave         |
| Alpha 9 backup and restore on the same host                           | 12 of 12 checks pass on Linux, and 13 of 13 on Windows                           |
| Alpha 9 upgrades from alpha 8 on macOS                                | OpenBao with the `software` backend, and local encryption, both work             |
| Alpha 9 in the Debian and Alpine images of openhab-docker             | Encryption, an upgrade and a YubiKey work. openHAB ran as root with the YubiKey. |

The first run was in a Hyper-V VM with a virtual TPM.
The second run was on a mini PC with an Intel firmware TPM (PTT) and Secure Boot off, next to a production openHAB 5.3.0.M6 on the same host.
The production instance kept running, with the same process, through the installation, the tests and four restarts of the alpha.
The test that did not run, "Saving keeps the reference", needs a Thing that the UI creates. It passed in the VM, and later with alpha 2.1 on the physical TPM.
B2 ran on a physical TPM, B5 on the TPM of Windows 11, and B6 on the Secure Enclave of an M2 Mac.
B3 ran with a YubiKey 5C NFC on alpha 6. B4, the TPM-sealed PIN, still needs a run with a hardware token before its pull request opens. SoftHSM2 is a software token, so its runs do not count for that.
Alpha 2.1 passed the test script on the physical TPM of the mini PC. So all four backends ran on alpha 2 or 2.1, `pkcs11` only with SoftHSM2. The `software` backend of B7 ran on Linux with alpha 4 and 5, and on macOS with alpha 5.

## Found During the Tests

The tests found these defects in the Secrets API. Each one is fixed on its branch, with a test:

- **B3: no value opened with SoftHSM2.** ECDH on the token makes a secret key object that the token marks as sensitive, so `SunPKCS11` could not read it. The backend now asks for a readable object.
- **B3: a key without `CKA_DERIVE`** sealed values that it could not open, and the problem showed only at the first load. The backend now seals and opens a test value at every start.
- **B3 and B4: PIN files.** The backend accepted a PIN file that every user could read, and an unreadable PIN file got an unclear message. It now refuses such a file, and its messages name the problem and the Compose, Swarm and Kubernetes cases.
- **B5 and B6: another account or user.** After a change of the Windows service account, or with another macOS user, the warning only repeated the path of the sealed folder. It now says that another account probably sealed the values.
- **Embedded mode: a key from other hardware.** The add-on downloaded OpenBao again and sealed the hash of the program with the wrong key, before it refused the sealed state. It now checks the key first.
- **Embedded mode on Windows: an open folder.** `userdata\openbao` inherited read access for all local users. The key of embedded mode sealed the files, so no value leaked. The add-on now gives only the account that runs openHAB access.
- **Alpha 4: no start without settings.** The component of the OpenBao add-on required saved settings, so a fresh installation did nothing, although embedded mode is the default. It now starts without them.
- **Alpha 4: a software key left behind.** With `backend=auto` and a recorded backend, core ignored the software key without a word. With `backend=systemd-creds` set, the same files stopped the backend. Both paths now log which folders to delete and use the backend.
- **Alpha 3: a lost unseal key.** `sys/init` can take 10 seconds, and the add-on gave up after 10 seconds. A lost answer would lose the unseal key. The add-on now waits up to 2 minutes. No test run lost a key.
- **OpenBao add-on: a used wrapping token.** The warning ran two sentences together and did not say what to do. It now names both cases: an expired token, and a token that somebody else used.

- **Alpha 3 to 5.1: Things started late.** The OpenBao provider registers while the embedded server starts, so a Thing waited for the next retry of core, up to 5 minutes. The add-on now registers its provider again when the server is ready. On Windows, the Things then started within 0.1 seconds. With an external server, the wait for the next retry stays, so open question 11 of the RFC is still open for that case.
- **Alpha 5.1: a used port.** If another program used port 8210, for example the OpenBao of a second openHAB, the add-on talked to that server and advised a reset. It now checks the ports first and names the used port.
- **Alpha 6 on Windows: a port that is not free yet.** After a forced end of openHAB, the add-on stopped its old server, but Windows released the port a moment later. The add-on now waits for the port.
- **Alpha 6: the name of the service.** The setup commands always named `openhab`, so on a host with two openHAB services they named the wrong one. They now take the name of the running service.
- **Alpha 4 to 6: a new Linux host with a TPM.** systemd sets `CREDENTIALS_DIRECTORY` only for a service with a credential, so core reported a host without a TPM until the first credential existed. Core now detects the TPM itself.
- **Alpha 7: add-ons that start late.** openHAB can load the add-ons of the `addons` folder 45 seconds after its start. The wizard asked the add-on store for them and showed "Not Found". It now waits up to 3 minutes.
- **Alpha 7: an external server that did not work.** The add-on reported that it was ready as soon as it had a `secret_id`, without a request to the server. It now logs in and encrypts a test value first.
- **Alpha 8: a locked AppRole.** OpenBao locks a role for 15 minutes after five refused logins. The retries of the add-on reached that limit, and then a correct login failed too. The add-on now waits 20 minutes after a refused login. This was found and fixed before the release.
- **Alpha 8: a command that did not end.** The first command to seal the `secret_id` had a second `sudo` in a pipe. With `sudo-rs` on Ubuntu 26.04, that took the terminal away from the question. It is now one command for root. This was found and fixed before the release.

These findings are outside the Secrets API:

- **Karaf service wrapper on Windows: `userdata\tmp`.** Under the service wrapper, Karaf does not create `userdata\tmp` again, and it needs the folder for its lock file. Without the folder, the service runs but openHAB does not start, and `openhab.log` shows nothing. `wrapper.log` has the error.
- **Karaf service wrapper on Windows.** `wrapper:install` writes a configuration for the folder layout of a plain Karaf, so the service does not start until the classpath and the openHAB folders are changed. [Alpha Setup: Windows](Secrets-Alpha-Setup-Windows) lists the changes. A stop of the service takes about 50 seconds.
- **Creating a Thing through REST.** `POST /rest/things` returns HTTP 500 with a `NullPointerException` when the body has channels without `properties` and `defaultTags`. With those fields, it reports duplicate channels. It is unrelated to the Secrets API and also happens on `main`: [openhab/openhab-core#6149](https://github.com/openhab/openhab-core/issues/6149), with the fix [openhab/openhab-core#6150](https://github.com/openhab/openhab-core/pull/6150). The test created the Thing without channels, and then set the channel configuration with `PUT`.
