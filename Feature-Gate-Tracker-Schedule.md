This schedule is generated automatically from the [Feature Gate Tracker](https://github.com/orgs/anza-xyz/projects/9/). Do not edit this page directly.

For access to the Feature Gate Tracker please contact the Anza devops team in [Solana Discord #devops](https://discord.com/channels/428295358100013066/560503042458517505).

## Version Floor
The version floor is the current minimum supported software version for a cluster. As new feature gates are activated, the version floor is raised to match the software release that the feature gate shipped in. For minor version updates on mainnet-beta the version floor will be raised (and activations will begin) two full epochs after 95% of stake adopts the new minor version.

|| Testnet  | Devnet   | Mainnet Beta |
| :-----: | :------: | :------: | :----------: |
| Current floor | v2.1  | v2.0.15 | v2.0.15 |
| Next expected floor * | -- | -- | -- |

\* These dates are tentative. Please keep an eye out for comms as the dates near


## Current Schedule
### Pending Mainnet Beta Activation
| Key | SIMD | Version | Testnet | Devnet | Description | Owner |
|-----|------|---------|---------|--------|-------------|-------|
|  |   |  | 715 |  | Pause mb activations until mb is on v2.1 | willhickey |
| 3opE3EzAKnUftUDURkzMgwpNgimBAypW1mNDYH4x4Zg7 | 0096  | v2.0.0 | 716 | 805 | Reward full priority fee to validators |  |
| CLCoTADvV64PSrnR6QXty6Fwrt9Xc6EdxSJE4wLRePjq | 0127  | v2.0.0 | 717 | 806 | SIMD0127: sol_get_sysvar |  |
| tSynMCspg4xFiCj1v3TDb4c7crMR5tSBhLz4sF7rrNA |   | v2.0.0 | 718 | 813 | Add TowerSync ix |  |
| 4eohviozzEeivk1y9UbrnekbAFMDQyJz5JjA9Y6gyvky | 0089  | v2.0.7 | 719 | 816 | Feature Gate: Programify Feature Gate |  |
| 2Fr57nzzkLYXW695UdDxDeR5fhnZWSttZeZYemrnpGFV | 0140  | v2.0.7 | 720 | 817 | Feature Gate: Migrate Config program to Core BPF |  |
| 8U4skmMVnF6k2kMvrWbQuRUT3qQSiTYpSjqmhmgfthZu | 0105  | v2.0.0 | 722 | 820 | Add new unwritable reserved accounts |  |
| CGB2jM8pwZkeeiXQ66kBMyBR6Np61mggL7XUsmLjVcrw | 0183  | v2.1.0 | 733 | 824 | skip rent rewrites |  |
| CJzY83ggJHqPGDq8VisV3U91jDJLuEaALZooBrXtnnLU | 0084  | v2.1 | 734 | 825 | Disable rent fees collection |  |

### Pending Devnet Activation
| Key | SIMD | Version | Testnet | Devnet | Description | Owner |
|-----|------|---------|---------|--------|-------------|-------|


### Pending Testnet Activation
| Key | SIMD | Version | Testnet | Devnet | Description | Owner |
|-----|------|---------|---------|--------|-------------|-------|
| sr11RdZWgbHTHxSroPALe6zgaT5A1K9LcE4nfsZS4gi | 0075  | v2.1.1 |  |  | Enable secp256r1 precompile |  |
| C97eKZygrkU4JxJsZdjgbUY7iQR7rKTr4NyDWo2E5pRm | 0128  | v2.0.7 |  |  | Feature Gate: Migrate Address Lookup Table to Core BPF |  |
| FKe75t4LXxGaQnVHdUKM6DSFifVVraGZ8LyNo7oPwy1Z | 0133  | v2.1.6 |  |  | Feature Gate: Syscall `GetEpochStake` |  |
| GJVDwRkUPNdk9QaK4VsU4g1N41QNxhy1hevjf8kz45Mq |   | v2.1.6 |  |  | Enable account data direct mapping |  |
| ffecLRhhakKSGhMuc6Fz2Lnfq4uT9q3iu9ZsNaPLxPc |   | v2.0.0 |  |  | Vote only on full fec sets |  |
| PaymEPK2oqwT9TXAVfadjztH2H6KfLEB9Hhd5Q5frvP | 0191  | v2.1.0 |  |  | Feature Gate: Charge fees for transactions that fail to load |  |
| C9oAhLxDBm3ssWtJx1yBGzPY55r2rArHmN1pbQn6HogH | 0170  | v2.1.10 |  |  | Reserve minimal CUs for builtins |  |
| B7H2caeia4ZFcpE3QcgMqbiWiBtWrdBRBSJ1DY6Ktxbq | 0182  | v2.1.8 |  |  | Consume requested CUs for sBPF failures |  |
| 2ry7ygxiYURULZCrypHhveanvP5tzZ4toRwVp89oCNSj |   | v2.0.0 |  |  | Validator applies cost tracker to blocks during replay |  |
| 9ypxGLzkMxi89eDerRKXWDXe44UY2z4hBig4mDhNq5Dp | 0159  | v2.1.0 |  |  | Feature Gate: Relax Precompile Failure Constraint |  |
| LtHaSHHsUge7EWTPVrmpuexKz6uVHZXZL6cgJa7W7Zn | 0215  | v2.2.0 |  |  | Accounts Lt Hash |  |
| LTsNAP8h1voEVVToMNBNqoiNQex4aqfUrbFhRH3mSQ2 | 0220  | v2.2.0 |  |  | Snapshots use Accounts Lt Hash |  |
| JE86WkYvTrzW8HgNmrHY7dFYpCmSptUpKupbo2AdQ9cG | 0166  | v2.2.0 |  |  | Feature Gate: Enables deployment and execution of SBPFv1 programs |  |
| F6UVKh1ujTEFK3en2SyAL3cdVnqko1FVEXWhmdLRu6WP | 0173, 0174  | v2.2.0 |  |  | Feature Gate: Enables deployment and execution of SBPFv2 programs |  |
| C8XZNs1bfzaiT3YDeXZJ7G5swQWQv7tVzDnCxtHvnSpw | 0178, 0179, 0189  | v2.2.0 |  |  | Feature Gate: Enables deployment and execution of SBPFv3 programs |  |
| FfgtauHUWKeXTzjXkua9Px4tNGBFHKZ9WaigM5VbbzFx | 0162  | v2.2.0 |  |  | Feature Gate: Remove accounts executable flag checks |  |
| HcW8ZjBezYYgvcbxNJwqv1t484Y2556qJsfNDWvJGZRH | 0163  | v2.2.0 |  |  | Feature Gate: Lift CPI Caller Restriction |  |
| 8Cb77yHjPWe9wuWUfXeh6iszFGCDGNCoFk3tprViYHNm | 0167  | v2.2.0 |  |  | Feature Gate: Enable loader-v4 |  |
| EmhbpdVtZ2hWRGFWBDjn2i3SJD8Z36z4mpMcZJEnebnP | 0167  | v2.2.0 |  |  | Feature Gate: Disable new loader-v3 deployments |  |
