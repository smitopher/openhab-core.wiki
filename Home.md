> **AI-drafted:** Claude wrote these pages from my decisions and test results, and I reviewed them.

These pages describe the alpha of the openHAB Secrets API: phase 1 in openHAB core, and the OpenBao secrets add-on from phase 2.
The design is in the RFC [openhab/openhab-core#5990](https://github.com/openhab/openhab-core/issues/5990).

The alpha contains unmerged code. Do not use it for a production installation.

The beta follows when all five phases of the RFC are built. [Beta Criteria](Secrets-API-for-Maintainers#beta-criteria) lists them.

Download: [Secrets API alpha 3](https://github.com/smitopher/openhab-core/releases/tag/secrets-alpha-3), a pre-release with archives for Linux, Windows and macOS. Alpha 3 adds embedded mode to the OpenBao add-on, in which openHAB runs its own OpenBao server.

| Page                                                       | For                                                                                |
| ---------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| [Secrets API for Maintainers](Secrets-API-for-Maintainers) | Reviewers: the pull request stack in core and add-ons, and how the alpha was built |
| [Alpha Setup](Secrets-Alpha-Setup)                         | Testers: prerequisites, OpenBao, and the installation of the alpha                 |
| [Alpha Setup: Embedded Mode](Secrets-Alpha-Embedded-Mode)  | Testers: the alpha with its own OpenBao server, with no server to run              |
| [Alpha Runbook](Secrets-Alpha-Runbook)                     | Testers: the tests of the alpha, and what each test proves                         |
| [Alpha Examples](Secrets-Alpha-Examples)                   | Testers: references and commands to try                                            |
| [Why OpenBao](Secrets-Why-OpenBao)                         | Everyone: why OpenBao, and the two modes of the add-on                             |
