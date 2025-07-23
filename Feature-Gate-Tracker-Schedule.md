## Version Floor
The version floor is the current minimum supported software version for a cluster. As new feature gates are activated, the version floor is raised to match the software release that the feature gate shipped in. For minor version updates on mainnet-beta the version floor will be raised (and activations will begin) two full epochs after 95% of stake adopts the new minor version.

|| Testnet  | Devnet   | Mainnet Beta |
| :-----: | :------: | :------: | :----------: |
| Current floor | v2.2.16  | v2.2.16 | v2.2.16 |
| Next expected floor * | -- | -- | -- |

\* These dates are tentative. Please keep an eye out for comms as the dates near


## Current Schedule
### Pending Mainnet Beta Activation
| Key | SIMD | Agave Version | FD Version | Jito Version | Testnet | Devnet | Description | Owner |
|-----|------|---------------|------------|--------------|---------|--------|-------------|-------|
| 6M4oQ6eXneVhtLoiAr4yRYQY43eVLjrKbiDZDJc892yk | 0196  | v2.1.10 | v0.503.20214 |  | 813 | 917 | Feature Gate: Migrate Stake program to Core BPF | 2501babe |

### Pending Devnet Activation
| Key | SIMD | Agave Version | FD Version | Jito Version | Testnet | Devnet | Description | Owner |
|-----|------|---------------|------------|--------------|---------|--------|-------------|-------|
| F6UVKh1ujTEFK3en2SyAL3cdVnqko1FVEXWhmdLRu6WP | 0173, 0174  | v2.2.0 | v0.503.20214 | v2.2.0 | 814 |  | Feature Gate: Enables deployment and execution of SBPFv2 programs | Lichtso |
| bn2puAyxUx6JUabAxYdKdJ5QHbNNmKw8dCGuGCyRrFN | 0222  | v2.2.0 | v0.503.20214 |  | 816 |  | Fix alt_bn128_multiplication input length | samkim-crypto |


### Pending Testnet Activation
| Key | SIMD | Agave Version | FD Version | Jito Version | Testnet | Devnet | Description | Owner |
|-----|------|---------------|------------|--------------|---------|--------|-------------|-------|
| 5JsG4NWH8Jbrqdd8uL6BNwnyZK3dQSoieRXG5vmofj9y | 0180  | v2.3.0 | no fd release yet |  |  |  | SIMD-0180: Use Vote Account Address To Key Leader Schedule | jstarry |
| sProgVaNWkYdP2eTRAy1CPrgb3b9p8yXCASrPEqo6VJ | 0204  | v2.3.0 |  |  |  |  | SIMD-0204: Enable slashable event verification | AshwinSekar |
