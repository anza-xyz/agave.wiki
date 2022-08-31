# Feature Activation Schedule

The scheduling of feature activations is be based on the following principles:

- Relative priority
- The same order on each network

Those two principles will not always agree, exceptions will occur.

Feature activation so far has been ad-hoc, to help organize and communicate the upcoming feature activations the following table will indicate which features will be activated next and on which networks.

- Features are ordered by priority, highest at the top, priority might change and circumvent activation.
- When a feature is activated on a network, the epoch will be added to the table by the person who activated the feature.
- The feature in the first row is implicitly next to be activated on mainnet beta
- Once a feature is activated on mainnet beta the person who activated the feature must remove it from the table.
- Feature owners are responsible for inserting their features into this list following the above principles, exceptions will occur, get consensus from others before re-ordering priority.
- Some features will need to be soaked before being activated on the next network, soaking will delay all lower-priority features, exceptions will occur.
- Features should be activated one at a time per network, exceptions will occur.


To determine which feature will be activated next:

- Features must be activated on Testnet, then Devnet, then mainnet beta
- For each network, the next feature that has not been enabled will be enabled next


### Example
Given the following schedule:

* nWBqjr3gpETbiaVj3CBJ3HFC5TMdnJDGt21hnvSTvVZ will be activated on testnet next
* DpJREPyuMZ5nDfU6H3WTqSqUFSXAfw8u7xqmWtEwJDcP will be activated on devnet next
* 7GUcYgq4tVtaqNCKT3dho9r4665Qp5TxCZ27Qgjx3829 will be activated on mainnet beta next

| Key | Testnet | Devnet | Description | Version |
|-----|---------|--------|-------------|---------|
| 7GUcYgq4tVtaqNCKT3dho9r4665Qp5TxCZ27Qgjx3829 | 331 | 332 | Executables incur CPI data costs | v1.10.24 |
| DpJREPyuMZ5nDfU6H3WTqSqUFSXAfw8u7xqmWtEwJDcP | 333 |     | quick bail on panic | v1.10.25 |
| 7g9EUwj4j7CS21Yx1wvgWLjSZeh5aPq8x9kpoPwXM8n8 | 334 |     | limit secp256k1 recovery id | v1.10.3 |
| nWBqjr3gpETbiaVj3CBJ3HFC5TMdnJDGt21hnvSTvVZ  |     |     | check physical overlapping regions | v1.10.1 |

## Version Ceiling
The version ceiling is the currently recommended software version for a cluster.  A feature introduced in any higher software version is **incompatible** with the given cluster

| Testnet  | Devnet   | Mainnet Beta |
| :------: | :------: | :----------: |
| v1.11.5 | v1.10.34 | v1.10.34     |

## Current Schedule

