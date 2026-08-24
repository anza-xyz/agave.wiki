## Version Floor
The version floor is the current minimum supported software version for a cluster. As new feature gates are activated, the version floor is raised to match the software release that the feature gate shipped in. For minor version updates on mainnet-beta the version floor will be raised (and activations will begin) two full epochs after 95% of stake adopts the new minor version.

|| Testnet  | Devnet   | Mainnet Beta |
| :-----: | :------: | :------: | :----------: |
| Current floor | Agave: v4.2.0-beta.1 <br> Frankendancer: v0.1102.40201 | Agave: v4.2.0-beta.1 <br> Frankendancer: v0.1102.40201 | Agave: v4.2.0-beta.1 <br> Frankendancer: v0.1102.40201 <br> Firedancer: v1.1.1 |
| Next expected floor * |  Agave: v4.2.0 <br> Frankendancer: v0.1105.40200 | Agave: v4.2.0 <br> Frankendancer: v0.1105.40200 | Agave: v4.2.0-beta.1 <br> Frankendancer: v0.1102.40201 |

\* These dates are tentative. Please keep an eye out for comms as the dates near


## Current Schedule
The schedule is also available in machine readable format: https://raw.githubusercontent.com/wiki/anza-xyz/agave/feature-gate-tracker-schedule.json

### Pending Mainnet Beta Activation
| Description | Key | Agave Version | FRD Version | FD Version | Jito Version | Testnet | Devnet | Owner |
|-------------|-----|---------------|-------------|------------|--------------|---------|--------|-------|
| SIMD-0525: Reduce Slot Time to 300ms | iBRLL3k18HST852F1Mf3Lv83waTNQmmqvKDxvYGwQFL | v4.2.0-beta.1 | v0.1102.40201 |v1.1.1 |  | 1002 | 1118 | bw-solana |
| SIMD-0525: Reduce Slot Time to 250ms | iBRLMc81UjRa8fn8A6eE8bJTnRbgQoPTynM51akENCV | v4.2.0-beta.1 | v0.1102.40201 |v1.1.1 |  | 1004 | 1123 | bw-solana |
| SIMD-0525: Reduce Slot Time to 200ms | iBRLjhJnkmDZgNoZRDMW11d8ZV7HvsL3vAyRjZB5npW | v4.2.0-beta.1 | v0.1102.40201 |v1.1.1 |  | 1006 | 1128 | bw-solana |
| SIMD-0512: SHA512 Syscall | s512oDwgx8hjMnaQjXfqqrZroVj4HvC6TkN3iSSWXCh | v4.1.0-beta.0 | v0.1001.40101 |v1.0 |  | 977 | 1092 | deanmlittle |
| SIMD-0460: Virtual Address Space Adjustments | 7VgiehxNxu53KdxgLspGQY8myE6f7UokaWa4jsGcaSz | v4.0.0-beta.0 | v0.903.40004 |v1.0 | v4.0.0-beta.0 | 957 | 1073 | Lichtso |
| Account Data Direct Mapping | CR3dVN2Yoo95Y96kLSTaziWDAQT2MNEpiWh5cqVq2pNE | v4.0.0-beta.0 | v0.903.40004 |v1.0 | v4.0.0-beta.0 | 958 | 1074 | Lichtso |
| SIMD-0449: Direct Account Pointers in Program Input | ptr9umikaeAS7ZBBp2fsfRhie16F1V2jCKA2y6gXNAK | v4.1.0-beta.0 | v0.1001.40101 |v1.0 |  | 981 | 1099 | febo |

### Pending Devnet Activation
| Description | Key | Agave Version | FRD Version | FD Version | Jito Version | Testnet | Devnet | Owner |
|-------------|-----|---------------|-------------|------------|--------------|---------|--------|-------|
| SIMD-0391: Upgrade BPF Stake Program to v5.1.0 (fixed-point warmup/cooldown) | s51VGwCAgebo2745DSUris72RavoLkXGUmVJosESCXr | v4.2.0-beta.0 | v0.1102.40201 |v26.08.0 |  | 1011 |  | grod220 |


### Pending Testnet Activation
| Description | Key | Agave Version | FRD Version | FD Version | Jito Version | Testnet | Devnet | Owner |
|-------------|-----|---------------|-------------|------------|--------------|---------|--------|-------|
| SIMD-0392: Relaxation of post-execution min_balance check | BY4JhHLahVzS9ynfDz4exzGPbVXhFmJvEyMWsXbDBqME | v4.2.0 | v0.1105.40200 |v26.08.0 |  |  |  | igor56D |
| SIMD-0437-1: Set lamports per byte to 6333 | 4a6f7o7iTcA8hRDCrPLkSatnt5Ykxiu36wo5p1Tt12wC | v4.2.0-beta.1 | v0.1105.40200 |v26.08.0 |  |  |  | igor56D |
| SIMD-0385: Transaction V1 | txv1aq4pp281K9um3tnPgkfX8UqtFT6wcVW3hNezGLL | v4.2.0-beta.0 | v0.1106.40201 |v26.08.0 |  |  |  | apfitzge |
| SIMD-0232: Custom Commission Collector | 3HcSrCTGXTUnrTueHi4DAwNuMxZSsm5xui2Ax3mgxHqf | v4.2.0-beta.0 | v0.1102.40201 |v26.08.0 |  |  |  | joncinque |
| SIMD-0437-2: Set lamports per byte to 5080 | 61BtM7BkDEE8Yq5fskEVAQT9mYA8qCejJWoLe5apqg81 | v4.2.0-beta.1 | v0.1105.40200 |v26.08.0 |  |  |  | igor56D |
