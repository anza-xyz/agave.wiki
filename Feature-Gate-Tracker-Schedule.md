## Version Floor
The version floor is the current minimum supported software version for a cluster. As new feature gates are activated, the version floor is raised to match the software release that the feature gate shipped in. For minor version updates on mainnet-beta the version floor will be raised (and activations will begin) two full epochs after 95% of stake adopts the new minor version.

|| Testnet  | Devnet   | Mainnet Beta |
| :-----: | :------: | :------: | :----------: |
| Current floor | v2.2.8  | v2.2.6 | v2.1.10 |
| Next expected floor * | -- | v2.2.8 | v2.2.6 |

\* These dates are tentative. Please keep an eye out for comms as the dates near


## Current Schedule
### Pending Mainnet Beta Activation
| Key | SIMD | Agave Version | FD Version | Jito Version | Testnet | Devnet | Description | Owner |
|-----|------|---------------|------------|--------------|---------|--------|-------------|-------|
| srremy31J5Y25FrAApwVb9kZcfXbusYMMsvTK9aWv5q | 0075  | v2.2.6 | v0.503.20214 |  | 783 | 881 | Enable secp256r1 precompile | samkim-crypto |
| RENtePQcDLrAbxAsP3k8dwVcnNYQ466hi2uKvALjnXx | 0267  | v2.2.8 | v0.503.20214 | v2.2.8 | 785 |  | Sets rent_epoch to a constant in the VM | brooksprumo |

### Pending Devnet Activation
| Key | SIMD | Agave Version | FD Version | Jito Version | Testnet | Devnet | Description | Owner |
|-----|------|---------------|------------|--------------|---------|--------|-------------|-------|
| LTHasHQX6661DaDD4S6A2TFi6QBuiwXKv66fB1obfHq | 0215  | v2.2.6 | v0.503.20214 | v2.2.6 | 789 |  | Accounts Lt Hash | brooksprumo |
| LTdLt9Ycbyoipz5fLysCi1NnDnASsZfmJLJXts5ZxZz | 0223  | v2.2.1 | v0.503.20214 | v2.2.1 |  |  | Removes Accounts Delta Hash | brooksprumo |
| 2B2SBNbUcr438LtGXNcJNBP2GBSxjx81F945SdSkUSfC | 0175  | v2.2.6 | v0.503.20214 | v2.2.6 |  |  | SIMD-0175: Disable partitioned rent collection | jstarry |


### Pending Testnet Activation
| Key | SIMD | Agave Version | FD Version | Jito Version | Testnet | Devnet | Description | Owner |
|-----|------|---------------|------------|--------------|---------|--------|-------------|-------|
| JE86WkYvTrzW8HgNmrHY7dFYpCmSptUpKupbo2AdQ9cG | 0166  | v2.2.0 | v0.503.20214 | v2.2.0 |  |  | Feature Gate: Enables deployment and execution of SBPFv1 programs | Lichtso |
| F6UVKh1ujTEFK3en2SyAL3cdVnqko1FVEXWhmdLRu6WP | 0173, 0174  | v2.2.0 | v0.503.20214 | v2.2.0 |  |  | Feature Gate: Enables deployment and execution of SBPFv2 programs | Lichtso |
| C8XZNs1bfzaiT3YDeXZJ7G5swQWQv7tVzDnCxtHvnSpw | 0178, 0179, 0189  | v2.2.0 | v0.503.20214 | v2.2.0 |  |  | Feature Gate: Enables deployment and execution of SBPFv3 programs | Lichtso |
| FXs1zh47QbNnhXcnB6YiAQoJ4sGB91tKF3UFHLcKT7PM | 0162  | v2.2.0 | v0.503.20214 |  |  |  | Feature Gate: Remove accounts executable flag checks | Lichtso |
| HcW8ZjBezYYgvcbxNJwqv1t484Y2556qJsfNDWvJGZRH | 0163  | v2.2.0 | v0.503.20214 | v2.2.0 |  |  | Feature Gate: Lift CPI Caller Restriction | Lichtso |
| 8Cb77yHjPWe9wuWUfXeh6iszFGCDGNCoFk3tprViYHNm | 0167  | v2.2.0 | v0.503.20214 | v2.2.0 |  |  | Feature Gate: Enable loader-v4 | Lichtso |
| EmhbpdVtZ2hWRGFWBDjn2i3SJD8Z36z4mpMcZJEnebnP | 0167  | v2.2.0 | v0.503.20214 |  |  |  | Feature Gate: Disable new loader-v3 deployments | Lichtso |
| LTsNAP8h1voEVVToMNBNqoiNQex4aqfUrbFhRH3mSQ2 | 0220  | v2.2.0 | v0.503.20214 | v2.2.0 |  |  | Snapshots use Accounts Lt Hash | brooksprumo |
| 5KLGJSASDVxKPjLCDWNtnABLpZjsQSrYZ8HKwcEdAMC8 |   | v2.2.8 | no release yet |  |  |  | drop unchained Merkle shreds | AshwinSekar |
| 6oMCUgfY6BzZ6jwB681J6ju5Bh6CjVXbd7NeWYqiXBSu | 0256  | v2.2.7 | no release yet |  |  |  | Raise Block Limits to 60M CU | bw-solana |
| 6M4oQ6eXneVhtLoiAr4yRYQY43eVLjrKbiDZDJc892yk | 0196  | v2.1.10 | v0.503.20214 |  |  |  | Feature Gate: Migrate Stake program to Core BPF | 2501babe |
| GJVDwRkUPNdk9QaK4VsU4g1N41QNxhy1hevjf8kz45Mq |   | v2.1.6 | v0.503.20214 |  |  |  | Enable account data direct mapping | Lichtso |
