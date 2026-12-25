> **AI-drafted:** Claude wrote these pages from my decisions and test results, and I reviewed them.

These pages describe the alpha of the openHAB Secrets API: phase 1 and the built-in encryption in openHAB core, the first REST endpoints and Main UI pages, and the OpenBao add-on.
The design is in the RFC [openhab/openhab-core#5990](https://github.com/openhab/openhab-core/issues/5990).

The alpha contains unmerged code. Do not use it for a production installation.

The beta follows when all five phases of the RFC are built. [Beta Criteria](Secrets-API-for-Maintainers#beta-criteria) lists them.

Download: [Secrets API alpha 9](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-9), a pre-release with archives for Linux, Windows and macOS. From alpha 9, openHAB encrypts the passwords of Things and channels by itself, so start with [Built-In Encryption](Secrets-Alpha-Built-In-Encryption). For advanced users, OpenBao also stores secrets: openHAB runs the server in [Embedded Mode](Secrets-Alpha-Embedded-Mode), or uses [Your Own OpenBao Server](Secrets-Alpha-External-OpenBao).

**Wanted: a tester with a Raspberry Pi.** We have no result from a Raspberry Pi or another arm64 Linux host yet. The built-in encryption needs no extra hardware.

| Page                                                                   | For                                                                                |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| [Secrets API for Maintainers](Secrets-API-for-Maintainers)             | Reviewers: the pull request stack in core and add-ons, and how the alpha was built |
| [Built-In Encryption](Secrets-Alpha-Built-In-Encryption)               | Testers: start here to encrypt passwords, without an add-on or special hardware    |
| [Move From Local Encryption](Secrets-Alpha-Local-Encryption)           | Testers of alpha 5 to 8: move from the retired add-on to the built-in encryption   |
| [Alpha Setup](Secrets-Alpha-Setup)                                     | Testers: Linux with a TPM, and OpenBao                                             |
| [YubiKey, PKCS#11 and Docker](Secrets-Alpha-Setup-PKCS11)              | Testers: protect the key with a YubiKey or another token                           |
| [Alpha Setup: Embedded Mode](Secrets-Alpha-Embedded-Mode)              | Testers: the alpha with its own OpenBao server, with no server to run              |
| [Alpha Setup: Your Own OpenBao Server](Secrets-Alpha-External-OpenBao) | Testers: connect the alpha to an OpenBao server that you manage                    |
| [Alpha Runbook](Secrets-Alpha-Runbook)                                 | Testers: the tests of the alpha, and what each test proves                         |
| [Alpha Examples](Secrets-Alpha-Examples)                               | Testers: references and commands to try                                            |
| [Why OpenBao](Secrets-Why-OpenBao)                                     | Everyone: why OpenBao, and the two modes of the add-on                             |
