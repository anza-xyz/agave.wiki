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

| Key | Version | Testnet | Devnet | Description |
|-----|---------|---------|--------|-------------|
| 7GUcYgq4tVtaqNCKT3dho9r4665Qp5TxCZ27Qgjx3829 | v1.10.24 | 331 | 332 | Executables incur CPI data costs |
| DpJREPyuMZ5nDfU6H3WTqSqUFSXAfw8u7xqmWtEwJDcP | v1.10.25 | 333 |     | quick bail on panic |
| 7g9EUwj4j7CS21Yx1wvgWLjSZeh5aPq8x9kpoPwXM8n8 | v1.10.3 | 334 |     | limit secp256k1 recovery id |
| nWBqjr3gpETbiaVj3CBJ3HFC5TMdnJDGt21hnvSTvVZ  | v1.10.1 |     |     | check physical overlapping regions |

## Version Ceiling
The version ceiling is the currently recommended software version for a cluster.  A feature introduced in any higher software version is **incompatible** with the given cluster

| Testnet  | Devnet   | Mainnet Beta |
| :------: | :------: | :----------: |
| v1.11.10 | v1.10.38 | v1.10.35     |

## Current Schedule

| Key | Version | Testnet | Devnet | Description |
|-----|---------|---------|--------|-------------|
| **Features below are pending Mainnet Beta activation** | - | - | - | - |
| 2jXx2yDmGysmBKfKYNgLj2DQyAQv6mMk2BPh4eSbyB4H | v1.10.0 | 277 | 339 | deprecate fee calculator |
| HyrbKftCdJ5CrUfEti6x26Cj7rZLNe32weugk7tLcWb8 | v1.10.1 | 337 | 346 | syscalls use saturated math |
| 21AWDosvp3pBamFW91KB35pNoaoZVTM7ess8nr2nt53B | v1.10.0 | 212 | 163 | merge NonceError into SystemError |
| 8aXvSuopd1PUj7UhehfXJRg6619RHp8ZvwTyyJHdUYsj | v1.10.30 | 277 | 297 | fail libsec256k1_verify if count appears wrong |
| H3kBSaKdeiUsyHmeHqjJYNc27jesXZ6zWj3zWkowQbkV | v1.9.0 | 263 | 317 | fix owner for instructions sysvar |
| ALBk3EWdeAg2WAGf6GPDUf1nynyNqCdEVmgouG7rpuCj | v1.10.29 | 339 | 342 | [prevent closing active vote accounts](https://github.com/solana-labs/solana/issues/24488) |
| 3KZZ6Ks1885aGBQ45fwRcPXVBCtzUvxhUTkwKMR41Tca | v1.10.3 | 307 | 307 | [enable versioned transaction message processing](https://github.com/solana-labs/solana/issues/26391) |
| 8FdwgyHFEjhAdjWfV2vfqk7wA1g9X3fQpKH7SBpEv3kC | v1.10.13 | 348 | 358 | [require static program ids in versioned transactions](https://github.com/solana-labs/solana/issues/25034) |
| 2R72wpcQ7qV7aTJWUumdn8u5wmmTyXbK7qzEy7YSAgyY | v1.10.16 | 348 | 358 | [include account index in rent tx error](https://github.com/solana-labs/solana/issues/25190) |
| 4Di3y24QFLt5QEUPZtbnjyfQKfm6ZMTfa6Dw1psfoMKU | v1.10.10 | 326 | 324 | [ drops redundant turbine propagation path #24351](https://github.com/solana-labs/solana/pull/24351) |
| HTW2pSyErTj4BV6KBM9NZ9VBUJVxt7sacNWcf76wtzb3 | v1.10.0 | 277 | 368 | [blake3 syscall](https://github.com/solana-labs/solana/issues/27099) |
| HH3MUYReL2BvqqA3oEcAa7txju5GY6G4nxJ51zvsEjEZ | v1.10.34 | 350 | 344 | [preserves rent_epoch for rent exempt accounts #26479](https://github.com/solana-labs/solana/pull/26479) |
| **Features below are pending Devnet activation** | - | - | - | - |
| 437r62HoAdUb63amq3D7ENnBLDhHT2xY8eFkLJYVKK4x | v1.11.0 | 348 |     | [add DeactivateDelinquent instruction to stake program](https://github.com/solana-labs/solana/issues/24302) |
| St8k9dVXP97xT6faW24YmRSYConLbhsMJA4TJTBLmMT | v1.11.0 | 349 |     | [add GetMinimumDelegation instruction to stake program](https://github.com/solana-labs/solana/issues/24057) |
| sTKz343FM8mqtyGvYWvbLpTThw3ixRM4Xk8QvZ985mw | v1.11.0 | 351 |     | [allow undelegated stakes to be below the minimum delegation](https://github.com/solana-labs/solana/issues/24669) |
| HH3MUYReL2BvqqA3oEcAa7txju5GY6G4nxJ51zvsEjEZ | v1.10.34 | 350 |     | [preserves rent_epoch for rent exempt accounts #26479](https://github.com/solana-labs/solana/pull/26479) |
| BUS12ciZ5gCoFafUHWW8qaFMMtwFQGVxjsDheWLdqBE2 | v1.11.0 | 355 |     | [automatically rewind stake credits when zero vote-account credits](https://github.com/solana-labs/solana/issues/24674) |
| 54KAoNiUERNoWWUhTWWwXgym94gzoXFVnHyQwPA18V9A | v1.11.2 | 356 |     | fail libsec256k1_verify if count appears wrong |
| Ff8b1fBeB86q8cjq47ZhsQLgv5EkHu3G1C99zjUfAzrq | v1.10.0 | 315 |     | enable direct vote state update |
| 3gtZPqvPpsbXZVCx6hceMfWxtsmrjMzmg8C7PLKSxS2d | v1.10.0 | 315 |     | filter vote slots older than the slot hashes history |
| **Features below are pending Testnet activation** | - | - | - | - |
| G74BkWBzmsByZ1kxHy44H3wjwp5hp7JbrGRuDpco22tY | v1.11.8 |  |  | [fix root in vote state updates #27361](https://github.com/solana-labs/solana/pull/27361) |
| 86HpNqzutEZwLcPxS6EHDcMNYWk6ikhteg9un7Y2PBKE | v1.11.8 |  |  | [Compact vote state updates to lower block size](https://github.com/solana-labs/solana/pull/26616) |
| 7rcw5UtqgDTBBv2EcynNfYckgdAaH1MAsCjKgXMkN7Ri | v1.10.18 |     |     | enable curve25519 syscalls |
| GTUMCZ8LTNxVfxdrw7ZsDFTxXb7TutYkzJnFwinpE6dg | v1.10.4 |     |     | disable the deprecated BPF loader |
| FQnc7U4koHqWgRvFaBJjZnV8VPg6L6wWK33yJeDp4yvV | v1.11.0 |     |     | [stake split instruction uses rent sysvar](https://github.com/solana-labs/solana/issues/24045) |
| 6iyggb5MTcsvdcugX7bEKbHV8c6jdLbpHwkncrgLMhfo | v1.11.0 |     |     | [stop adding hashes for skipped slots to recent blockhashes](https://github.com/solana-labs/solana/issues/24388) |
| 3NKRSwpySNwD3TvP5pHnRmkAQRsdkXWRr1WaQh8p4PWX | v1.11.0 |     |     | [reject callx r10 bpf instructions](https://github.com/solana-labs/solana/issues/24310) |
| 8199Q2gMD2kwgfopK5qqVWuDbegLgpuFUFHCcUJQDN8b | v1.11.0 |     |     | [error on syscall / bpf function hash collisions](https://github.com/solana-labs/solana/issues/24261) |
| 8Zs9W7D9MpSEtUWSQdGniZk2cNmV22y6FLJwCx53asme | v1.11.3 |     |     | [enable the ExtendProgramData ix for the bpf upgradeable loader](https://github.com/solana-labs/solana/issues/26385) |
| 7Vced912WrRnfjaiKRiNBcbuFw7RrnLv3E3z95Y4GTNc | v1.11.4 |     |     | [enable early verification of account modifications](https://github.com/solana-labs/solana/issues/26589) |
| 9k5ijzTbYPtjzu8wj2ErH9v45xecHzQ1x4PMYMMxFgdM | v1.11.4 |     |     | [cap number of accounts passed to bpf program instructions](https://github.com/solana-labs/solana/issues/26628) |
| 3EPmAX94PvVJCjMeFfRFvj4avqCPL8vv3TGsZQg7ydMx | v1.11.5 |     |     | [add Redelegate instruction to stake program](https://github.com/solana-labs/solana/issues/26765) |
| 9F2Dcu8xkBPKxiiy65XKPZYdCG3VZDpjDTuSmeYLozJe | v1.11.5 |     |     | [allow slots from separate folks to replay concurrently](https://github.com/solana-labs/solana/issues/26836) |
| GDH5TVdbTPUpRnXaRyQqiKUa7uZAbZ28Q2N9bhbKoMLm | v1.11.5 |     |     | [loosen cpi restrictions](https://github.com/solana-labs/solana/issues/26641) |
| sigrs6u1EWeHuoKFkY8RR7qcSsPmrAeBBPESyf5pnYe | v1.11.5 |     |     | [sign repair requests](https://github.com/solana-labs/solana/issues/26834) |
| B9cdB55u4jQsDNsdTK525yE9dmSc5Ga7YBaBrDFvEhM9 | v1.12.0 |     |     | [disable CPI setting `is_executable` and `rent_epoch`](https://github.com/solana-labs/solana/issues/26988) |
| 812kqX67odAp5NFwM8D2N24cku7WTm9CHUTFUXaDkWPn | v1.11.4 |     |     | [restricts rent-paying accounts lifetime extension #26606](https://github.com/solana-labs/solana/pull/26606) | 
| CveezY6FDLVBToHDcvJRmtMouqzsmj4UXYh5ths5G5Uv | v1.11.0 |  |  | [Calculate vote credits for VoteStateUpdate per vote dequeue to match credit awards for Vote instruction](https://github.com/solana-labs/solana/pull/25743) |
| 28s7i3htzhahXQKqmS2ExzbEoUypg9krwvtK2M9UWXh9 | v1.11.0 |  |  | [updates rewards at epoch boundary using cached accounts #24200](https://github.com/solana-labs/solana/pull/24200) |
| 8sKQrMQoUHtQSUP83SPG4ta2JDjSAiWs7t5aJ9uEd6To | v1.11.5 |  |  | [use default units per instruction in fee calculation #26785](https://github.com/solana-labs/solana/pull/26786) |
|AXLB87anNaUQtqBSsxkm4gvNzYY985aLtNtpJC94uWLJ | v1.11.6 |  |  | [ancestor hash repair socket ping/pong support #26963](https://github.com/solana-labs/solana/pull/26963) |
| 9gxu85LYRAcZL38We8MYJ4A9AwgBBPtVBAqebMcT1241 | v1.12.0 |  |  | [cap accounts data allocations per transaction #27375](https://github.com/solana-labs/solana/issues/27375) |