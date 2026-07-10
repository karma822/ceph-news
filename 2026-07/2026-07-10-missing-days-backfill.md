# Ceph News Missing-Days Backfill - 2026-07-10

## Missing days confirmed

The July `ceph-news` repo currently contains Seoul-local daily reports for:

- 2026-07-01
- 2026-07-03
- 2026-07-04

That leaves these report dates missing before today's expected reporting window:

- 2026-07-02
- 2026-07-05
- 2026-07-06
- 2026-07-07
- 2026-07-08
- 2026-07-09

This note aggregates those six missed days instead of recreating six separate daily markdown files.

## Backfilled summary

Across those six missing Seoul-local days, I found:

- **16 Ceph-labeled Gmail messages**
- **128 `ceph/ceph` commits**

The data was rebuilt by re-running message-level Gmail searches and GitHub commit fetches, then filtering both sources to the exact Asia/Seoul calendar day for each missed date.

Counts by missed day:

- 2026-07-02: 1 email, 47 commits
- 2026-07-05: 1 email, 9 commits
- 2026-07-06: 1 email, 17 commits
- 2026-07-07: 3 emails, 13 commits
- 2026-07-08: 5 emails, 17 commits
- 2026-07-09: 5 emails, 25 commits

Main email themes:

- **`squid 19.2.5 QE validation status`** and reply variants were the most persistent mailbox thread across the gap, with **6 messages** on 2026-07-08 and 2026-07-09 split between `ceph-users` and `dev`.
- **Operational cluster questions** stayed active through **`Adding and removing monitors/Impact on consuming systems`** on 2026-07-08 and the **nearfull OSD expansion** thread that appeared on 2026-07-02 and 2026-07-05.
- **Infrastructure and lab health** showed up on 2026-07-06 and 2026-07-07 through the **`The Sepia lab Is down`** thread.
- A fresh operator signal appeared on 2026-07-09 with **`Performance issue after tentacle upgrade`**.

Main GitHub themes:

- **Dashboard and manager work led the gap window.** Commit messages tagged `mgr` or `dashboard` appeared heavily across the missing days, especially around **NVMe-oF workflow**, **cephadm**, and **UI fixes**.
- **Support and operator-facing tooling stayed busy** through RGW, SMB, docs, QA, and monitoring-related changes rather than a single narrow subsystem burst.
- **Correctness and recovery work continued** in lower volume through items like the **Crimson backfill deadlock fix**, **CyanStore boot fix**, and multiple cephadm/node-proxy reliability patches.

## Day-by-day notes

### 2026-07-02

- Mail traffic was minimal: one reply in **`An issue during expanding an cluster - one osd getting close to nearfull`**.
- Development activity was the heaviest of the missing window with **47 commits**.
- The strongest code signals were **mirroring checkpoints**, **dedup limits**, **SMB/RGW support**, **NVMe-oF dashboard work**, and lower-level platform updates like the **RISC-V CRC32C scratch-register fix**.

### 2026-07-05

- The mailbox again had only one message, another reply in the **nearfull OSD expansion** thread.
- GitHub activity was comparatively light at **9 commits**, but still included meaningful correctness work.
- The biggest implementation signal was **`crimson/osd: fix backfill deadlock when only drop operations remain`**, alongside a balancer upmap-underfull scan merge and several infrastructure merges.

### 2026-07-06

- The only Ceph-labeled email was **`The Sepia lab Is down`**, making lab availability the clearest human-facing issue for the day.
- Development focused strongly on **dashboard and NVMe-oF** workflow updates, plus a batch of **cephadm/NFS** related merges.
- This was a moderate-volume code day at **17 commits**, driven more by operator and admin workflow than by broad core-storage churn.

### 2026-07-07

- Email traffic split between **Sepia lab follow-up** and **`umbrella 21.1.0 RC QE validation status`**.
- The code side mixed **QA hardening**, **dashboard fixes**, and **Crimson recovery work**.
- The most concrete implementation items were the **cephadm `sshd` unit-name fix**, the **RBD valgrind suite pin**, and **`crimson/osd: fix CyanStore boot with crimson OSD`**.

