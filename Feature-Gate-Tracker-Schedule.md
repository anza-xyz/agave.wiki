## Version Floor
The version floor is the current minimum supported software version for a cluster. As new feature gates are activated, the version floor is raised to match the software release that the feature gate shipped in. For minor version updates on mainnet-beta the version floor will be raised (and activations will begin) two full epochs after 95% of stake adopts the new minor version.

|| Testnet  | Devnet   | Mainnet Beta |
| :-----: | :------: | :------: | :----------: |
| Current floor | Agave: v4.2.0-beta.1 <br> Frankendancer: v0.1102.40201 | Agave: v4.2.0-beta.1 <br> Frankendancer: v0.1102.40201 | Agave: v4.1-beta.0 <br> Frankendancer: 0.1004.0-rc.40101 |
| Next expected floor * |  Agave: v4.2.0 <br> Frankendancer: v0.1105.40200 | Agave: v4.2.0 <br> Frankendancer: v0.1105.40200 | Agave: v4.2.0-beta.1 <br> Frankendancer: v0.1102.40201 |

\* These dates are tentative. Please keep an eye out for comms as the dates near


## Current Schedule
### Pending Mainnet Beta Activation
| Description | Key | SIMD | Agave Version | FRD Version | FD Version | Jito Version | Testnet | Devnet | Owner |
|-------------|-----|------|---------------|-------------|------------|--------------|---------|--------|-------|
| SIMD-0525: Reduce Slot Time to 350ms | iBRL5RuWhw4yqaAZu96RUULHckHTZAoe2b77qaV38JZ | 0525  | v4.2.0-beta.1 | v0.1102.40201 |v1.1.1 |  | 1000 | 1115 | bw-solana |
| SIMD-0525: Reduce Slot Time to 300ms | iBRLL3k18HST852F1Mf3Lv83waTNQmmqvKDxvYGwQFL | 0525  | v4.2.0-beta.1 | v0.1102.40201 |v1.1.1 |  | 1002 | 1118 | bw-solana |
| SIMD-0512: SHA512 Syscall | s512oDwgx8hjMnaQjXfqqrZroVj4HvC6TkN3iSSWXCh | 0512  | v4.1.0-beta.0 | v0.1001.40101 |v1.0 |  | 977 | 1092 | deanmlittle |
| SIMD-0460: Virtual Address Space Adjustments | 7VgiehxNxu53KdxgLspGQY8myE6f7UokaWa4jsGcaSz | 0460  | v4.0.0-beta.0 | v0.903.40004 |v1.0 | v4.0.0-beta.0 | 957 | 1073 | Lichtso |
| Account Data Direct Mapping | CR3dVN2Yoo95Y96kLSTaziWDAQT2MNEpiWh5cqVq2pNE |   | v4.0.0-beta.0 | v0.903.40004 |v1.0 | v4.0.0-beta.0 | 958 | 1074 | Lichtso |
| SIMD-0449: Direct Account Pointers in Program Input | ptr9umikaeAS7ZBBp2fsfRhie16F1V2jCKA2y6gXNAK | 0449  | v4.1.0-beta.0 | v0.1001.40101 |v1.0 |  | 981 | 1099 | febo |

### Pending Devnet Activation
| Description | Key | SIMD | Agave Version | FRD Version | FD Version | Jito Version | Testnet | Devnet | Owner |
|-------------|-----|------|---------------|-------------|------------|--------------|---------|--------|-------|
| SIMD-0525: Reduce Slot Time to 250ms | iBRLMc81UjRa8fn8A6eE8bJTnRbgQoPTynM51akENCV | 0525  | v4.2.0-beta.1 | v0.1102.40201 |v1.1.1 |  | 1004 |  | bw-solana |
| SIMD-0525: Reduce Slot Time to 200ms | iBRLjhJnkmDZgNoZRDMW11d8ZV7HvsL3vAyRjZB5npW | 0525  | v4.2.0-beta.1 | v0.1102.40201 |v1.1.1 |  | 1006 |  | bw-solana |


### Pending Testnet Activation
| Description | Key | SIMD | Agave Version | FRD Version | FD Version | Jito Version | Testnet | Devnet | Owner |
|-------------|-----|------|---------------|-------------|------------|--------------|---------|--------|-------|
| SIMD-0392: Relaxation of post-execution min_balance check | BY4JhHLahVzS9ynfDz4exzGPbVXhFmJvEyMWsXbDBqME | 0392  | v4.2.0 | v0.1105.40200 |v26.08.0 |  |  |  | igor56D |
