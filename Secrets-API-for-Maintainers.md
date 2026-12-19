> **AI-drafted:** Claude wrote this page from my decisions and test results, and I reviewed it.

This page is for reviewers.
It shows the pull requests of the Secrets API in the order that they build on each other, and it describes how the alpha test release was built from them.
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
  A2 --> B1 --> B2 --> B3 --> B4
  C1 --> C2
```

| PR | Branch                              | Change                                                         | Depends on | Status                      |
| -- | ----------------------------------- | -------------------------------------------------------------- | ---------- | --------------------------- |
| A1 | `secrets-a1-log-config-keys`        | Keep configuration values out of logs and the Thing status     | –          | Merged, #6065               |
| A2 | `secrets-a2-variable-resolver`      | Add the `VariableResolver` SPI to config.core                  | –          | In review, #6064            |
| C1 | `secrets-c1-derive-addon-types`     | Derive the add-on type lists from `AddonType`                  | –          | In review, #6067            |
| A3 | `secrets-a3-skip-reference-checks`  | Skip value checks for whole-value references                   | A2         | Done, opens after A2        |
| A4 | `secrets-a4-resolve-in-callback`    | Resolve effective configuration in `ThingHandlerCallback`      | A2         | Done, opens after A2        |
| A5 | `secrets-a5-framework-resolution`   | Use framework resolution in `BaseThingHandler`                 | A3, A4     | Done, opens after A3 and A4 |
| A6 | `secrets-a6-hold-pending-things`    | Hold Things until their references resolve                     | A5         | Done, opens after A5        |
| A7 | `secrets-a7-keep-references`        | Keep references when handlers save configuration               | A5         | Done, opens after A5        |
| A8 | `secrets-a8-channel-config-helpers` | Add channel configuration helpers                              | A5         | Done, opens after A5        |
| B1 | `secrets-b1-secrets-bundle`         | Add the `org.openhab.core.secrets` bundle with `SecretService` | A2         | Done, opens after A2        |
| B2 | `secrets-b2-systemd-creds`          | Add platform secure storage with `systemd-creds`               | B1         | Done, opens after B1        |
| B3 | `secrets-b3-pkcs11`                 | Add the `pkcs11` backend                                       | B2         | Done, opens after B2        |
| B4 | `secrets-b4-tpm-pin`                | Read the `pkcs11` PIN from a TPM-sealed credential             | B3         | Done, opens after B3        |
| C2 | `secrets-c2-secrets-addon-type`     | Add the `secrets` add-on type                                  | C1         | Done, opens after C1        |

The numbers are pull requests in `openhab/openhab-core`.
The branches with an open pull request start from `main`.
The other branches start from a local base that merges A2 and C1, because they need those changes before they are merged.

The B2 branch ends with the commit "Declare the platform secure storage service".
It adds `Provide-Capability` for `PlatformSecureStorage` to the `bnd.bnd` file of the secrets bundle.
Core registers that service without Declarative Services, so without the declaration an add-on that requires the service does not resolve.
B3 and B4 have this commit through a merge.

## Add-ons: `smitopher/openhab-addons`

| Branch                  | Change                                                          | Depends on | Status                          |
| ----------------------- | --------------------------------------------------------------- | ---------- | ------------------------------- |
| `secrets-openbao-addon` | Add the OpenBao secrets add-on `org.openhab.secrets.openbao`    | B1, B2, C2 | Done, opens after B1, B2 and C2 |
| `secrets-test-binding`  | Add `org.openhab.binding.secretstest`, a binding for tests only | A5–A8      | Not for a pull request          |

Both branches start from `openhab-addons` `main` at `89f990ef19`.

- **OpenBao add-on.** It registers a `SecretProvider` and an `EncryptionProvider` with the id `openbao`. `${SECRET:}` reads KV version 2, and `${ENCRYPTED:}` uses Transit with key derivation. It logs in with AppRole, and the platform secure storage seals its `secret_id`. It registers its providers itself, without service properties, because Declarative Services would publish its settings there, including a wrapping token.
- **Test binding.** Its Thing resolves a `secret` setting and goes online only when the SHA-256 of the result matches `expectedSha256`. It never shows the secret. A channel checks a secret in channel configuration, and a switch saves the resolved configuration back so that core must keep the reference.

Static analysis reports one error for the OpenBao add-on: `addon.xml` uses the type `secrets`, which the published schema does not know yet. The error goes away when C2 is merged and openhab.org publishes the new schema.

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

- **Core:** the branch `secrets-alpha-2` at `15dbb05d5`. It is `secrets-phase2-base` with B6 merged in, so it has all four backends.
- **Add-ons:** the OpenBao add-on at `8a912c8653`, and the test binding at `1a9c7f7cb7`.
- **Archives:** the same folder as a `.tar.gz` for Linux and as a `.zip` for Windows and macOS.
- **Image:** the Debian Dockerfile of openhab-docker, with the build argument `OPENHAB_URL` from the branch `secrets-alpha-test` of the fork `smitopher/openhab-docker`. It downloads the alpha `.zip` instead of a released one. The image adds the packages `opensc-pkcs11` and `ykcs11`, and labels mark it as an unofficial test build.

## What Was Tested

| Check                                                                 | Result                                                                         |
| --------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Unit tests of `config.core`, `thing` and `secrets` on the merged base | 247, 489 and 95 tests pass                                                     |
| Integration tests of `org.openhab.core.thing.tests`                   | 282 run, 0 failures, 5 skipped                                                 |
| OpenBao add-on                                                        | 81 tests pass. A separate test against a real OpenBao 2.7.3 dev server passes. |
| Test binding                                                          | 13 tests pass                                                                  |
| Alpha on Linux with a virtual TPM                                     | All 14 tests of the [runbook](Secrets-Alpha-Runbook) pass                      |
| Alpha on Linux with a physical TPM                                    | 13 of the 14 runbook tests pass. One test needs the UI and did not run.        |

The first run was in a Hyper-V VM with a virtual TPM.
The second run was on a mini PC with an Intel firmware TPM (PTT) and Secure Boot off, next to a production openHAB 5.3.0.M6 on the same host.
The production instance kept running, with the same process, through the installation, the tests and four restarts of the alpha.
The test that did not run, "Saving keeps the reference", needs a Thing that the UI creates. It passed in the VM.
B2 has now run on a physical TPM. B3 and B4 still need a run with a hardware token before their pull requests open.

## Found During the Tests

- **Creating a Thing through REST.** `POST /rest/things` returns HTTP 500 with a `NullPointerException` when the body has channels without `properties` and `defaultTags`. With those fields, it reports duplicate channels. It looks unrelated to the Secrets API, but nobody checked `main` for it yet. The test created the Thing without channels, and then set the channel configuration with `PUT`.