### 2026-07-08

- The mailbox centered on two themes: **monitor membership impact on clients** and continued **Squid 19.2.5 QE validation** discussion.
- GitHub activity stayed active at **17 commits**, with visible work in **cephadm**, **SMB**, **docs**, **dashboard**, and **BlueStore perf/metrics**.
- This was a broad maintenance day rather than a single feature spike.

### 2026-07-09

- The mailbox was dominated by **Squid 19.2.5 QE validation** follow-up, plus one new operator report: **`Performance issue after tentacle upgrade`**.
- Code activity rebounded to **25 commits** with steady cephadm, docs, dashboard, QA, and Crimson-adjacent work.
- High-signal items included the **SMB test workaround pin**, **node-proxy and unknown-daemon-state fixes**, **RBD mirror resync documentation**, and the **dashboard Angular 19.2.x** merge.

## Source items used

### Backfilled message titles by day

#### 2026-07-02

- [ceph-users] Re: An issue during expanding an cluster - one osd getting close to nearfull

#### 2026-07-05

- [ceph-users] Re: An issue during expanding an cluster - one osd getting close to nearfull

#### 2026-07-06

- The Sepia lab Is down

#### 2026-07-07

- Re: [sepia] Re: The Sepia lab Is down
- [ceph-users] Re: umbrella 21.1.0 RC QE validation status
- Re: [ceph-users] umbrella 21.1.0 RC QE validation status

#### 2026-07-08

- [ceph-users] Re: Adding and removing monitors/Impact on consuming systems
- [ceph-users] Re: Adding and removing monitors/Impact on consuming systems
- [ceph-users] Adding and removing monitors/Impact on consuming systems
- Re: [ceph-users] Re: squid 19.2.5 QE validation status
- [ceph-users] Re: squid 19.2.5 QE validation status

#### 2026-07-09

- Re:  [ceph-users] squid 19.2.5 QE validation status
- [ceph-users] Re: squid 19.2.5 QE validation status
- [ceph-users] Performance issue after tentacle upgrade
- Re: [ceph-users] Re: squid 19.2.5 QE validation status
- [ceph-users] Re: squid 19.2.5 QE validation status

### Commit SHAs by day

#### 2026-07-02

