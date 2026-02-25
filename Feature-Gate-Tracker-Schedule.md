## Version Floor
The version floor is the current minimum supported software version for a cluster. As new feature gates are activated, the version floor is raised to match the software release that the feature gate shipped in. For minor version updates on mainnet-beta the version floor will be raised (and activations will begin) two full epochs after 95% of stake adopts the new minor version.

|| Testnet  | Devnet   | Mainnet Beta |
| :-----: | :------: | :------: | :----------: |
| Current floor | Agave: v3.1.7 <br> Frankendancer: v0.811.30108  | Agave: v3.1.0 <br> Frankendancer: v0.809.30106 | v3.0.0 |
| Next expected floor * | -- | Agave: v3.1.0 <br> Frankendancer: v0.812.30108 | Agave: v3.1.0 <br> Frankendancer: v0.806.30102 |

\* These dates are tentative. Please keep an eye out for comms as the dates near


## Current Schedule
### Pending Mainnet Beta Activation
| Key | SIMD | Agave Version | FD Version | Jito Version | Testnet | Devnet | Description | Owner |
|-----|------|---------------|------------|--------------|---------|--------|-------------|-------|
| H6iVbVaDZgDphcPbcZwc5LoznMPWQfnJ1AM7L1xzqvt5 | 0339  | v3.1.0 | v0.806.30102 | v3.1.0 | 906 | 1008 | SIMD-0339: Increase CPI Account Infos Limit | nbelenkov |
| fixfecLZYMfkGzwq6NJA11Yw6KYztzXiK9QcL3K78in | 0317  | v3.1.0 | v0.806.30102 | v3.1.0 | 906 | 1011 | SIMD-0317: Enforce 32 data + 32 coding shreds | bw-solana |
| 64ixypL1HPu8WtJhNSMb9mSgfFaJvsANuRkTbHyuLfnx | 0160  | v3.1.0 | v0.806.30102 | v3.1.0 | 906 | 1012 | SIMD-0160: Static Instruction Limit | tao-stones |
| poUdAqRXXsNmfqAZ6UqpjbeYgwBygbfQLEvWSqVhSnb | 0359  | v3.1.0 | v0.806.30102 | v3.1.0 | 906 | 1014 | SIMD-0359: Poseidon Syscall - Enforce Input Length | vadorovsky |
| bnYzodLwmybj7e1HAe98yZrdJTd7we69eMMLgCXqKZm | 0334  | v3.1.0 | v0.806.30102 | v3.1.0 | 906 | 1015 | SIMD-0334: Fix alt_bn128_pairing Syscall Length Check | samkim-crypto |
| rent6iVy6PDoViPBeJ6k5EJQrkj62h7DPyLbWGHwjrC | 0194  | v3.1.0 | v0.806.30102 | v3.1.0 | 907 | 1023 | SIMD-0194: Deprecate rent exemption threshold | deanmlittle |
| CHaChatUnR3s6cPyPMMGNJa3VdQQ8PNH2JqdD4LpCKnB | 0332  | v3.1.0 | v0.812.30108 | v3.1.0 | 909 | 1029 | SIMD-0332: Reduce ChaCha rounds for Turbine from 20 to 8 | alexpyattaev |

### Pending Devnet Activation
| Key | SIMD | Agave Version | FD Version | Jito Version | Testnet | Devnet | Description | Owner |
|-----|------|---------------|------------|--------------|---------|--------|-------------|-------|
| Gx4XFcrVMt4HUvPzTpTSVkdDVgcDSjKhDN1RqRS6KDuZ | 0185  | v3.1.0 | v0.811.30108 | v3.1.0 (need to update tip distribution program for VoteStateV4 parsing) | 910 |  | SIMD-0185: Vote Account V4 | buffalojoec |
| 5xXZc66h4UdB6Yq7FzdBxBiRAFMMScMLwHxk2QZDaNZL | 0321  | v3.1.0 | v0.806.30102 | v3.1.0 | 911 |  | SIMD-0321: Instruction Data Pointer in VM Register 2 | buffalojoec |
| 4WeHX6QoXCCwqbSFgi6dxnB6QsPo6YApaNTH7P4MLQ99 | 0083  | v3.1.7 | v0.811.30108 | v3.1.7 | 915 |  | SIMD-0083: Relax intrabatch account locks | 2501babe |


### Pending Testnet Activation
| Key | SIMD | Agave Version | FD Version | Jito Version | Testnet | Devnet | Description | Owner |
|-----|------|---------------|------------|--------------|---------|--------|-------------|-------|
| 76dHtohc2s5dR3ahJyBxs7eJJVipFkaPdih9CLgTTb4B | 0249  | v4.0.0 | TBD |  |  |  | SIMD-0249: Delay Commission Updates | joncinque |
| vbiddkDHTSHSvL8B21AetWvTBLxxUZ1FmU6DFjztyRn | 0340  | v4.0.0 | TBD |  |  |  | SIMD-0340 validate chained block id | AshwinSekar |
