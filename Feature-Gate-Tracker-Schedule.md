This schedule is generated automatically from the [Feature Gate Tracker](https://github.com/orgs/anza-xyz/projects/9/). Do not edit this page directly.

For access to the Feature Gate Tracker please contact the Anza devops team in [Solana Discord #devops](https://discord.com/channels/428295358100013066/560503042458517505).

## Version Floor
The version floor is the current minimum supported software version for a cluster. As new feature gates are activated, the version floor is raised to match the software release that the feature gate shipped in. For minor version updates on mainnet-beta the version floor will be raised (and activations will begin) two full epochs after 95% of stake adopts the new minor version.

|| Testnet  | Devnet   | Mainnet Beta |
| :-----: | :------: | :------: | :----------: |
| Current floor | v2.0.4  | v2.0.0 | v1.18.22 |
| Next expected floor * | -- | -- | -- |

\* These dates are tentative. Please keep an eye out for comms as the dates near


## Current Schedule
### Pending Mainnet Beta Activation
| Key | Version | Testnet | Devnet | Description | Owner |
|-----|---------|---------|--------|-------------|-------|
| 7uZBkJXJ1HkuP6R3MJfZs7mLwymBcDbKdqbF51ZWLier | v1.18.2 | 674 | 734 | Enable chained Merkle shreds | behzadnouri |
| tvcF6b1TRz353zKuhBjinZkKzjmihXmBAHJdjNYw1sQ | v1.18.8 | 675 | 735 | Timely vote credits | AshwinSekar |
| decoMktMcnmiq6t3u7g5BfgcQu91nKZr6RvMYf9z1Jb | v1.18.0 | 676 | 737 | Allow commission decreases at any time | joncinque |

### Pending Devnet Activation
| Key | Version | Testnet | Devnet | Description | Owner |
|-----|---------|---------|--------|-------------|-------|


### Pending Testnet Activation
| Key | Version | Testnet | Devnet | Description | Owner |
|-----|---------|---------|--------|-------------|-------|
| PERzQrt5gBD1XEe2c9XdFWqwgHY3mr7cYWbm5V772V8 | v2.0.9 |  |  | Partitioned Epoch Rewards with snapshot fix | CriesofCarrots |
| EenyoWx9UMXYKpR8mW5Jmfmy2fRjzUtM7NduYMY8bx33 |  |  |  | Enable account data direct mapping | alessandrod |
| ed9tNscbWLYBooxWA7FE2B5KHWs8A6sxfY8EzezEcoo | v2.0.4 |  |  | Use verify_strict for signature verification in ed25519 precompile | samkim-crypto |
| FuS3FPfJDKSNot99ECLXtp3rueq36hMNStJkPJwWodLh | v2.0.0 |  |  | error invalid curve/op id | samkim-crypto |
| BtVN7YjDzNE6Dk7kTT7YTDgMNUZTNgiSJgsdzAeTg2jF | v2.0.0 |  |  | Removing unwanted rounding in fee calculation | tao-stones |
| 3opE3EzAKnUftUDURkzMgwpNgimBAypW1mNDYH4x4Zg7 | v2.0.0 |  |  | Reward full priority fee to validators | tao-stones |
| 2ry7ygxiYURULZCrypHhveanvP5tzZ4toRwVp89oCNSj | v2.0.0 |  |  | Validator applies cost tracker to blocks during replay | tao-stones |
| zkhiy5oLowR7HY4zogXjCjeMXyruLqBwSWH21qcFtnv | v2.0.0 |  |  | Enable ZK ElGamal Proof program | samkim-crypto |
| 7bTK6Jis8Xpfrs8ZoUfiMDPazTcdPcTWheZFJTA5Z6X4 | v2.0.0 |  |  | SIMD0148: MoveStake and MoveLamports | 2501babe |
| ffecLRhhakKSGhMuc6Fz2Lnfq4uT9q3iu9ZsNaPLxPc | v2.0.0 |  |  | Vote only on full fec sets | AshwinSekar |
| 8U4skmMVnF6k2kMvrWbQuRUT3qQSiTYpSjqmhmgfthZu | v2.0.0 |  |  | Add new unwritable reserved accounts | jstarry |
| tSynMCspg4xFiCj1v3TDb4c7crMR5tSBhLz4sF7rrNA | v2.0.0 |  |  | This enables the vote program to start accepting this ix which would lead to divergence if not gated. | AshwinSekar |
| wLckV1a64ngtcKPRGU4S4grVTestXjmNjxBjaKZrAcn | 1.18 |  |  | cost model uses number of requested write locks | apfitzge |
| CLCoTADvV64PSrnR6QXty6Fwrt9Xc6EdxSJE4wLRePjq | v2.0.0 |  |  | SIMD0127: sol_get_sysvar | 2501babe |
| 7mScTYkJXsbdrcwTQRs7oeCSXoJm4WjzBsRyf8bCU3Np | v2.0.15 |  |  | Feature Gate: Syscall `GetEpochStake` | buffalojoec |
| 4eohviozzEeivk1y9UbrnekbAFMDQyJz5JjA9Y6gyvky | v2.0.7 |  |  | Feature Gate: Programify Feature Gate | buffalojoec |
| 9ypxGLzkMxi89eDerRKXWDXe44UY2z4hBig4mDhNq5Dp | v2.1.0 |  |  | Feature Gate: Relax Precompile Failure Constraint | jstarry |
| PaymEPK2oqwT9TXAVfadjztH2H6KfLEB9Hhd5Q5frvP | v2.1.0 |  |  | Feature Gate: Charge fees for transactions that fail to load | apfitzge |
| GDH5TVdbTPUpRnXaRyQqiKUa7uZAbZ28Q2N9bhbKoMLm |  |  |  | loosen cpi restrictions | jstarry |