| Key | Testnet | Devnet | Description | Version |
|-----|---------|--------|-------------|---------|
| **Features below are pending Mainnet Beta activation** | - | - | - | - |
| 2jXx2yDmGysmBKfKYNgLj2DQyAQv6mMk2BPh4eSbyB4H | 277 | 339 | deprecate fee calculator | v1.10.0 |
| HyrbKftCdJ5CrUfEti6x26Cj7rZLNe32weugk7tLcWb8 | 337 | 346 | syscalls use saturated math | v1.10.1 |
| 21AWDosvp3pBamFW91KB35pNoaoZVTM7ess8nr2nt53B | 212 | 163 | merge NonceError into SystemError | v1.10.0 |
| 8aXvSuopd1PUj7UhehfXJRg6619RHp8ZvwTyyJHdUYsj | 277 | 297 | fail libsec256k1_verify if count appears wrong | v1.10.30 |
| H3kBSaKdeiUsyHmeHqjJYNc27jesXZ6zWj3zWkowQbkV | 263 | 317 | fix owner for instructions sysvar | v1.9.0 |
| ALBk3EWdeAg2WAGf6GPDUf1nynyNqCdEVmgouG7rpuCj | 339 | 342 | [prevent closing active vote accounts](https://github.com/solana-labs/solana/issues/24488) | v1.10.0 |
| 3KZZ6Ks1885aGBQ45fwRcPXVBCtzUvxhUTkwKMR41Tca | 307 | 307 | [enable versioned transaction message processing](https://github.com/solana-labs/solana/issues/26391) | v1.10.3 |
| 6tRxEYKuy2L5nnv5bgn7iT28MxUbYxp5h7F3Ncf1exrT | 347 | 356 | [allow people with balances trapped inside vote accounts (see https://github.com/solana-labs/solana/pull/25928) to change the withdrawer authority](https://github.com/solana-labs/solana/issues/25930) | v1.10.26 |
| 8FdwgyHFEjhAdjWfV2vfqk7wA1g9X3fQpKH7SBpEv3kC | 348 | 358 | [require static program ids in versioned transactions](https://github.com/solana-labs/solana/issues/25034) | v1.10.13 |
| 2R72wpcQ7qV7aTJWUumdn8u5wmmTyXbK7qzEy7YSAgyY | 348 | 358 | [include account index in rent tx error](https://github.com/solana-labs/solana/issues/25190) | v1.10.16 |
| 4Di3y24QFLt5QEUPZtbnjyfQKfm6ZMTfa6Dw1psfoMKU | 326 | 324 | [ drops redundant turbine propagation path #24351](https://github.com/solana-labs/solana/pull/24351) | v1.10.10 |
| **Features below are pending Devnet activation** | - | - | - | - |
| HTW2pSyErTj4BV6KBM9NZ9VBUJVxt7sacNWcf76wtzb3 | 277 |     | [blake3 syscall](https://github.com/solana-labs/solana/issues/27099) | v1.10.0 |
| 437r62HoAdUb63amq3D7ENnBLDhHT2xY8eFkLJYVKK4x | 348 |     | [add DeactivateDelinquent instruction to stake program](https://github.com/solana-labs/solana/issues/24302) | v1.11.0 |
| St8k9dVXP97xT6faW24YmRSYConLbhsMJA4TJTBLmMT | 349 |     | [add GetMinimumDelegation instruction to stake program](https://github.com/solana-labs/solana/issues/24057) | v1.11.0 |
| sTKz343FM8mqtyGvYWvbLpTThw3ixRM4Xk8QvZ985mw | 351 |     | [allow undelegated stakes to be below the minimum delegation](https://github.com/solana-labs/solana/issues/24669) | v1.11.0 |
| HH3MUYReL2BvqqA3oEcAa7txju5GY6G4nxJ51zvsEjEZ | 350 |     | [preserves rent_epoch for rent exempt accounts #26479](https://github.com/solana-labs/solana/pull/26479) | v1.10.34 |
| BUS12ciZ5gCoFafUHWW8qaFMMtwFQGVxjsDheWLdqBE2 | 355 |     | [automatically rewind stake credits when zero vote-account credits](https://github.com/solana-labs/solana/issues/24674) | v1.11.0 |
| 54KAoNiUERNoWWUhTWWwXgym94gzoXFVnHyQwPA18V9A | 356 |     | fail libsec256k1_verify if count appears wrong | v1.11.2 |
| Ff8b1fBeB86q8cjq47ZhsQLgv5EkHu3G1C99zjUfAzrq | 315 |     | enable direct vote state update | v1.10.0 |
| 3gtZPqvPpsbXZVCx6hceMfWxtsmrjMzmg8C7PLKSxS2d | 315 |     | filter vote slots older than the slot hashes history | v1.10.0 |
| **Features below are pending Testnet activation** | - | - | - | - |
| G74BkWBzmsByZ1kxHy44H3wjwp5hp7JbrGRuDpco22tY |  |  | [fix root in vote state updates #27361](https://github.com/solana-labs/solana/pull/27361) | v1.11.8 |
| 86HpNqzutEZwLcPxS6EHDcMNYWk6ikhteg9un7Y2PBKE |  |  | [Compact vote state updates to lower block size](https://github.com/solana-labs/solana/pull/26616) | v1.11.8 |
| 7rcw5UtqgDTBBv2EcynNfYckgdAaH1MAsCjKgXMkN7Ri |     |     | enable curve25519 syscalls | v1.10.18 |
| GTUMCZ8LTNxVfxdrw7ZsDFTxXb7TutYkzJnFwinpE6dg |     |     | disable the deprecated BPF loader | v1.10.4 |
| FQnc7U4koHqWgRvFaBJjZnV8VPg6L6wWK33yJeDp4yvV |     |     | [stake split instruction uses rent sysvar](https://github.com/solana-labs/solana/issues/24045) | v1.11.0 |
| 6iyggb5MTcsvdcugX7bEKbHV8c6jdLbpHwkncrgLMhfo |     |     | [stop adding hashes for skipped slots to recent blockhashes](https://github.com/solana-labs/solana/issues/24388) | v1.11.0 |
| 3NKRSwpySNwD3TvP5pHnRmkAQRsdkXWRr1WaQh8p4PWX |     |     | [reject callx r10 bpf instructions](https://github.com/solana-labs/solana/issues/24310) | v1.11.0 |
| 8199Q2gMD2kwgfopK5qqVWuDbegLgpuFUFHCcUJQDN8b |     |     | [error on syscall / bpf function hash collisions](https://github.com/solana-labs/solana/issues/24261) | v1.11.0 |
| 8Zs9W7D9MpSEtUWSQdGniZk2cNmV22y6FLJwCx53asme |     |     | [enable the ExtendProgramData ix for the bpf upgradeable loader](https://github.com/solana-labs/solana/issues/26385) | v1.11.3 |
| 7Vced912WrRnfjaiKRiNBcbuFw7RrnLv3E3z95Y4GTNc |     |     | [enable early verification of account modifications](https://github.com/solana-labs/solana/issues/26589) | v1.11.4 |
| 9k5ijzTbYPtjzu8wj2ErH9v45xecHzQ1x4PMYMMxFgdM |     |     | [cap number of accounts passed to bpf program instructions](https://github.com/solana-labs/solana/issues/26628) | v1.11.4 |
| 3EPmAX94PvVJCjMeFfRFvj4avqCPL8vv3TGsZQg7ydMx |     |     | [add Redelegate instruction to stake program](https://github.com/solana-labs/solana/issues/26765) | v1.11.5 |
| 9F2Dcu8xkBPKxiiy65XKPZYdCG3VZDpjDTuSmeYLozJe |     |     | [allow slots from separate folks to replay concurrently](https://github.com/solana-labs/solana/issues/26836) | v1.11.5 |
| GDH5TVdbTPUpRnXaRyQqiKUa7uZAbZ28Q2N9bhbKoMLm |     |     | [loosen cpi restrictions](https://github.com/solana-labs/solana/issues/26641) | v1.11.5 |
| sigrs6u1EWeHuoKFkY8RR7qcSsPmrAeBBPESyf5pnYe |     |     | [sign repair requests](https://github.com/solana-labs/solana/issues/26834) | v1.11.5 |
| B9cdB55u4jQsDNsdTK525yE9dmSc5Ga7YBaBrDFvEhM9 |     |     | [disable CPI setting `is_executable` and `rent_epoch`](https://github.com/solana-labs/solana/issues/26988) | v1.12.0 |
| 812kqX67odAp5NFwM8D2N24cku7WTm9CHUTFUXaDkWPn |     |     | [restricts rent-paying accounts lifetime extension #26606](https://github.com/solana-labs/solana/pull/26606) | v1.11.4 | 
| CveezY6FDLVBToHDcvJRmtMouqzsmj4UXYh5ths5G5Uv |  |  | [Calculate vote credits for VoteStateUpdate per vote dequeue to match credit awards for Vote instruction](https://github.com/solana-labs/solana/pull/25743) | v1.11.0 |
| 28s7i3htzhahXQKqmS2ExzbEoUypg9krwvtK2M9UWXh9 |  |  | [updates rewards at epoch boundary using cached accounts #24200](https://github.com/solana-labs/solana/pull/24200) | v1.11.0 |
| 8sKQrMQoUHtQSUP83SPG4ta2JDjSAiWs7t5aJ9uEd6To |  |  | [use default units per instruction in fee calculation #26785](https://github.com/solana-labs/solana/pull/26786) | v1.11.5 |
|AXLB87anNaUQtqBSsxkm4gvNzYY985aLtNtpJC94uWLJ |  |  | [ancestor hash repair socket ping/pong support #26963](https://github.com/solana-labs/solana/pull/26963) | v1.11.6 |