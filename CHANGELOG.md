# Changelog


## [3.2.1] - 2026-12-11


## [3.2.0] - 2026-11-15

### Bug Fixes

- Update kube & k8s ([25d2163](https://github.com/davidB/kubectl-view-allocations/commit/25d2163123c13959dc5aacc2e7353f59d37cc3a5))
- Show `(-)` instead of `NaN%` when allocatable is zero ([8b04d6e](https://github.com/davidB/kubectl-view-allocations/commit/8b04d6ed95648538e7c610e6a71b91e571d91483))

### Features

- Report DRA devices under the extended resource name of their DeviceClass ([809367e](https://github.com/davidB/kubectl-view-allocations/commit/809367ef754c52c1fff505487cba29e224b95a7c))
- Add `claim` level to `--group-by` for DRA ResourceClaims ([f004d72](https://github.com/davidB/kubectl-view-allocations/commit/f004d7269d8aa163e279119afb44e6547e2b6c2c))
- Report devices from Dynamic Resource Allocation (DRA) ([893379d](https://github.com/davidB/kubectl-view-allocations/commit/893379d59d535b1547c288aebf7a14d553695773))
- Add `--pod-with-namespace` to display pods as `namespace/pod` ([b5f8d6e](https://github.com/davidB/kubectl-view-allocations/commit/b5f8d6eb0d37c73628838a07cda6ce48e0fb0da4))


## [3.1.0] - 2026-09-05

### Bug Fixes

- Update ([d6f37f6](https://github.com/davidB/kubectl-view-allocations/commit/d6f37f65e0b0fb32079735c9c76c322fca57b7a6))

### Documentation

- Document cordoned-node taint caveat for --ignore-taints ([2a3af6f](https://github.com/davidB/kubectl-view-allocations/commit/2a3af6fd4885b9ce16408f6c57fb9b5db1e2f50f))

### Features

- Add windows/amd64 release build and krew platform entry ([42102cf](https://github.com/davidB/kubectl-view-allocations/commit/42102cf13e5be8648359c0c82d8f08c44befb4de))
- Add json output format (-o json) ([3cb65d6](https://github.com/davidB/kubectl-view-allocations/commit/3cb65d6883ce1de8b10a1e6ee416600022f98f68))


## [3.0.2] - 2026-07-06

### Dependencies

- Bump kube from 3.1.0 to 4.0.0 ([36d2ef7](https://github.com/davidB/kubectl-view-allocations/commit/36d2ef7a91b4a545c5de1847d57a30759286d011))
- Bump itertools from 0.14.0 to 0.15.0 (#344) ([ac1e9a5](https://github.com/davidB/kubectl-view-allocations/commit/ac1e9a56ba38eaa9891f431559af999e323bca5d))


## [3.0.1] - 2026-06-06

### Refactoring

- [**breaking**] Shrink public API surface, add #[non_exhaustive] ([1bf24d6](https://github.com/davidB/kubectl-view-allocations/commit/1bf24d6deec76dcc3d7c810000a3c68181da20b3))
- Split lib.rs into modules, fix async, rename enums, harden CSV ([873b50d](https://github.com/davidB/kubectl-view-allocations/commit/873b50dbf7676d8275f96a6880ee165cb38b43f7))


## [2.0.0] - 2026-06-06

### Bug Fixes

- Update ([7447c2a](https://github.com/davidB/kubectl-view-allocations/commit/7447c2a5af99de23ddf0ce267f3ceae0b5252989))

### Documentation

- Update and rework README & SKILL ([0486caa](https://github.com/davidB/kubectl-view-allocations/commit/0486caa1d4c071cfe101d49102db6bd4e65fb724))

### Features

- Add multi-column local sibling sort via --sort ([50bf067](https://github.com/davidB/kubectl-view-allocations/commit/50bf067addb0484a82d10648c0568bc57ba04d73))
- Add kubectl-view-allocations AI coding skill (#333) ([847843e](https://github.com/davidB/kubectl-view-allocations/commit/847843ebd2f3bc056184ef9fe5234f86ae328df0))

### Refactoring

- Rename .mise.toml into mise.toml ([66117db](https://github.com/davidB/kubectl-view-allocations/commit/66117db325f3daff88d56d69d88ae29079787d1f))
- Format ([259773d](https://github.com/davidB/kubectl-view-allocations/commit/259773de8a3514549dc65437fcd25a9c0ea4afb8))


## [1.1.1] - 2026-04-27

### Bug Fixes

- Update ([0ea4550](https://github.com/davidB/kubectl-view-allocations/commit/0ea455008de7454353d7b8f983a9fd202b10efd2))
- Update ([055f657](https://github.com/davidB/kubectl-view-allocations/commit/055f6574a3fa919b30547ced22e7387837379c76))

### Dependencies

- Bump kube from 3.0.1 to 3.1.0 (#330) ([438106e](https://github.com/davidB/kubectl-view-allocations/commit/438106eb13432fbb9683f494240ac16fc05f7d3d))
- Bump k8s-openapi from 0.27.0 to 0.27.1 (#329) ([dc1b955](https://github.com/davidB/kubectl-view-allocations/commit/dc1b9555a3cbc966ed5a4f59e7557426e783a3b7))
- Bump clap from 4.5.60 to 4.6.0 (#328) ([c7d5ac2](https://github.com/davidB/kubectl-view-allocations/commit/c7d5ac2701134cb777d07a71b2bf7c865c747720))
- Bump tracing-subscriber from 0.3.22 to 0.3.23 (#327) ([683df1e](https://github.com/davidB/kubectl-view-allocations/commit/683df1e5754e2c003771d72f6acc81f497a546b0))
- Bump rajatjindal/krew-release-bot from 0.0.50 to 0.0.51 (#326) ([a246878](https://github.com/davidB/kubectl-view-allocations/commit/a24687850e192c7b30ff5e20ae263cb121702069))
- Bump tokio from 1.49.0 to 1.50.0 (#325) ([5664774](https://github.com/davidB/kubectl-view-allocations/commit/5664774860a0945e6241fc18ecdf69f953dbc3f6))
- Bump jdx/mise-action from 3 to 4 (#324) ([fbe7ebc](https://github.com/davidB/kubectl-view-allocations/commit/fbe7ebca876caa08e79aa246a310c5593daa5f16))
## [1.1.0] - 2026-03-02

### Dependencies

- Update rust & dependencies (#323) ([448d317](https://github.com/davidB/kubectl-view-allocations/commit/448d317aaedc948bffb991e5cfd0c23c2e00e08a))
- Bump rajatjindal/krew-release-bot from 0.0.47 to 0.0.50 (#318) ([b912b15](https://github.com/davidB/kubectl-view-allocations/commit/b912b159953146489b087d2634fdf99b69155964))
- Bump futures from 0.3.31 to 0.3.32 (#319) ([18119f9](https://github.com/davidB/kubectl-view-allocations/commit/18119f9634c2c4169184411f7b2651ecae24f2d8))
- Bump anyhow from 1.0.100 to 1.0.102 (#320) ([817c8da](https://github.com/davidB/kubectl-view-allocations/commit/817c8dabdd90a6936e1630d35c28b6be9de989e7))
- Bump clap from 4.5.56 to 4.5.60 (#321) ([2f00ca3](https://github.com/davidB/kubectl-view-allocations/commit/2f00ca3f7f7e82c7cf2e51974fcb4b40121c28ba))
- Bump serde_json from 1.0.148 to 1.0.149 (#322) ([f3f70d8](https://github.com/davidB/kubectl-view-allocations/commit/f3f70d85124429ff376073d2bf24967cd6cee4a5))
- Bump chrono from 0.4.42 to 0.4.43 (#313) ([673c1e1](https://github.com/davidB/kubectl-view-allocations/commit/673c1e1bb2b42a02b9d96e33a5f57fd98d252856))
- Bump clap from 4.5.53 to 4.5.56 (#315) ([b8e6f1a](https://github.com/davidB/kubectl-view-allocations/commit/b8e6f1a2c80e5fa256db98c117ba032ec9ee5148))
- Bump tokio from 1.48.0 to 1.49.0 (#316) ([775d53f](https://github.com/davidB/kubectl-view-allocations/commit/775d53f97358627175cf6d0f3a35f46e77e8e31a))
- Bump thiserror from 2.0.17 to 2.0.18 (#317) ([0d40e72](https://github.com/davidB/kubectl-view-allocations/commit/0d40e7226f2654054a9f849518bf9f869f450e31))
- Bump k8s-openapi from 0.26.0 to 0.26.1 (#311) ([07b32c8](https://github.com/davidB/kubectl-view-allocations/commit/07b32c857fa0bf12e1297397900b0e905fe8d34c))
- Bump tracing from 0.1.43 to 0.1.44 (#310) ([96cae7f](https://github.com/davidB/kubectl-view-allocations/commit/96cae7f2a7b88dbf328ed2aad8672c6541d3b875))
- Bump serde_json from 1.0.145 to 1.0.148 (#312) ([b87d3aa](https://github.com/davidB/kubectl-view-allocations/commit/b87d3aa9d6d87a3d506033fc0ec28d597e65f402))
- Bump tracing-subscriber from 0.3.20 to 0.3.22 (#305) ([00d81d7](https://github.com/davidB/kubectl-view-allocations/commit/00d81d74ec3f71fa3801f7f0114998149e4a1cbc))
- Bump clap from 4.5.51 to 4.5.53 (#306) ([c55aa46](https://github.com/davidB/kubectl-view-allocations/commit/c55aa464edf8163250dfb733315d45725ca5d3a9))
- Bump tracing from 0.1.41 to 0.1.43 (#307) ([72b5725](https://github.com/davidB/kubectl-view-allocations/commit/72b57256d951582d45f9cc6a29bb9a8fc20888a7))
- Bump actions/checkout from 5 to 6 (#308) ([2c59a18](https://github.com/davidB/kubectl-view-allocations/commit/2c59a185d93d57b52e645496c682284434e6a3f4))
- Bump clap from 4.5.48 to 4.5.51 ([4b604bd](https://github.com/davidB/kubectl-view-allocations/commit/4b604bd49dffcdabef1ebcafa4362763d7f2e204))
- Bump tokio from 1.47.1 to 1.48.0 ([fec11fa](https://github.com/davidB/kubectl-view-allocations/commit/fec11fa478155da89d7d5d1a51ddda842872712f))
- Bump serde from 1.0.226 to 1.0.228 ([0d10be9](https://github.com/davidB/kubectl-view-allocations/commit/0d10be91ae38b232407a799b13438de9fc67cda1))
- Bump thiserror from 2.0.16 to 2.0.17 ([52ae5d3](https://github.com/davidB/kubectl-view-allocations/commit/52ae5d3e4226117f322c8182329652e0f3fc3280))
- Bump anyhow from 1.0.99 to 1.0.100 ([6b3bc0f](https://github.com/davidB/kubectl-view-allocations/commit/6b3bc0f4e99f50ff8304ca197c249932820c8ae0))
- Bump serde from 1.0.225 to 1.0.226 ([9d193bc](https://github.com/davidB/kubectl-view-allocations/commit/9d193bc73aecb2af5e45d0c5f3c326e6209f4507))
- Bump clap from 4.5.47 to 4.5.48 ([cf534c4](https://github.com/davidB/kubectl-view-allocations/commit/cf534c4f5831f10a2a7b59419d1e4ac67fd8af21))

### Features

- [**breaking**] Adds a new --ignore-taints parameter, and filter out tainted node by default (#309) ([2699d19](https://github.com/davidB/kubectl-view-allocations/commit/2699d19d7dd77dd6c41e720a87386b58c9935e7e))
## [1.0.0] - 2025-09-17

### Dependencies

- Bump k8s-openapi (in sync with kube) ([11814ed](https://github.com/davidB/kubectl-view-allocations/commit/11814ed8be12950ad8eac9bb49bb389d8aab557f))
- Bump kube from 1.1.0 to 2.0.1 ([57a6eaf](https://github.com/davidB/kubectl-view-allocations/commit/57a6eafada9726755caa153b14b878c5b87e2b63))
- Bump chrono from 0.4.41 to 0.4.42 ([b562eb1](https://github.com/davidB/kubectl-view-allocations/commit/b562eb1451bf677af16f3e5b05bf091eece081d0))
- Bump serde_json from 1.0.143 to 1.0.145 ([1dc5cd1](https://github.com/davidB/kubectl-view-allocations/commit/1dc5cd13b230446185ed04babeb219da9fd8d69c))
- Bump clap from 4.5.46 to 4.5.47 ([3b7a2a9](https://github.com/davidB/kubectl-view-allocations/commit/3b7a2a9cf5b379381a0452a2debe7e41cdfb3315))
- Bump clap from 4.5.45 to 4.5.46 ([b7db6f6](https://github.com/davidB/kubectl-view-allocations/commit/b7db6f618df29d5625965be65378a4ddba7c9828))
- Bump tracing-subscriber from 0.3.19 to 0.3.20 ([3b22e00](https://github.com/davidB/kubectl-view-allocations/commit/3b22e005ed728ff64ef46f9897d7a82b64208187))
- Bump jdx/mise-action from 2 to 3 ([6158dc4](https://github.com/davidB/kubectl-view-allocations/commit/6158dc41d519964b2031884361226c971b644bff))
- Bump serde_json from 1.0.142 to 1.0.143 ([53789f2](https://github.com/davidB/kubectl-view-allocations/commit/53789f2e7554e4affd22ec41981ba7ed5fdd90de))
- Bump thiserror from 2.0.15 to 2.0.16 ([7e4016c](https://github.com/davidB/kubectl-view-allocations/commit/7e4016cf21f569b5be0785d2015094ba14dc6388))
- Bump thiserror from 2.0.14 to 2.0.15 ([f30c72d](https://github.com/davidB/kubectl-view-allocations/commit/f30c72db4caa540deefea70620064dadea6b4346))
- Bump actions/checkout from 4 to 5 ([3cdcad2](https://github.com/davidB/kubectl-view-allocations/commit/3cdcad2559e892ffda9eef498964fbe5de52062c))
## [0.23.1] - 2025-07-29

### Documentation

- Update CHANGELOG & BOM ([8fee050](https://github.com/davidB/kubectl-view-allocations/commit/8fee05029b59570470e054880a16b173b0895560))
## [0.23.0] - 2025-07-29

### Dependencies

- Bump tokio from 1.46.1 to 1.47.0 ([1495768](https://github.com/davidB/kubectl-view-allocations/commit/14957689f898441f8231365eacf03356c73c8a75))
- Bump serde_json from 1.0.140 to 1.0.141 ([35513af](https://github.com/davidB/kubectl-view-allocations/commit/35513afab193e428b87a5956422ca4944992ca0e))
- Bump clap from 4.5.40 to 4.5.41 ([45fa2d2](https://github.com/davidB/kubectl-view-allocations/commit/45fa2d294f6ad21c8a84cc9020d06f5400e6461a))
- Bump tokio from 1.45.1 to 1.46.1 ([5577762](https://github.com/davidB/kubectl-view-allocations/commit/55777629d18c187da0c202922bf3717220f079ea))

### Features

- Add flag `--kubeconfig` to set the path to kubeconfig file ([d7f46fa](https://github.com/davidB/kubectl-view-allocations/commit/d7f46fa14213f352818cf01f76fff0f1740c1dbe))
## [0.22.1] - 2025-06-25

### Bug Fixes

- Fix: fix conflict between `--accept-invalid-certs` (from cli args) and
`insecure-skip-tls-verify: true` (from kubeconfig)

FIX 275 ([aa92144](https://github.com/davidB/kubectl-view-allocations/commit/aa92144499a31a4e117cd0345b3c1d51cef1d4c0))

### Dependencies

- Update dependencies ([8f15d83](https://github.com/davidB/kubectl-view-allocations/commit/8f15d8385b576dd75b10ab75412943017c67c10e))
## [0.22.0] - 2025-06-16

### Bug Fixes

- Apply some clippy suggestion ([282ff86](https://github.com/davidB/kubectl-view-allocations/commit/282ff863a64f7cc4e06c276a0f4f1bf7dd53ff85))

### Dependencies

- Bump clap from 4.5.39 to 4.5.40 ([ae09979](https://github.com/davidB/kubectl-view-allocations/commit/ae09979246a00c0045ec2a8f201f2a292bd11de1))

### Documentation

- Update cli's help ([9838202](https://github.com/davidB/kubectl-view-allocations/commit/98382022ddf6ba070164425ba9a19bbfd9e4d648))

### Refactoring

- Call `list` concurrently on every Pod's api ([317d16d](https://github.com/davidB/kubectl-view-allocations/commit/317d16d8b798c5aa65e7f0f233b585ec92dbf26c))
## [0.21.2] - 2025-06-03

### Dependencies

- Bump kube from 0.99.0 to 1.1.0 ([495b091](https://github.com/davidB/kubectl-view-allocations/commit/495b091ed4b0abf82d656db4a6431532a1eb2c8b))
- Bump color-eyre from 0.6.4 to 0.6.5 ([a57fbee](https://github.com/davidB/kubectl-view-allocations/commit/a57fbeeb10ab088f6490fe5bb24fea104bae19c0))
- Bump tokio from 1.45.0 to 1.45.1 ([adb87f0](https://github.com/davidB/kubectl-view-allocations/commit/adb87f0c639103de1f3b348a46fbf379f6f46650))
- Bump clap from 4.5.38 to 4.5.39 ([3cdf1c3](https://github.com/davidB/kubectl-view-allocations/commit/3cdf1c33436318c90bf799d697ef27e4356345d5))

### Documentation

- Add link to another alternative ([e22edfb](https://github.com/davidB/kubectl-view-allocations/commit/e22edfb132b87cb87c0f2b668079e5e9f83b4c1c))
## [0.21.1] - 2025-05-11

### Bug Fixes

- `--show-zero` display unset cpu and memory for pods ([f7d267e](https://github.com/davidB/kubectl-view-allocations/commit/f7d267e7970333ba216a58004c9f87000737ec86))
## [0.21.0] - 2025-05-11

### Bug Fixes

- Look at pods only on selected nodes ([e6dfad1](https://github.com/davidB/kubectl-view-allocations/commit/e6dfad197bd8e158a5800727a77c5cf5cdc32337))

### Dependencies

- Upgrade to rust 1.86 ([10b113b](https://github.com/davidB/kubectl-view-allocations/commit/10b113b32412fd4bc594bdecc4569782b9ed0fc1))
- Bump chrono from 0.4.40 to 0.4.41 ([03f0536](https://github.com/davidB/kubectl-view-allocations/commit/03f0536dba9ddb82a117a6f15d9baeb0c65e4bd2))
- Bump clap from 4.5.36 to 4.5.37 ([dba6406](https://github.com/davidB/kubectl-view-allocations/commit/dba64061f296f74372307ceeb99c05aa8a08769e))
- Bump anyhow from 1.0.97 to 1.0.98 ([fb9fe9c](https://github.com/davidB/kubectl-view-allocations/commit/fb9fe9ce2f42519bda538ea1de3903f7fdbb3941))
- Bump clap from 4.5.35 to 4.5.36 ([64afd50](https://github.com/davidB/kubectl-view-allocations/commit/64afd5021fba5cd059e0c3f72142226276f277c8))
- Bump tokio from 1.44.1 to 1.44.2 ([1e76f46](https://github.com/davidB/kubectl-view-allocations/commit/1e76f46bf0a974cdd644824758898a42584c432c))
- Bump clap from 4.5.34 to 4.5.35 ([509444e](https://github.com/davidB/kubectl-view-allocations/commit/509444e35bd33f09f9fcb8daf4adb3b8f1152dc9))
- Bump clap from 4.5.32 to 4.5.34 (#257) ([b90e5a2](https://github.com/davidB/kubectl-view-allocations/commit/b90e5a2e6634a2a9afa756024154d9695dbc3a73))
- Bump mozilla-actions/sccache-action from 0.0.8 to 0.0.9 (#256) ([0fbae5a](https://github.com/davidB/kubectl-view-allocations/commit/0fbae5a2ec425cc2c772bfb2e582264a08c42f75))

### Documentation

- Minor update of README ([68890ba](https://github.com/davidB/kubectl-view-allocations/commit/68890ba125229a046e39ba74a18fbbe447743718))

### Features

- Feat: on cli, allow multi-value option to be defined as a list (with comma
as separator)

- update description of cli
- update dependencies ([56b50f7](https://github.com/davidB/kubectl-view-allocations/commit/56b50f759858b01d8799fb219ba228e0a5b30467))
- Add an option to calculate Free as Allocatable - Requested ([9b09c7d](https://github.com/davidB/kubectl-view-allocations/commit/9b09c7db77a3b1f91db6fb4d5fa3d4cc4a9f785d))
## [0.20.5] - 2025-03-21

### Dependencies

- Switch back to ring ([5de1d68](https://github.com/davidB/kubectl-view-allocations/commit/5de1d6847e87384024d06b5480127550f91fb3ff))
- Update kube requirement from 0.98 to 0.99 (#254) ([6023144](https://github.com/davidB/kubectl-view-allocations/commit/60231447b2f21b1f5477810e5be652f72fa7d6e9))
- Bump mozilla-actions/sccache-action from 0.0.7 to 0.0.8 ([30a2802](https://github.com/davidB/kubectl-view-allocations/commit/30a280221fe93b71d89b3dea18bd34f3f393f337))
## [0.20.3] - 2025-01-09

### Features

- Enable http-proxy and oidc support on kube access ([7f41606](https://github.com/davidB/kubectl-view-allocations/commit/7f41606f8e73076d1d66b58afc2ae8517ee4dc1f))
## [0.20.2] - 2025-01-07

### Dependencies

- Update kube requirement from 0.97 to 0.98 ([0a90c93](https://github.com/davidB/kubectl-view-allocations/commit/0a90c936806096b77adfd095cd449edc5ddf5486))
- Update itertools requirement from 0.13 to 0.14 ([0509c9a](https://github.com/davidB/kubectl-view-allocations/commit/0509c9af8109a87a407df335eee2df289660c83d))
- Bump mozilla-actions/sccache-action from 0.0.6 to 0.0.7 ([fb9b536](https://github.com/davidB/kubectl-view-allocations/commit/fb9b536f76ea9ee98ee3846927d37f0c61b9ec2a))
- Update kube requirement from 0.96 to 0.97 ([498987a](https://github.com/davidB/kubectl-view-allocations/commit/498987aa26ef0f379ca922bc310a550e78e99775))
- Update thiserror requirement from 1.0 to 2.0 ([9a555cc](https://github.com/davidB/kubectl-view-allocations/commit/9a555cc415bd2c724599fe2b65f1679b513f0a86))
- Bump rajatjindal/krew-release-bot from 0.0.46 to 0.0.47 ([3e7b8ac](https://github.com/davidB/kubectl-view-allocations/commit/3e7b8acbe27cfb106a1b1c3a9932c21c1f1618e1))
## [0.20.0] - 2024-11-05

### Dependencies

- Upgrade kube-rs to 0.96 ([60de62b](https://github.com/davidB/kubectl-view-allocations/commit/60de62b4cf2939758f0d70718f668491b9305e52))
- Update itertools requirement from 0.12 to 0.13 ([b7c1392](https://github.com/davidB/kubectl-view-allocations/commit/b7c1392ba06267ca9edd170442c63bc8e9e2d750))

### Features

- Add labels filter support ([8bdd740](https://github.com/davidB/kubectl-view-allocations/commit/8bdd74008ab07c4b75b3a45d0fc2c6a9517f182e))
## [0.19.2] - 2024-04-23

### Bug Fixes

- Add socks5 support via the kube dependency ([62a7e54](https://github.com/davidB/kubectl-view-allocations/commit/62a7e54851ea444b2bf1424bf8b798252b3ab79a))

### Dependencies

- Update kube & k8s-openapi, minimal k8s version is 1.24 ([ffdffc4](https://github.com/davidB/kubectl-view-allocations/commit/ffdffc41559503def2894305c02a31b4e6872b84))
- Bump actions/cache from 3 to 4 ([fa8eb94](https://github.com/davidB/kubectl-view-allocations/commit/fa8eb945ed37a986b1fb04aec14d66c35ec10008))
## [0.18.1] - 2023-11-25

### Dependencies

- Bump kube.rs to 0.87 ([f568488](https://github.com/davidB/kubectl-view-allocations/commit/f56848870bd4b215b4b55f126da8b4de615a86e2))
- Bump itertools to 0.12 ([5835988](https://github.com/davidB/kubectl-view-allocations/commit/5835988f61a101856b7a71dcc85a688c37736ba2))

### Refactoring

- Replace spectral by pretty_asserts ([fa5bdce](https://github.com/davidB/kubectl-view-allocations/commit/fa5bdce7d5264b5a7faae7e7746e7fc86e13f3dd))
## [0.18.0] - 2023-10-29

### Dependencies

- Bump actions/checkout from 3 to 4 ([1f0cf79](https://github.com/davidB/kubectl-view-allocations/commit/1f0cf79337245f2d726b2dbcbc1b9b9637f1b960))

### Documentation

- Add command to start a kwok local cluster ([4918c6d](https://github.com/davidB/kubectl-view-allocations/commit/4918c6d57e5438bbf220df893a65be926d417140))

### Features

- Allow to disable check of certificates and call to kubectl to refresh token ([f03f91b](https://github.com/davidB/kubectl-view-allocations/commit/f03f91b48f0d9bf8fcaaf2ff715f406ad5bf3f93))
## [0.17.1] - 2023-09-24

### Bug Fixes

- Display title also when no aggregated/computed qty #218 ([a6dd9c2](https://github.com/davidB/kubectl-view-allocations/commit/a6dd9c2bc1a0c6309bac7f5825526361d43ce80a))

### Dependencies

- Switch from openssl to rustls (like kube-rs 0.86) ([0a2e061](https://github.com/davidB/kubectl-view-allocations/commit/0a2e0618177e46c43e0aec37fb236b02fb380bb0))
- Upgrade kube from 0.80 to 0.86 ([b669640](https://github.com/davidB/kubectl-view-allocations/commit/b669640d842876183c719c7df912d8647fd83e8d))
- Update itertools requirement from 0.10 to 0.11 ([e0df2fb](https://github.com/davidB/kubectl-view-allocations/commit/e0df2fb7f7d056069100c92cf6c825f71abc5986))
## [0.16.0] - 2023-04-01

### Bug Fixes

- Update config of cargo-release ([8bfe874](https://github.com/davidB/kubectl-view-allocations/commit/8bfe874ff9d63c2df2bcec311ee568f83412f054))
- Apply some clippy suggestion ([40ad02b](https://github.com/davidB/kubectl-view-allocations/commit/40ad02b8db63b7b41bcabe0e08849d8d4d4c101f))

### Dependencies

- Set actions/cache@v3 (remove minor.patch) ([1b27b5d](https://github.com/davidB/kubectl-view-allocations/commit/1b27b5dec5a33a7eafe27277b060bb04f58149f8))
- Bump clap from 3.2 to 4.2 ([595e739](https://github.com/davidB/kubectl-view-allocations/commit/595e739fa0cce65efd5fd2ddf74ce57a0fab1d2f))
- Bump kube to 0.80 ([8b1968c](https://github.com/davidB/kubectl-view-allocations/commit/8b1968c4a25c5702e661cf7ce5b50227dd0a94e3))
- Update prettytable-rs requirement from 0.9 to 0.10 ([623b891](https://github.com/davidB/kubectl-view-allocations/commit/623b891b6bb71d7460a5efbd8fdb5970ea730c51))
- Bump actions/cache from 3.0.11 to 3.2.5 ([850f0ec](https://github.com/davidB/kubectl-view-allocations/commit/850f0ecf650d7289a2d270c8cd4b919e3e7881a8))
- Bump actions/cache from 3.0.9 to 3.0.11 ([7f4dc61](https://github.com/davidB/kubectl-view-allocations/commit/7f4dc61eb4dbc3ebbbb057165fd27a0d12414c09))
- Bump actions/cache from 3.0.8 to 3.0.9 ([48ba024](https://github.com/davidB/kubectl-view-allocations/commit/48ba024b5795bffb11afda9c82455beef50860a3))
- Bump actions/cache from 3.0.7 to 3.0.8 ([e9fe387](https://github.com/davidB/kubectl-view-allocations/commit/e9fe3875cb201c31c2687e4e2bf2604dc12d2417))

### Features

- [**breaking**] 💄 output error for human (no longer in json) ([9d3beb8](https://github.com/davidB/kubectl-view-allocations/commit/9d3beb82aa124ec3092fac13e48805c3cfcb2199))
## [0.15.1] - 2022-09-04

### Dependencies

- Bump actions/cache from 3.0.5 to 3.0.7 ([7358e1e](https://github.com/davidB/kubectl-view-allocations/commit/7358e1ee0fc7fa67d073633d8849b84c86828216))
- Update prettytable-rs requirement from 0.8 to 0.9 ([e228bef](https://github.com/davidB/kubectl-view-allocations/commit/e228befb740511691965b063ec4a0ba457604b74))
## [0.15.0] - 2022-07-31

### Dependencies

- Update clap requirement from 3.0 to 3.2 ([3208ae0](https://github.com/davidB/kubectl-view-allocations/commit/3208ae0f94db21fc8035c9181ab4eaf76375f950))
- Update k8s-openapi requirement from 0.14.0 to 0.15.0 ([56ebf69](https://github.com/davidB/kubectl-view-allocations/commit/56ebf69370d3b4eba5d8aa72abbab0a53617c0c1))
- Update kube requirement from 0.70.0 to 0.74.0 ([2491315](https://github.com/davidB/kubectl-view-allocations/commit/2491315c9e5629215cfb146e4bdc6fbe33cd4082))
- Bump actions/cache from 3.0.3 to 3.0.5 ([ab7c643](https://github.com/davidB/kubectl-view-allocations/commit/ab7c64341e9e6b5c1d8b57ab6feb38416fda4007))
- Bump actions/cache from 3.0.1 to 3.0.3 ([be261de](https://github.com/davidB/kubectl-view-allocations/commit/be261de8ae471cae53941e40560b2fc4d0c44f38))
- Update kube requirement from 0.69.1 to 0.70.0 ([4e284e9](https://github.com/davidB/kubectl-view-allocations/commit/4e284e96e57560dd6a4758c78544e06382dff79d))
- Bump actions/cache from 2 to 3.0.1 ([cf2eec0](https://github.com/davidB/kubectl-view-allocations/commit/cf2eec01e7e1d09c85f3bbe860d5bc9e7af68860))
- Bump actions/checkout from 2.4.0 to 3 ([a7397c6](https://github.com/davidB/kubectl-view-allocations/commit/a7397c62ba0b9db3bf3c4c36731834c345079b75))
## [0.14.8] - 2022-02-27
## [0.14.7] - 2022-02-27

### Dependencies

- Update kube requirement from 0.67.0 to 0.69.1 ([34390e9](https://github.com/davidB/kubectl-view-allocations/commit/34390e9153400eec72fc1a8ebc5fd760b17284c3))
## [0.14.7-dev] - 2022-02-27

### Dependencies

- Bump actions/checkout from 2.3.4 to 2.4.0 ([0e84e38](https://github.com/davidB/kubectl-view-allocations/commit/0e84e38e179893bda0139303ecb059b378d34afc))
- Upgrade dependencies ([2f59922](https://github.com/davidB/kubectl-view-allocations/commit/2f59922f6521ba265d7ce28decf5438687d9d583))
## [0.14.6] - 2021-09-18

### Dependencies

- Update kube requirement from 0.59 to 0.60 ([4f4b4db](https://github.com/davidB/kubectl-view-allocations/commit/4f4b4db5ad90fc176beb3356d12b1a88e5529a74))
## [0.14.5] - 2021-08-26

### Dependencies

- Bump kube to 0.59 from 0.57 (and k8s-openapi) ([ec0a189](https://github.com/davidB/kubectl-view-allocations/commit/ec0a1896f2a943ecc5ffe944494d79e00aca5d60))
## [0.14.2] - 2021-06-26
## [0.14.1] - 2021-06-11

### Dependencies

- Bump kube from 0.55.0 to 0.56.0 ([441f54f](https://github.com/davidB/kubectl-view-allocations/commit/441f54f08825f9beb9c6d240ba540463daf76d3c))
- No longer enforce patch level for dependencies ([2533d15](https://github.com/davidB/kubectl-view-allocations/commit/2533d155aa68cf3be7e5b1d11e07cc0d18fceeef))
- Bump tokio from 1.6.0 to 1.6.1 ([00b3cc3](https://github.com/davidB/kubectl-view-allocations/commit/00b3cc3e4d942c11431865d666d2107ae4e887db))
## [0.14.0] - 2021-05-23

### Dependencies

- Kube explicit list of features ([68fec7d](https://github.com/davidB/kubectl-view-allocations/commit/68fec7d21957acbb3715f8868caaa809c145e5f4))
- Bump tokio from 1.5.0 to 1.6.0 ([a11ec1d](https://github.com/davidB/kubectl-view-allocations/commit/a11ec1db42610a939f088249e29fd15d37dca8a7))
- Bump serde from 1.0.125 to 1.0.126 ([ff53f66](https://github.com/davidB/kubectl-view-allocations/commit/ff53f6660b0866e737ca671fe492ebdd27a2653e))
- Bump kube from 0.52.0 to 0.53.0 ([6fc49fe](https://github.com/davidB/kubectl-view-allocations/commit/6fc49fe7d76cbd41a0e667940cf35e56ebf647c5))
- Bump openssl from 0.10.33 to 0.10.34 ([9d20d79](https://github.com/davidB/kubectl-view-allocations/commit/9d20d79cac33866acc6153ccfee27093d5f6f982))
- Bump tokio from 1.4.0 to 1.5.0 ([aec34d8](https://github.com/davidB/kubectl-view-allocations/commit/aec34d8634e84c51c33a7d2f0876113ebb9f9f34))
## [0.13.0] - 2021-04-11

### Dependencies

- Bump kube from 0.51.0 to 0.52.0 ([8e7fad9](https://github.com/davidB/kubectl-view-allocations/commit/8e7fad945c6905fa073ee81b30e6bc80c809aa84))
- Bump anyhow from 1.0.39 to 1.0.40 ([6c39135](https://github.com/davidB/kubectl-view-allocations/commit/6c39135fa25ec55b8e0cea249b21afaf61a6f45a))
- Bump tokio from 1.3.0 to 1.4.0 ([e5871a3](https://github.com/davidB/kubectl-view-allocations/commit/e5871a36a686fdd3c645385902fbe3b32263caea))
- Bump anyhow from 1.0.38 to 1.0.39 ([ca27260](https://github.com/davidB/kubectl-view-allocations/commit/ca27260f7fdf947bafcab7f47b2b301a220ca6f3))
- Bump openssl from 0.10.32 to 0.10.33 ([50284f3](https://github.com/davidB/kubectl-view-allocations/commit/50284f3e5647dbbfbe299d7c715b31418141d116))
- Bump tokio from 1.2.0 to 1.3.0 ([48afce5](https://github.com/davidB/kubectl-view-allocations/commit/48afce50f896857a5c8c768ae34bf6438a809e3f))
- Bump kube from 0.50.1 to 0.51.0 ([3b741cf](https://github.com/davidB/kubectl-view-allocations/commit/3b741cfc2bb0e067183e61171e06740c84036ac2))
- Bump serde_json from 1.0.62 to 1.0.64 ([d24d86c](https://github.com/davidB/kubectl-view-allocations/commit/d24d86cb89e75e9c9fcd167b7975d4ad579550d4))
## [0.12.1] - 2021-02-18
## [0.12.0] - 2021-02-17

### Dependencies

- Enable features from kube to be iso with previous version (able to work with oauth, gke,...) ([99ac582](https://github.com/davidB/kubectl-view-allocations/commit/99ac5820d66cd278e4dc6236234582b190930ffa))
- Bump env_logger from 0.8.2 to 0.8.3 ([816204e](https://github.com/davidB/kubectl-view-allocations/commit/816204e6990da6e3359020208b4295072297c1bb))
- Bump kube from 0.48.0 to 0.50.0 ([3e63196](https://github.com/davidB/kubectl-view-allocations/commit/3e6319622c057774f30f9683b0f07a0b10bb0c8b))
- Bump tokio from 1.1.1 to 1.2.0 ([25be6f7](https://github.com/davidB/kubectl-view-allocations/commit/25be6f7a9e2f766e203a410a18d0cd3bba66c6b3))
- Bump serde_json from 1.0.61 to 1.0.62 ([ead8a65](https://github.com/davidB/kubectl-view-allocations/commit/ead8a65e3672355bdbed1ecb0c1de13ab1c040eb))
- Bump tokio from 1.1.0 to 1.1.1 ([42b8554](https://github.com/davidB/kubectl-view-allocations/commit/42b8554c4e293b819572855015c6af1ea2f91f03))
## [0.11.0] - 2021-01-28

### Dependencies

- Upgrade kube from 0.47 to 0.48 ([c3f9c01](https://github.com/davidB/kubectl-view-allocations/commit/c3f9c011c11a82770c9dd64fd4a336e3f2d9aad2))
- Bump tokio from 1.0.2 to 1.1.0 ([e085744](https://github.com/davidB/kubectl-view-allocations/commit/e085744ad5e642f92c71c23dfedf2c188ba271d9))
- Bump tokio from 1.0.1 to 1.0.2 ([5d86a14](https://github.com/davidB/kubectl-view-allocations/commit/5d86a14ff5f67b034c3e5cf1a7313f1d68b7ddd8))
## [0.10.0] - 2021-01-11

### Dependencies

- Cargo update ([50ba270](https://github.com/davidB/kubectl-view-allocations/commit/50ba270136ae639660a53f28aa9528373d36679b))
- Bump kube from 0.46.0 to 0.47.0 ([1b5e94a](https://github.com/davidB/kubectl-view-allocations/commit/1b5e94afd7bdd671be07d19809f5c8b9a521cb33))
- Bump anyhow from 1.0.37 to 1.0.38 ([e7744e2](https://github.com/davidB/kubectl-view-allocations/commit/e7744e21e55ff27f2a3eed3a0509456730bd80f6))
- Bump anyhow from 1.0.36 to 1.0.37 ([be1ce49](https://github.com/davidB/kubectl-view-allocations/commit/be1ce498ccea9b1bb6dcc0811f46a8524f53fcde))
- Bump kube from 0.45.0 to 0.46.0 ([0fc35d1](https://github.com/davidB/kubectl-view-allocations/commit/0fc35d1e352555e37bbb385d8390bc9e15ef8a1d))
- Bump serde_json from 1.0.60 to 1.0.61 ([ffe7b26](https://github.com/davidB/kubectl-view-allocations/commit/ffe7b2639db90755f9e90eb42a090bac86e188f1))
- Upgrade k8s-openapi to be align with kube ([c29dee3](https://github.com/davidB/kubectl-view-allocations/commit/c29dee303aa9a340795052ae5d10803ebeddcd74))
- Bump kube from 0.43.0 to 0.45.0 ([1da4fff](https://github.com/davidB/kubectl-view-allocations/commit/1da4fff20c6e248a9872a3f756a4dbebb6be6540))
- Bump openssl from 0.10.30 to 0.10.32 ([a22a768](https://github.com/davidB/kubectl-view-allocations/commit/a22a7689bfd3fbb7fe4cfc06d6f22a314cef82da))
- Bump itertools from 0.9.0 to 0.10.0 ([35d7736](https://github.com/davidB/kubectl-view-allocations/commit/35d773640995612d54d5dd4f8c93c0bebb0eb613))
- Bump anyhow from 1.0.35 to 1.0.36 ([ac7c8bc](https://github.com/davidB/kubectl-view-allocations/commit/ac7c8bcd6789f8d9da4a0a67b1fb36c1afd84c22))
- Bump anyhow from 1.0.34 to 1.0.35 ([590ba2b](https://github.com/davidB/kubectl-view-allocations/commit/590ba2bdcb81a95f2e9cdf52f1ff7c95d36c2959))
- Bump structopt from 0.3.20 to 0.3.21 ([ceb3b2a](https://github.com/davidB/kubectl-view-allocations/commit/ceb3b2ab7e740755f9fa8948a50a213e0cfb48d6))
- Bump serde_json from 1.0.59 to 1.0.60 ([ac343c9](https://github.com/davidB/kubectl-view-allocations/commit/ac343c9599695ee4fbf6857a0c3336355b348a22))
- Bump env_logger from 0.8.1 to 0.8.2 ([88ae9db](https://github.com/davidB/kubectl-view-allocations/commit/88ae9db9c0d03971db3e370adb674ee93d0f66e5))
- Bump tokio from 0.2.23 to 0.3.5 ([eeea0a2](https://github.com/davidB/kubectl-view-allocations/commit/eeea0a23c501015497a509cf97e3ccd97be9582d))
- Bump tokio from 0.2.22 to 0.2.23 ([cc75cf7](https://github.com/davidB/kubectl-view-allocations/commit/cc75cf7445d19c6581d749e03e51597a2092e8ee))
- Bump actions/checkout from v1 to v2.3.4 ([a9c722a](https://github.com/davidB/kubectl-view-allocations/commit/a9c722a24acb51e47bbe89d9d5c100289ca7230a))
## [0.9.2] - 2020-11-07

### Dependencies

- Upgrade config of dependabot from version 1 to 2 ([30bd6e4](https://github.com/davidB/kubectl-view-allocations/commit/30bd6e4f2aa0ff7678ded072720cd3d9fd56e433))
- Bump anyhow from 1.0.33 to 1.0.34 ([66ce2b6](https://github.com/davidB/kubectl-view-allocations/commit/66ce2b63352b9c527cad892cd459e2d64fb8e0d8))
## [0.9.1] - 2020-11-02

### Dependencies

- Bump env_logger from 0.7.1 to 0.8.1 ([654fee2](https://github.com/davidB/kubectl-view-allocations/commit/654fee2d03dc36132286b6ef29d026f681ab3acc))
- Bump serde_json from 1.0.58 to 1.0.59 ([61103c2](https://github.com/davidB/kubectl-view-allocations/commit/61103c222c5bda97c94caa07d01e445dceb29c24))
- Bump structopt from 0.3.19 to 0.3.20 ([29c7198](https://github.com/davidB/kubectl-view-allocations/commit/29c719885d3ddf13a4eddccb6f4341cda0d820c6))
- Bump anyhow from 1.0.32 to 1.0.33 ([e749025](https://github.com/davidB/kubectl-view-allocations/commit/e749025587d2c62b411ffac52313fb94a8f40fd6))
- Bump structopt from 0.3.18 to 0.3.19 ([e5c2f7e](https://github.com/davidB/kubectl-view-allocations/commit/e5c2f7e3d50862d64e354dae6c8f6b25993dedbe))
- Bump kube from 0.42.0 to 0.43.0 ([f25edef](https://github.com/davidB/kubectl-view-allocations/commit/f25edef4a2bc9c3475b4d255db01841ac95fa0a9))
- Bump structopt from 0.3.17 to 0.3.18 ([87cf7de](https://github.com/davidB/kubectl-view-allocations/commit/87cf7de26ef7d4f5b32c5164567087f9875df347))
- Bump serde_json from 1.0.57 to 1.0.58 ([fcec3b8](https://github.com/davidB/kubectl-view-allocations/commit/fcec3b86cc4ea4fb59d8a56139e9e7506d68a4ef))
- Bump chrono from 0.4.15 to 0.4.19 ([b456f9c](https://github.com/davidB/kubectl-view-allocations/commit/b456f9c63ce5eedabe82df5b63255cc19b7196a1))
- Bump kube from 0.40.0 to 0.42.0 ([a638827](https://github.com/davidB/kubectl-view-allocations/commit/a638827f55ff24a18ed9b738a602961f1150bbd0))
- Bump structopt from 0.3.16 to 0.3.17 ([88d899b](https://github.com/davidB/kubectl-view-allocations/commit/88d899b37442c4ae4a813e75eed2546087439e10))
## [0.8.2] - 2020-08-19
## [0.8.1] - 2020-08-19

### Bug Fixes

- Update to use k8s_openapi 0.9.0 ([168e14f](https://github.com/davidB/kubectl-view-allocations/commit/168e14fe7e33dd4880954ddd1839005011cbfcd0))

### Dependencies

- Bump kube from 0.39.0 to 0.40.0 ([76bfa0c](https://github.com/davidB/kubectl-view-allocations/commit/76bfa0c444ebf30e46e272ac36a7fdf746bc26ce))
- Bump structopt from 0.3.15 to 0.3.16 ([f635aab](https://github.com/davidB/kubectl-view-allocations/commit/f635aab8b330cf83c87e037cfd57c0c783daee2b))
- Bump kube from 0.38.0 to 0.39.0 ([27bf908](https://github.com/davidB/kubectl-view-allocations/commit/27bf908d0972b7cb964b11811369186fdcda36eb))
- Bump serde_json from 1.0.56 to 1.0.57 ([061565b](https://github.com/davidB/kubectl-view-allocations/commit/061565b065fdd905ce5dd1e254e1c106ec415594))
- Bump anyhow from 1.0.31 to 1.0.32 ([d581031](https://github.com/davidB/kubectl-view-allocations/commit/d581031d643d53942a35fe8654f04519533aaa51))
- Bump kube from 0.37.0 to 0.38.0 ([866279d](https://github.com/davidB/kubectl-view-allocations/commit/866279d5c6f5d1ede2d8339a688e74e31a77ea5f))
- Bump kube from 0.36.0 to 0.37.0 ([127056f](https://github.com/davidB/kubectl-view-allocations/commit/127056f30a2c1204c9bad805e0f3efb5314c49dc))
- Bump tokio from 0.2.21 to 0.2.22 ([71730d5](https://github.com/davidB/kubectl-view-allocations/commit/71730d513feed2bb742236fa130a5d2474e33648))
- Bump kube from 0.35.1 to 0.36.0 ([69dc1c8](https://github.com/davidB/kubectl-view-allocations/commit/69dc1c8099aeb7156df5b506447eeff1fb2302f5))
- Bump serde_json from 1.0.55 to 1.0.56 ([29c103d](https://github.com/davidB/kubectl-view-allocations/commit/29c103d9e5dd92603645341fdaab92854db71cc6))
- Bump openssl from 0.10.29 to 0.10.30 ([cebcc40](https://github.com/davidB/kubectl-view-allocations/commit/cebcc40fd8efe87b058e639818e1ea3ce1dce988))
- Bump kube from 0.35.0 to 0.35.1 ([7a69871](https://github.com/davidB/kubectl-view-allocations/commit/7a69871e99fb95fed76ac86387fb4ccbb526fad5))
- Bump structopt from 0.3.14 to 0.3.15 ([1764d73](https://github.com/davidB/kubectl-view-allocations/commit/1764d73e6a51d1bd1d7c3a90f082e4aae79367df))
## [0.7.3] - 2020-06-16

### Dependencies

- Bump kube from 0.34.0 to 0.35.0 ([544e08f](https://github.com/davidB/kubectl-view-allocations/commit/544e08f958ef6666677dc2ed8a903e575179d449))
- Bump serde_json from 1.0.54 to 1.0.55 ([fe63bd1](https://github.com/davidB/kubectl-view-allocations/commit/fe63bd1c90452934e593df433f36f7675cb100b8))
- Bump serde_json from 1.0.53 to 1.0.54 ([061f56a](https://github.com/davidB/kubectl-view-allocations/commit/061f56ab5428ef37f2ab36b1b53fd4f672b0e55c))
- Bump k8s-openapi to be sync with kube ([4b266f1](https://github.com/davidB/kubectl-view-allocations/commit/4b266f1fcf2979ce6bd3f0a087e73d0d68e912f1))
- Bump kube from 0.33.0 to 0.34.0 ([55e9b10](https://github.com/davidB/kubectl-view-allocations/commit/55e9b10b8a389216204c5dd1490ca44f458df2b6))
- Bump anyhow from 1.0.30 to 1.0.31 ([b9b15b9](https://github.com/davidB/kubectl-view-allocations/commit/b9b15b97117d011a6265bfbd1d0c4b2352723943))
- Bump tokio from 0.2.20 to 0.2.21 ([6f0ffbb](https://github.com/davidB/kubectl-view-allocations/commit/6f0ffbb6584586c3501494fb3c24a5706e4d74b9))
- Bump anyhow from 1.0.28 to 1.0.30 ([09aa69a](https://github.com/davidB/kubectl-view-allocations/commit/09aa69a60d6806e3c20bd2a46d1efed2960caa73))
- Bump serde_json from 1.0.52 to 1.0.53 ([18d35eb](https://github.com/davidB/kubectl-view-allocations/commit/18d35eb20bdcf7eea8d28f21d8965b7c8367f929))
- Bump tokio from 0.2.19 to 0.2.20 ([44ca08a](https://github.com/davidB/kubectl-view-allocations/commit/44ca08aabdb07feda825f37cf7e0b5c92d963a95))
- Bump serde_json from 1.0.51 to 1.0.52 ([b057aad](https://github.com/davidB/kubectl-view-allocations/commit/b057aad9da59cbe53d06c82630248672800a9b2c))
- Bump kube from 0.32.1 to 0.33.0 ([7421294](https://github.com/davidB/kubectl-view-allocations/commit/7421294fcd7109bf776c2b483eb3a1ad3c01f4c7))
- Bump tokio from 0.2.18 to 0.2.19 ([52e0314](https://github.com/davidB/kubectl-view-allocations/commit/52e031443c7b29f3b603617c6013f1c5c8117870))
- Bump structopt from 0.3.13 to 0.3.14 ([583e7d2](https://github.com/davidB/kubectl-view-allocations/commit/583e7d2e3b50216e2ed33bbce2119bc6fc52b587))
- Bump kube from 0.32.0 to 0.32.1 ([215978b](https://github.com/davidB/kubectl-view-allocations/commit/215978b6af52043bc22a5c80f3a0b9ccb3ef08e7))
- Update dependencies ([57bfac0](https://github.com/davidB/kubectl-view-allocations/commit/57bfac0eb63bf8987573e7e0b3e58276248cdaa4))
- Update kube requirement from 0.30.0 to 0.32.0 ([9754f6a](https://github.com/davidB/kubectl-view-allocations/commit/9754f6af9e974e11e6c194b4ce50e15160eef3a9))
- Update kube requirement from 0.29.0 to 0.30.0 ([e8e7da6](https://github.com/davidB/kubectl-view-allocations/commit/e8e7da6c5a38ad028d971485aa26264526a49e71))
- Bump structopt from 0.2.11 to 0.2.13 ([ff64d20](https://github.com/davidB/kubectl-view-allocations/commit/ff64d20d8762a292f930a26249931b0bdd344910))
- Bump openssl from 0.10.27 to 0.10.28 ([2afc17f](https://github.com/davidB/kubectl-view-allocations/commit/2afc17f502765b0b2e49d1a5f7872ece7a46c3e8))
- Bump structopt from 0.3.9 to 0.3.11 ([bd66cf0](https://github.com/davidB/kubectl-view-allocations/commit/bd66cf011aca4b3e358dc464a8f6c636d1ad4261))
- Bump serde_json from 1.0.45 to 1.0.48 ([3b46e0c](https://github.com/davidB/kubectl-view-allocations/commit/3b46e0c4667a3e0e84bb1d706bd8d5706c30edd9))
- Bump kube from 0.28.0 to 0.29.0 ([a19e82e](https://github.com/davidB/kubectl-view-allocations/commit/a19e82ebf4b87060cf0a7c409dd133c59d149ef3))
- Update kube requirement from 0.27.0 to 0.28.0 ([c434bdd](https://github.com/davidB/kubectl-view-allocations/commit/c434bddc7d0b4f410baaa09998e714e8268ffdbb))
- Update itertools requirement from 0.8.2 to 0.9.0 ([8716383](https://github.com/davidB/kubectl-view-allocations/commit/8716383c6d4c20889aacd60e90f72080f74f255c))
- Update kube requirement from 0.26.0 to 0.27.0 ([1e1ee25](https://github.com/davidB/kubectl-view-allocations/commit/1e1ee25bd8ad09eaf934218b32ac42b7c1c30b36))
- Update kube requirement from 0.25.0 to 0.26.0 ([8f4f809](https://github.com/davidB/kubectl-view-allocations/commit/8f4f809acae45cc1e0d210490d6dac82ba2b9a0e))
## [0.7.2] - 2020-02-22

### Dependencies

- Update kube requirement from 0.24.0 to 0.25.0 ([44e3e14](https://github.com/davidB/kubectl-view-allocations/commit/44e3e14fd584e9fe3a28c78a61fee8dd829e55f7))
## [0.7.0] - 2020-02-03

### Dependencies

- Upgrade other dependencies because there are related: kube-rs, tokio. ([4b543fd](https://github.com/davidB/kubectl-view-allocations/commit/4b543fd1c3851c5da13c77b4dca50871ac8cc201))
- Update k8s-openapi requirement from 0.6.0 to 0.7.1 ([be307eb](https://github.com/davidB/kubectl-view-allocations/commit/be307eb4a4b48193dbcba63c8317867eed63917e))
## [0.6.5] - 2020-01-13
## [0.6.4] - 2020-01-09
## [0.6.2] - 2019-12-31

### Dependencies

- Bump kube, tokio, anyhow, structopt ([6b40bba](https://github.com/davidB/kubectl-view-allocations/commit/6b40bba7a0365fba14dabc080068793e5074946f))
## [0.6.1] - 2019-12-27

### Dependencies

- Update kube requirement from 0.20.0 to 0.22.1 ([c2d5c02](https://github.com/davidB/kubectl-view-allocations/commit/c2d5c02d5c9b041c221b240e1bbe6519fadb479c))
## [0.6.0] - 2019-11-28

### Dependencies

- Bump itertools to 0.3.5 from 0.3.3 ([6641665](https://github.com/davidB/kubectl-view-allocations/commit/66416650a2ac47bed72589aa09179390253bbd6b))
- Bump itertools to 0.8.2 from 0.8.1 ([a9fa62b](https://github.com/davidB/kubectl-view-allocations/commit/a9fa62b8c4e9194edc2d78d306ea080eab1ebd99))
- Bump serde_json to 1.0.41 from 1.0.41 ([b10f666](https://github.com/davidB/kubectl-view-allocations/commit/b10f666481249dee1dd5d9c7b70d443ce07b1fae))
- Bump anyhow to 1.0.23 from 1.0.20 ([f54f74e](https://github.com/davidB/kubectl-view-allocations/commit/f54f74e0ee4b076f75d74c8324f3bbce3e4a30a2))
- Update kube requirement from 0.19.0 to 0.20.0 ([3717b4c](https://github.com/davidB/kubectl-view-allocations/commit/3717b4c6263ee042e5876b888bcc989accb86ac8))
## [0.5.1] - 2019-11-18
## [0.5.0] - 2019-11-16

### Dependencies

- Upgrade kube-rs to 0.19.0 + move from failure to anyhow ([932fa77](https://github.com/davidB/kubectl-view-allocations/commit/932fa77ce5b9b58182e12e597bfbd0f2f167e1ec))
- Update kube requirement from 0.17.1 to 0.18.1 ([086d1e2](https://github.com/davidB/kubectl-view-allocations/commit/086d1e204964b014a83cf1bf4d3ae6b0c9b143c3))
## [0.4.1] - 2019-11-11

### Dependencies

- Update kube requirement from 0.8.0 to 0.8.1 ([fb30c3d](https://github.com/davidB/kubectl-view-allocations/commit/fb30c3da3cf62425b60811fe280af1be1f11ce52))
- Update kube requirement from 0.17.0 to 0.17.1 ([85ec39d](https://github.com/davidB/kubectl-view-allocations/commit/85ec39db6e109f5811dd5afc5c1e8d0af84668b8))
## [0.4.0] - 2019-10-30
## [0.3.0] - 2019-10-28
## [0.2.1] - 2019-10-23
## [0.2.0] - 2019-10-23

### Dependencies

- Update env_logger to 0.7.1 from 0.7.0 ([c807107](https://github.com/davidB/kubectl-view-allocations/commit/c807107ac852ce51c209df589d69655eafca1765))
- Update kube requirement from 0.16.1 to 0.17.0 ([6e303e0](https://github.com/davidB/kubectl-view-allocations/commit/6e303e056345014c5bef732c27ee1b3a850390eb))
- Update k8s-openapi requirement from 0.5.1 to 0.6.0 ([bbe5070](https://github.com/davidB/kubectl-view-allocations/commit/bbe5070865800509c7d9169aef9bc0afdd021a56))
- Upgrade dependencies: kube, env_logger, failure, serde_jon ([68c6b3c](https://github.com/davidB/kubectl-view-allocations/commit/68c6b3c7873a528cfca933d5b6a52103cd65b41c))
## [0.1.0-dev] - 2019-09-11

### Dependencies

- Bump kube to 0.16.1 ([a92e313](https://github.com/davidB/kubectl-view-allocations/commit/a92e313ffe6c04a72905b44a244ef04bc441c059))

