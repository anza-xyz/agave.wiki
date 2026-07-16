## Version Floor
The version floor is the current minimum supported software version for a cluster. As new feature gates are activated, the version floor is raised to match the software release that the feature gate shipped in. For minor version updates on mainnet-beta the version floor will be raised (and activations will begin) two full epochs after 95% of stake adopts the new minor version.

|| Testnet  | Devnet   | Mainnet Beta |
| :-----: | :------: | :------: | :----------: |
| Current floor | Agave: v4.1.0-beta.0 <br> Frankendancer: v0.1001.40101 | Agave: v4.1.0-beta.0 <br> Frankendancer: v0.1001.40101 | Agave: v4.1-beta.0 <br> Frankendancer: 0.1004.0-rc.40101 |
| Next expected floor * |  Agave: v4.2.0-beta.0 <br> Frankendancer: TBD| Agave: v4.2.0-beta.0 <br> Frankendancer: TBD | Agave: v4.1.0-beta.1 <br> Frankendancer: v0.1001.40101 |

\* These dates are tentative. Please keep an eye out for comms as the dates near


## Current Schedule
### Pending Mainnet Beta Activation
| Key | SIMD | Agave Version | FRD Version | FD Version | Jito Version | Testnet | Devnet | Description | Owner |
|-----|------|---------------|-------------|------------|--------------|---------|--------|-------------|-------|
| Eg7tXEwMZzS98xaZ1YHUbdRHsaYZiCsSaR6sKgxreoaj | 0291  | v4.1.0-beta.0 | v0.1001.40101 |v1.0 |  | 977 | 1093 | SIMD-0291: Commission rate in basis points | buffalojoec |
| disCA4efguFL6Wqa4pGdG7jpjC7C5uiKzKnhEBqchBe | 0337  | v4.1.0-beta.0 | v0.1001.40101 |v1.0 |  | 978 | 1095 | SIMD-0337: Markers for Alpenglow Fast Leader Handover, DATA_COMPLETE_SHRED placement rules | AshwinSekar |
| VAT9huvhPjRN9cyrPytq9rwvEJ3J4ADtjdncgZRyANJ | 0357  | v4.1.0-beta.0 | v0.1001.40101 |v1.0 |  | 979 | 1096 | SIMD-0357: Alpenglow VAT implementation | AshwinSekar |
| LTDSzjZKFJMKHYpNycG1FrWwGGTaFFwqEFjB5GGLNVD | 0186  | v4.1.0-beta.1 | v0.1001.40101 |v1.0 |  | 980 | 1098 | SIMD-0186 Amendment: Define fee-only semantics | 2501babe |
| P1BCUMpAC7V2GRBRiJCNUgpMyWZhoqt3LKo712ePqsz | 0286  | v3.0.0 | v0.709.30000 |v1.0 |  | 983 | 1100 | SIMD-0286: Raise Block Limits to 100M CU | bw-solana |
| s512oDwgx8hjMnaQjXfqqrZroVj4HvC6TkN3iSSWXCh | 0512  | v4.1.0-beta.0 | v0.1001.40101 |v1.0 |  | 977 | 1092 | SIMD-0512: SHA512 Syscall | deanmlittle |
| 7VgiehxNxu53KdxgLspGQY8myE6f7UokaWa4jsGcaSz | 0460  | v4.0.0-beta.0 | v0.903.40004 |v1.0 | v4.0.0-beta.0 | 957 | 1073 | SIMD-0460: Virtual Address Space Adjustments | Lichtso |
| CR3dVN2Yoo95Y96kLSTaziWDAQT2MNEpiWh5cqVq2pNE |   | v4.0.0-beta.0 | v0.903.40004 |v1.0 | v4.0.0-beta.0 | 958 | 1074 | Account Data Direct Mapping | Lichtso |
| ptr9umikaeAS7ZBBp2fsfRhie16F1V2jCKA2y6gXNAK | 0449  | v4.1.0-beta.0 | v0.1001.40101 |v1.0 |  | 981 | 1099 | SIMD-0449: Direct Account Pointers in Program Input | febo |

### Pending Devnet Activation
| Key | SIMD | Agave Version | FRD Version | FD Version | Jito Version | Testnet | Devnet | Description | Owner |
|-----|------|---------------|-------------|------------|--------------|---------|--------|-------------|-------|


### Pending Testnet Activation
| Key | SIMD | Agave Version | FRD Version | FD Version | Jito Version | Testnet | Devnet | Description | Owner |
|-----|------|---------------|-------------|------------|--------------|---------|--------|-------------|-------|
| iBRL5RuWhw4yqaAZu96RUULHckHTZAoe2b77qaV38JZ | 0525  | v4.2.0-beta.1 | v0.1102.40201 |v1.1.0 |  |  |  | SIMD-0525: Reduce Slot Time to 350ms | bw-solana |
| iBRLL3k18HST852F1Mf3Lv83waTNQmmqvKDxvYGwQFL | 0525  | v4.2.0-beta.1 | v0.1102.40201 |v1.1.0 |  |  |  | SIMD-0525: Reduce Slot Time to 300ms | bw-solana |
| iBRLMc81UjRa8fn8A6eE8bJTnRbgQoPTynM51akENCV | 0525  | v4.2.0-beta.1 | v0.1102.40201 |v1.1.0 |  |  |  | SIMD-0525: Reduce Slot Time to 250ms | bw-solana |
| iBRLjhJnkmDZgNoZRDMW11d8ZV7HvsL3vAyRjZB5npW | 0525  | v4.2.0-beta.1 | v0.1102.40201 |v1.1.0 |  |  |  | SIMD-0525: Reduce Slot Time to 200ms | bw-solana |
