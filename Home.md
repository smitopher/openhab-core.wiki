> **AI-drafted:** Claude wrote these pages from my decisions and test results, and I reviewed them.

These pages describe the alpha of the openHAB Secrets API: phase 1 in openHAB core, the first REST endpoints and Main UI pages, and two secrets add-ons: local encryption, and OpenBao from phase 2.
The design is in the RFC [openhab/openhab-core#5990](https://github.com/openhab/openhab-core/issues/5990).

The alpha contains unmerged code. Do not use it for a production installation.

The beta follows when all five phases of the RFC are built. [Beta Criteria](Secrets-API-for-Maintainers#beta-criteria) lists them.

Download: [Secrets API alpha 6](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-6), a pre-release with archives for Linux, Windows and macOS. In alpha 6, the Main UI encrypts the passwords of Things and channels, and a new page manages the key. Local encryption needs no server and is the quickest way to try the alpha, so start with [Alpha Setup: Local Encryption](Secrets-Alpha-Local-Encryption). The OpenBao add-on is also installed, and you can delete it if you only want local encryption.

**Wanted: a tester with a Raspberry Pi.** We have no result from a Raspberry Pi or another arm64 Linux host yet.

| Page                                                            | For                                                                                |
| --------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| [Secrets API for Maintainers](Secrets-API-for-Maintainers)      | Reviewers: the pull request stack in core and add-ons, and how the alpha was built |
| [Alpha Setup: Local Encryption](Secrets-Alpha-Local-Encryption) | Testers: start here to encrypt passwords in the Main UI, without a server          |
| [Alpha Setup](Secrets-Alpha-Setup)                              | Testers: prerequisites, OpenBao, and the installation of the alpha                 |
| [Alpha Setup: Embedded Mode](Secrets-Alpha-Embedded-Mode)       | Testers: the alpha with its own OpenBao server, with no server to run              |
| [Alpha Runbook](Secrets-Alpha-Runbook)                          | Testers: the tests of the alpha, and what each test proves                         |
| [Alpha Examples](Secrets-Alpha-Examples)                        | Testers: references and commands to try                                            |
| [Why OpenBao](Secrets-Why-OpenBao)                              | Everyone: why OpenBao, and the two modes of the add-on                             |
