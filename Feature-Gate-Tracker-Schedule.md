## Version Floor
The version floor is the current minimum supported software version for a cluster. As new feature gates are activated, the version floor is raised to match the software release that the feature gate shipped in. For minor version updates on mainnet-beta the version floor will be raised (and activations will begin) two full epochs after 95% of stake adopts the new minor version.

|| Testnet  | Devnet   | Mainnet Beta |
| :-----: | :------: | :------: | :----------: |
| Current floor | Agave: v4.0.0-beta.0 <br> Frankendancer: v0.902.40002 | Agave: v3.1.7 <br> Frankendancer: v0.812.30108 | Agave: v3.1.0 <br> Frankendancer: v0.812.30108 |
| Next expected floor * | Agave: v4.0.0-beta.0 <br> Frankendancer: v0.903.40004 | Agave: v4.0.0-beta.0 <br> Frankendancer: v0.902.40002 | -- |

\* These dates are tentative. Please keep an eye out for comms as the dates near


## Current Schedule
### Pending Mainnet Beta Activation
| Key | SIMD | Agave Version | FD Version | Jito Version | Testnet | Devnet | Description | Owner |
|-----|------|---------------|------------|--------------|---------|--------|-------------|-------|
| 5xXZc66h4UdB6Yq7FzdBxBiRAFMMScMLwHxk2QZDaNZL | 0321  | v3.1.0 | 0.1 | v3.1.0 | 911 | 1034 | SIMD-0321: Instruction Data Pointer in VM Register 2 | buffalojoec |
| 4WeHX6QoXCCwqbSFgi6dxnB6QsPo6YApaNTH7P4MLQ99 | 0083  | v3.1.7 | 0.1 | v3.1.7 | 915 | 1036 | SIMD-0083: Relax intrabatch account locks | 2501babe |
| rexav5eNTUSNT1K2N7cfRjnthwhcP5BC25v2tA4rW4h | 0444  | v3.1.7 | 0.1 | v3.1.7 | 928 | 1043 | SIMD-0444: Relax program data account check in migration | febo |
| ptokFjwyJtrwCa9Kgo9xoDS59V4QccBGEaRFnRPnSdP | 0266  | v3.1.7 | 0.1 | v3.1.7 | 930 | 1044 | SIMD-0266: Efficient Token program | febo |

### Pending Devnet Activation
| Key | SIMD | Agave Version | FD Version | Jito Version | Testnet | Devnet | Description | Owner |
|-----|------|---------------|------------|--------------|---------|--------|-------------|-------|
| 6sPDzwyARRExKH52LECxcGoqziH8G7SZofwuxi8Ja331 | 0312  | v4.0.0-beta.0 | 0.1 |  | 935 |  | SIMD-0312: CreateAccountAllowPrefund | joncinque |
| 2GCrNXbzmt4xrwdcKS2RdsLzsgu4V5zHAemW57pcHT6a | 0458  | v4.0.0-beta.0 | 0.1 |  | 936 |  | SIMD-0458: Stop use static SimpleVote transaction cost | tao-stones |


### Pending Testnet Activation
| Key | SIMD | Agave Version | FD Version | Jito Version | Testnet | Devnet | Description | Owner |
|-----|------|---------------|------------|--------------|---------|--------|-------------|-------|
| zkexuyPRdyTVbZqEAREueqL2xvvoBhRgth9xGSc1tMN |   | v4.0.0-beta.0 | 0.1 |  |  |  | Re-enables zk-elgamal-proof program | samkim-crypto |
| bn2oPgpkzQPT3tohMaAsMVGjhDmmDa4jCaVPqCFmtxM | 0284  | v4.0.0-beta.0 | 0.1 |  |  |  | SIMD-0284: Add little-endian compatibility for alt_bn128 | samkim-crypto |
| bn1hKNURMGQaQoEVxahcEAcqiX3NwRs6hgKKNSLeKxH | 0302  | v4.0.0-beta.0 | 0.1 |  |  |  | SIMD-0302: Add alt_bn128 G2 syscalls | samkim-crypto |
| 6aHuNsUmwSzCEMjrBzBCYaxHAyAcQBjVES92JigHBDuC | 0406  | v4.0.0-beta.0 | 0.1 |  |  |  | SIMD-0406: Maximum instruction accounts | LucasSte |
| 2uxQgtKa2ECHGs67Zdj7dgmzn2w9HiqhdcedwCWfYzzq | 0387  | v4.0.0-beta.0 | 0.1 |  |  |  | SIMD-0387: BLS Pubkey Management in Vote Account | buffalojoec |
| b1sgUiJ3qu7hYm3tNDyyqZNQd6gLGJmJppnLNa93PCQ | 0388  | v4.0.0-beta.2 | 0.1 |  |  |  | SIMD-0388: BLS12-381 syscalls | samkim-crypto |
| shredXP8xLjJWp1AWh3gAFsFn4GSH1vohhCMDHw5koU | 0337  | v4.0.0-beta.3 | 0.1 |  |  |  | SIMD-0337: Markers for Alpenglow Fast Leader Handover, DATA_COMPLETE_SHRED placement rules | ksn6 |
| 76dHtohc2s5dR3ahJyBxs7eJJVipFkaPdih9CLgTTb4B | 0249  | v4.0.0-beta.0 | 0.1 |  |  |  | SIMD-0249: Delay Commission Updates | joncinque |
| VATtb1DepUwdPh5bFVasdtkbeDNsftZSRzr2aKpKWJA | 0357  | TBD | 0.1 |  |  |  | SIMD-0357: Alpenglow VAT implementation | AshwinSekar |
| STk5Xj8hdAx3sTzmtJ3QysKkq6X2A3yj73JtxttiRyk | 490  | v4.0.0-beta.3 |  |  |  |  | SIMD-0490: Upgrade BPF Stake Program to v5.0.0 | 2501babe |
| vcmrbYbiMVKaq1snKP6eCacNDcr6qZvpCNUjmk6gxvZ | 0340  | TBD | 0.1 |  |  |  | SIMD-0340 validate chained block id | AshwinSekar |
| EDGMC5kxFxGk4ixsNkGt8bW7QL5hDMXnbwaZvYMwNfzF | 0459  | v4.0.0-beta.0 | 0.1 |  |  |  | SIMD-0459: Syscall Parameter Address Restrictions | Lichtso |
| 7VgiehxNxu53KdxgLspGQY8myE6f7UokaWa4jsGcaSz | 0460  | v4.0.0-beta.0 | 0.1 |  |  |  | SIMD-0460: Virtual Address Space Adjustments | Lichtso |
| CR3dVN2Yoo95Y96kLSTaziWDAQT2MNEpiWh5cqVq2pNE |   | v4.0.0-beta.0 | 0.1 |  |  |  | Account Data Direct Mapping | Lichtso |