- 7c49869645fb6cdb104eeb286bef1adaffa45528
- 76df7a90b27dddcfb888d7008348f811a4ae50e7
- a8e42b9ba080985a429ef349625ed8553434abfb
- a81255e16ffdd1c15ea3ee1a42d3173c24b65077
- c1a672751dc1e50a852488b27487e62250e480d5
- 0338ed302a8c09155d221d2a98516dfdc053fcf5
- bb9c1fde9f93e8f31d512dd13482da552b2ed52d
- fb357cb4c49b515ad619f943d7615cf0fdbe5bf2
- d0607df42451e050981faf17b15794b334951655
- c80f90324ed09eabe02a97d7096093cb45de3416
- fe7fa7b0761720181cf8735ac7b5f17080c1d8a7
- 12bd34d69ac7e136d14d25ea274e99727b559870
- c64fe9636514d9e9b1c286a0b21b84569e266067
- 37163436cc87a2be691202bb565c7b5007df026f
- 0a394ef438abd0248d078ea72e8ae5ce4f3d5e84
- 959bc2eb07cacf70a4da09170e1c9bbed4b9423f
- aba8698e961da03384c9493cd74e46e368d4c38b
- be324304db45f37d3a4027ab568c5010003ef486
- 5dd6807e3187ba6792f69736b5e4d396832b1686
- ae0567e98a545f13b0c47c4b0e54220cf21e6eb5
- 04207ca6dcfc86c51845912848d9cbf1a7cb87d0
- 6bb07c6e5393daeb72fe0cf3832955721e7b4b18
- 0514014687defceb1805c5ca7c628d6de968a518
- aa8f05400de764e9f1b8b3d65d871a665cd922ed
- 3b9dfd04eb04d6af459678da47e3594288cd5c93
- 277b3624395e53b1617cb1d67120b668dc1bccb1
- 897471b6321fff4a3909c6e13873a06e7bcfb5d8
- 76f7f46dbbaa41fee4fe41db77983ef0b4a44f5c
- 7edbd7c61d24359bddb4884d7a31ff85d51926ef
- b1345f257619a654cf0b955511f3883d8e95bd67
- 7240994bf53deabdfaf137a74cf886693682f4e9
- 8a336b6718b23fb7da6c5a94544f9d90e3f1518d
- e125c4746696b4bf432f0f00ee6d3e698b1c451b
- 8664e52d4b2f0b2245fc6f18403817dfe652f4f2
- eb595fbad587e4142e0270899e3cc215b2452dc4
- 64fe83f2f4ed8fa549e0af26d044494e9652b606
- c7fddec189e8c6eac08820b73ce44dbd795a28ae
- e246fad552854cdc942485047b6c9112524a9229
- 047bbbf863032c76532cc51eadd5368189a8b146
- 705d865ae77f4d3e80a9d3da3281ba6a824d7f29
- 708d79cd5cb5441df310968f7d63abdf6765a89f
- 66b1546825310225ed1db658343b495307aeb6ff
- 1c1eacc32730dae5331169d6a83ddb2adeb57bf4
- aa70e125320530ceb0c80f000b6b01aed0319571
- 52fa867b680fb5dd4592c4e7b7ca6be7c55376ac
- c20ba110400d0e6bc53a221701ba81befdfc5290
- a0c37e5c723292a29c2aaa4bbc5c838b3e30aa70

#### 2026-07-05

- 5bc195949ab4a82c5de4ac1416f6270df90f9a31
- f64896d83858425084057e33c1e9beeb5209d653
- 5be3fa605fb3c05457af87b5a0a1ff6bec7862c8
- 73d7c9cc9bd77af86bf25e46136b48ad6cc2ae0c
- 30b846988eec96fbd34eac2f642fc7b002853f5b
- 6503cfbbba905df32754145c1231a6a680c8b5b2
- 1299bc382b67788f9c9be08fd502431737b3b6d9
- bc6ebfff7985bb53433fc5a81ebc7ec459d908a9
- a73267fe1cbf2c1eaf7921616d5ca2d114a8b0b3

#### 2026-07-06

- f6d0164a05580cf71d74e5e11fcb7a1b21e595be
- 4ac6a8298f5cbd37b92acc554e9467c3bb16a6af
- 5937363e433a94c9e9600bb510c2a6fbcb2e9998
- e3a65dcfd48e2ed4f5d6650b2856ab6882de83c9
- 8d6d1a1f5cf184410092c768faac3530a0b1e4eb
- 9d5142ea08c0f4a71709aa410aa23b2ff2666bbe
- 33f581672635a841cf3718f8845cd52806e99f93
- e3b03eba03afacb0b4705aa044e64374c490e040
- 881185d52c95888fe902dc7fbcb1de48b069a4a7
- ae0cfd0d43dd6046e5ac95c5d0dc646bcd81ddbe
- d5922477baabea11f7616b546e31931927d6e675
- 6573766548a1d020b1414bb9e4944f7b6bf695a0
- 6aa58ca1eca9d15febe4f1cbbd4d1004e35015ea
- 0a3d6e3e34bd0d3bbe2d59d08eab0c48a2c93412
- 8dafeeb22e5c7d2ea6cc4e52c91ac780ae9194fe
- 4598137a817767f9698da5af4b6b1fabc023c362
- 274fa2e27cbf2625efe5efdf21a5bc533273f963

#### 2026-07-07

