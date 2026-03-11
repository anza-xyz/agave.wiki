## Version Floor
The version floor is the current minimum supported software version for a cluster. As new feature gates are activated, the version floor is raised to match the software release that the feature gate shipped in. For minor version updates on mainnet-beta the version floor will be raised (and activations will begin) two full epochs after 95% of stake adopts the new minor version.

|| Testnet  | Devnet   | Mainnet Beta |
| :-----: | :------: | :------: | :----------: |
| Current floor | Agave: v3.1.7 <br> Frankendancer: v0.812.30108  | Agave: v3.1.0 <br> Frankendancer: v0.812.30108 | Agave: v3.1.0 <br> Frankendancer: v0.806.30102 |
| Next expected floor * | -- | Agave: v3.1.7 <br> Frankendancer: v0.812.30108 | -- |

\* These dates are tentative. Please keep an eye out for comms as the dates near


## Current Schedule
### Pending Mainnet Beta Activation
| Key | SIMD | Agave Version | FD Version | Jito Version | Testnet | Devnet | Description | Owner |
|-----|------|---------------|------------|--------------|---------|--------|-------------|-------|
| poUdAqRXXsNmfqAZ6UqpjbeYgwBygbfQLEvWSqVhSnb | 0359  | v3.1.0 | v0.806.30102 | v3.1.0 | 906 | 1014 | SIMD-0359: Poseidon Syscall - Enforce Input Length | vadorovsky |
| bnYzodLwmybj7e1HAe98yZrdJTd7we69eMMLgCXqKZm | 0334  | v3.1.0 | v0.806.30102 | v3.1.0 | 906 | 1015 | SIMD-0334: Fix alt_bn128_pairing Syscall Length Check | samkim-crypto |
| rent6iVy6PDoViPBeJ6k5EJQrkj62h7DPyLbWGHwjrC | 0194  | v3.1.0 | v0.806.30102 | v3.1.0 | 907 | 1023 | SIMD-0194: Deprecate rent exemption threshold | deanmlittle |
| CHaChatUnR3s6cPyPMMGNJa3VdQQ8PNH2JqdD4LpCKnB | 0332  | v3.1.0 | v0.812.30108 | v3.1.0 | 909 | 1029 | SIMD-0332: Reduce ChaCha rounds for Turbine from 20 to 8 | alexpyattaev |
| Gx4XFcrVMt4HUvPzTpTSVkdDVgcDSjKhDN1RqRS6KDuZ | 0185  | v3.1.0 | v0.811.30108 | v3.1.0 (need to update tip distribution program for VoteStateV4 parsing) | 910 | 1033 | SIMD-0185: Vote Account V4 | buffalojoec |
| 5xXZc66h4UdB6Yq7FzdBxBiRAFMMScMLwHxk2QZDaNZL | 0321  | v3.1.0 | v0.806.30102 | v3.1.0 | 911 | 1034 | SIMD-0321: Instruction Data Pointer in VM Register 2 | buffalojoec |
| 4WeHX6QoXCCwqbSFgi6dxnB6QsPo6YApaNTH7P4MLQ99 | 0083  | v3.1.7 | v0.811.30108 | v3.1.7 | 915 | 1036 | SIMD-0083: Relax intrabatch account locks | 2501babe |

### Pending Devnet Activation
| Key | SIMD | Agave Version | FD Version | Jito Version | Testnet | Devnet | Description | Owner |
|-----|------|---------------|------------|--------------|---------|--------|-------------|-------|


### Pending Testnet Activation
| Key | SIMD | Agave Version | FD Version | Jito Version | Testnet | Devnet | Description | Owner |
|-----|------|---------------|------------|--------------|---------|--------|-------------|-------|
| 2GCrNXbzmt4xrwdcKS2RdsLzsgu4V5zHAemW57pcHT6a | 0458  | v4.0.0 |  |  |  |  | SIMD-0458: Stop use static SimpleVote transaction cost | tao-stones |
| 8MhfKhoZEoiySpVe248bDkisyEcBA7JQLyUS94xoTSqN | 0337  | v3.1.0 |  |  |  |  | SIMD-0337: Markers for Alpenglow Fast Leader Handover, DATA_COMPLETE_SHRED placement rules | ksn6 |
| 6sPDzwyARRExKH52LECxcGoqziH8G7SZofwuxi8Ja331 | 0312  | v4.0.0 |  |  |  |  | SIMD-0312: CreateAccountAllowPrefund | joncinque |
| bn2oPgpkzQPT3tohMaAsMVGjhDmmDa4jCaVPqCFmtxM | 0284  | v4.0.0 |  |  |  |  | SIMD-0284: Add little-endian compatibility for alt_bn128 | samkim-crypto |
| bn1hKNURMGQaQoEVxahcEAcqiX3NwRs6hgKKNSLeKxH | 0302  | v4.0.0 |  |  |  |  | SIMD-0302: Add alt_bn128 G2 syscalls | samkim-crypto |
| 76dHtohc2s5dR3ahJyBxs7eJJVipFkaPdih9CLgTTb4B | 0249  | v4.0.0 |  |  |  |  | SIMD-0249: Delay Commission Updates | joncinque |
| 6aHuNsUmwSzCEMjrBzBCYaxHAyAcQBjVES92JigHBDuC | 0406  | v4.0.0 |  |  |  |  | SIMD-0406: Maximum instruction accounts | LucasSte |
| vbiddkDHTSHSvL8B21AetWvTBLxxUZ1FmU6DFjztyRn | 0340  | v4.0.0 |  |  |  |  | SIMD-0340 validate chained block id | AshwinSekar |
| b1sraWPVFdcUizB2LV5wQTeMuK8M313bi5bHjco5eVU | 0388  | v4.0.0 |  |  |  |  | SIMD-0388: BLS12-381 syscalls | samkim-crypto |
| rexav5eNTUSNT1K2N7cfRjnthwhcP5BC25v2tA4rW4h | 0444  | v3.1.8 |  |  |  |  | SIMD-0444: Relax program data account check in migration | febo |
| 2uxQgtKa2ECHGs67Zdj7dgmzn2w9HiqhdcedwCWfYzzq | 0387  | v4.0.0 |  |  |  |  | SIMD-0387: BLS Pubkey Management in Vote Account | buffalojoec |
| VATtb1DepUwdPh5bFVasdtkbeDNsftZSRzr2aKpKWJA | 0357  | v4.0.0 |  |  |  |  | SIMD-0357: Alpenglow VAT implementation | AshwinSekar |
| ptokFjwyJtrwCa9Kgo9xoDS59V4QccBGEaRFnRPnSdP | 0266  | v3.1.8 |  |  |  |  | SIMD-0266: Efficient Token program | febo |
| zkexuyPRdyTVbZqEAREueqL2xvvoBhRgth9xGSc1tMN |   | v4.0.0 |  |  |  |  | Re-enables zk-elgamal-proof program | samkim-crypto |
| ptrXWLkSDMZZmZN8GAT6W5yW4EvYByfw6cRRHbXwQNS | 0449  |  |  |  |  |  | SIMD-0449: Direct Account Pointers in Program Input | febo |