- d5e9cf5e527c65fc833f6998fe5daafa11c39f6c
- 7b2217caf3c720ca058e3525276d8b6e205fcacb
- d7f2fba919b3eb8b5324a7e63aeedbf8bf7a050c
- 75c4e2897f03240d64efca1d6b95abfd8b799dac
- c6dafdc553c59be53afffe85fbf4aee66aa3c4ec
- 1cbf39b594e32535eae505e5c5d8168af58bff42
- 9899e7bfebd57fd74946a49e23f41080b66a06a8
- 3ceee3ad3ffcbac4ded9da2060633d7bec0ea39a
- 045ec191a8916e6a8a2155a692c58f04b4ef301b
- 6c89866b534a380fe99e2e0eae5e4b904f6e6da8
- dd7b7812d3ba1d86bb3bd78632a706d4f10f5498
- dd126cee8c4e9561bc613821cd4beabef4fe88f8
- d73bf27fa9fe8fb26158c5d3a983b513755c01d0

#### 2026-07-08

- a4d69dc20c0a2c0d3205bf79e54d236fa32a6005
- b4363bb25e2f7c06193b1d7701adb5cc607916f1
- 77356f1f789ea916d18b9a32b588d06449564eaf
- d5b730736f58c232f6b314ece7815e3246f76055
- 24d9c936f053de265b7b6b3436aac0a2acd3e494
- 95b56b2a43a4876fd030c1146a1977fb6fc61689
- 9e8d7ef6118065ffae1fedb935d1398628c52a49
- c08f25ee539d67a30049387653bd218a1c3e2b64
- 7c55b8066903acf715aeead03e4b8b3f3aa3e070
- 27060dccdf1cf9fd5958e0d78d1c0565a3bc4439
- d0dc93a22eb05f06272e8a104f1c1efeae1add25
- 83f218a9096cb4e8e6d034be2e88f4720071bcfa
- fcbbca8949a97aa73bf59f318acd449f103b415c
- 84881e99f0756fbd6f69ef604ce6ecf5ef660d6c
- 13383ddfa2592ac6bb5150dca691b5ccc5f4c0d8
- 387871c86d7c5d6f603da872f0d29feb0c359f07
- d91fba350bd893b87067d4e4b459908f89877848

#### 2026-07-09

- ce5ceabfae51ea7f1d2168fbdc982521d3766584
- 5b2aee80a79c83f8d223286b1ead2934e119ccd1
- d899c9fd7d80cac571d22a25212102ddc6cd8613
- 368ecc5d0534c6082911606cc5d9497b225cc033
- a46915de23c5fbfed7fa26c96d9dc0a8a1763189
- 84f94f092c114acb56fa042b97f8cf32e598ee79
- e06a677f131081fca7028dde3e163a9a344a930f
- bb59fd9b18f88d3b2fd70d2c1fcb04b6976e1c79
- d80a038a00fa6e405a3df2ec66f7fdd303a4370c
- 7071fdcabed8c61cd1327aa25256a6fcb12d49ad
- 392f520d2f05dc1105d6358f7be95843c800e5fa
- e56e144187c3804ede8c24a690d8c9c5893b4479
- cfe7cfb8a728bf580525d76a5fef1b10609b1379
- 4b6a4a69df5ed55262e58facb511c9eadc97a928
- 1f2dc5fbd6727a76dd59ae057de4b9771607e79e
- abfa3f8988a179df6b6cd4bc83ead72639bc4521
- 8a73bcfecc45e1c488c5a6966b77a5bdc318bbbb
- 458deaec5814b1cc20d8b651737ed01c0a77579c
- 1430b8855352b4d682e1186005861f18e9eb7e45
- 3ab380f6f8435095cca2c67464c5ca6f06fee81c
- 3a099061cff4223a9291d394719cc57fafa6654b
- e8639cc9d4960cbe2a5bbdbf97a673b827c6bde9
- 17f994f1c229c0aed204931a5a0dc66ef2ad9b0b
- 1ecc86bc7c408076bf015d0e89963145ba2582a9
- b70badedfd05fb002279315b7610c41f03e0e855
