# Feature Gate Activation Schedule

The scheduling of feature gate activations is be based on the following principles:

- Relative priority
- The same order on each network

Those two principles will not always agree, exceptions will occur.

Feature gate activation so far has been ad-hoc, to help organize and communicate the upcoming feature gate activations the following table will indicate which features will be activated next and on which networks.

- Feature gates are ordered by priority, highest at the top, priority might change and circumvent activation.
- When a feature gate is activated on a network, the epoch will be added to the table by the person who activated the feature gate.
- The feature gate in the first row is implicitly next to be activated on mainnet beta
- Once a feature gate is activated on mainnet beta the person who activated the feature gate must remove it from the table.
- Feature gate owners are responsible for inserting their feature gates into this list following the above principles, exceptions will occur, get consensus from others before re-ordering priority.
- Some feature gates will need to be soaked before being activated on the next network, soaking will delay all lower-priority feature gates, exceptions will occur.
- Feature gates should be activated one at a time per network, exceptions will occur.


To determine which feature gate will be activated next:

- Feature gates must be activated on testnet, then devnet, then finally mainnet beta
- For each network, the next feature gate that has not been enabled will be enabled next


### Example
Given the following schedule:

* nWBqjr3gpETbiaVj3CBJ3HFC5TMdnJDGt21hnvSTvVZ will be activated on testnet next
* DpJREPyuMZ5nDfU6H3WTqSqUFSXAfw8u7xqmWtEwJDcP will be activated on devnet next
* 7GUcYgq4tVtaqNCKT3dho9r4665Qp5TxCZ27Qgjx3829 will be activated on mainnet beta next

| Key | Version | Testnet | Devnet | Description | Comms Required |
|-----|---------|---------|--------|-------------| -------------- |
| 7GUcYgq4tVtaqNCKT3dho9r4665Qp5TxCZ27Qgjx3829 | v1.10.24 | 331 | 332 | Executables incur CPI data costs | |
| DpJREPyuMZ5nDfU6H3WTqSqUFSXAfw8u7xqmWtEwJDcP | v1.10.25 | 333 |     | quick bail on panic | |
| 7g9EUwj4j7CS21Yx1wvgWLjSZeh5aPq8x9kpoPwXM8n8 | v1.10.3 | 334 |     | limit secp256k1 recovery id | |
| nWBqjr3gpETbiaVj3CBJ3HFC5TMdnJDGt21hnvSTvVZ  | v1.10.1 |     |     | check physical overlapping regions | |

## Version Floor
The version floor is the current minimum supported software version for a cluster. As new feature gates are activated, the version floor is raised to match the software release that the feature gate shipped in. For minor version updates on mainnet-beta the version floor will be raised (and activations will begin) two full epochs after 95% of stake adopts the new minor version.

|| Testnet  | Devnet   | Mainnet Beta |
| :-----: | :------: | :------: | :----------: |
| Current floor | v1.17.2  | v1.17.5 | v1.16.17 |
| Next expected floor * | -- | -- | -- |

\* These dates are tentative. Please keep an eye out for comms as the dates near

### Activated Awaiting Cleanup
| Key | Version | Testnet | Devnet | Mainnet-Beta | Description | Owner |
|-----|---------|---------|--------|--------------|-------------|-------|
| 79HWsX9rpnnJBPcdNURVqygpMAfxdrAirzAGAVmf92im | v1.14.0 | 428 | 519 | 484 | [disable new deployments of deprecated sol_alloc_free_ syscall](https://github.com/solana-labs/solana/issues/24985) | @jackcmay |
| noRuG2kzACwgaY7TVmLRnUNPLKNVQE1fb7X55YWBehp | v1.14.12 | 471 | 520 | 487 | [Prohibit commission update in the second half of epochs](https://github.com/solana-labs/solana/issues/29361) | @joncinque |
| CveezY6FDLVBToHDcvJRmtMouqzsmj4UXYh5ths5G5Uv | v1.11.0 | 414 | 443 | 491 | [Match vote credit awards for new voting schema with old schema](https://github.com/solana-labs/solana/issues/27091) | @AshwinSekar |
| Ff8b1fBeB86q8cjq47ZhsQLgv5EkHu3G1C99zjUfAzrq | v1.11.0 | 315 | 454 | 491 | [New Vote instruction migration](https://github.com/solana-labs/solana/issues/24717) | @AshwinSekar |
| 8Zs9W7D9MpSEtUWSQdGniZk2cNmV22y6FLJwCx53asme | v1.16.1 | 492 | 547 | 532 | [enable the ExtendProgram ix for the bpf upgradeable loader](https://github.com/solana-labs/solana/issues/26385) | @jstarry |
| DdLwVYuvDz26JohmgSbA7mjpJFgX5zP2dkp8qsF2C33V | v1.16.0 | 497 | 557 | 533 | [Limit loaded data per transaction to a fixed cap](https://github.com/solana-labs/solana/issues/27839) | @taozhu-chicago |
| G6vbf1UBok8MWb8m25ex86aoQHeKTzDKzuZADHkShqm6 | v1.16.0 | 499 | 558 | 537 | [add compute budget instruction for setting account data size per transaction](https://github.com/solana-labs/solana/issues/30366)  | @taozhu-chicago |
| 3uFHb9oKdGfgZGJK9EHaAXN4USvnQtAFC13Fh5gGFS5B | v1.16.0 | 500 |559| 539 | [Update hashes per tick](https://github.com/solana-labs/solana/issues/29662) | @bw-solana |
| EfhYd3SafzGT472tYQDUc4dPd2xdEfKs5fwkowUgVt4W | v1.16.0 | 501 | 561 | 540 | [Remove support for RequestUnitsDeprecated instruction](https://github.com/solana-labs/solana/issues/27500) | @taozhu-chicago |
| Fab5oP3DmsLYCiQZXdjyqT3ukFFPrsmqhXU4WU1AWVVF | v1.16.0 | 502 | 563 | 542 | [prevent rent-paying rent recipients](https://github.com/solana-labs/solana/issues/30151) | @CriesofCarrots |
| 5Pecy6ie6XGm22pc9d4P9W5c31BugcFBuy6hsP2zkETv | v1.16.0 | 503 | 564 | 543 | [checked arithmetic in fee validation](https://github.com/solana-labs/solana/issues/31273) | @taozhu-chicago |
| CE2et8pqgyQMP2mQRg3CgvX8nJBKUArMu3wfiQiQKY1y | v1.16.0 | 504 | 568 | 545 | [round up heap size when calculating heap cost](https://github.com/solana-labs/solana/issues/30679) | @taozhu-chicago |
| EYVpEP7uzH1CoXzbD6PubGhYmnxRXPeq3PPsm1ba3gpo | v1.16.0 | 506 | 569 | 547 | [stop sibling instruction search at parent](https://github.com/solana-labs/solana/issues/27289) | @Lichtso |
| A8xyMHZovGXFkorFqEmVH2PKGLiBip5JD7jt4zsUWo4H | v1.16.0 | 519 | 571 | 548 | [remove congestion multiplier](https://github.com/solana-labs/solana/issues/29881) | @taozhu-chicago |
| 2HmTkCj9tXuPE4ueHzdD7jPeMf9JGCoZh5AsyoATiWEe | v1.16.7 | 532 | 572 | 549 | [stop incorrectly throwing IncorrectProgramId in bpf_loader](https://github.com/solana-labs/solana/issues/30747) | @Lichtso |
| 16FMCmgLzCNNz6eTwGanbyN2ZxvTBSLuQ6DZhgeMshg | v1.16.0 | 522 | 576 | 556 | [stop truncating strings in syscalls](https://github.com/solana-labs/solana/issues/31029) | @Lichtso |
| 8pgXCMNXC8qyEFypuwpXyRxLXZdpM4Qo72gJ6k87A6wL | v1.16.0 | 523 | 581 | 557 | [Native program should consume compute units](https://github.com/solana-labs/solana/issues/30620) | @taozhu-chicago |
| 5ZCcFAzJ1zsFKe1KSZa9K92jhx7gkcKj97ci2DBo1vwj | v1.16.0 | 530 | 582 | 558 | [Simplify checks performed for writable upgradeable program accounts](https://github.com/solana-labs/solana/issues/30559) | @pgarg66 |

## Current Schedule
### Pending Mainnet Beta activation
| Key | Version | Testnet | Devnet | Description | Owner | Comms Required |
|-----|---------|---------|--------|-------------|-------| -------------- |
| 25vqsfjk7Nv1prsQJmA4Xu1bN61s8LXCBGUPp8Rfy1UF | v1.16.0 | 535 | 583 | [Incremental Accounts Hash](https://github.com/solana-labs/solana/issues/30819) | @apfitzge (please also include @brooksprumo) |  |
| GwtDQBghCTBgmX2cpEGNPxTEBUTQRaDMGTr5qychdGMj | v.1.16.9 | 537 | 584 | [reduce stake warmup cooldown from 25% to 9%](https://github.com/solana-labs/solana/issues/32724) | @AshwinSekar |
| BTWmtJC8U5ZLMbBUUA1k6As62sYjPEjAiNAT55xYGdJU | v1.14.26 v1.16.11 | 539 | 587 | [ revises turbine epoch stakes for shreds propagation #32743](https://github.com/solana-labs/solana/pull/32743) | @behzadnouri |
| 5wAGiy15X1Jb2hkHnPDCM8oB9V42VNA9ftNVFK84dEgv | v.1.16.0 | 540 | 588 | [set rent epoch to Epoch::MAX for rent-exempt accounts](https://github.com/solana-labs/solana/issues/28683) | @jeffwashington | | |
| D31EFnLgdiysi84Woo3of4JMu7VmasUS3Z7j9HYXCeLY | v1.14.12 | 542 | 590 | [experiments different turbine fanouts for propagating shreds](https://github.com/solana-labs/solana/pull/29393) | @behzadnouri | |
| FKAcEvNgSY79RpqsPNUV5gDyumopH4cEHqUxyfm8b8Ap | v1.16.0 | 543 | 591 | [Relax authority signer check in lookup table creation](https://github.com/solana-labs/solana/issues/27205) | @jstarry | |
| 5x3825XS7M2A3Ekbn5VGGkvFoAg5qrRWkTrY4bARP1GL | v1.16.0 | 546 | 592 | [Add SetAuthorityChecked instruction to bpf upgradeable loader](https://github.com/solana-labs/solana/issues/28627) | @jstarry | |
| D2aip4BBr8NPWtU9vLrwrBvbuaQ8w1zV38zFLxx4pfBV | v1.16.14 | 549 | 594 | [Rent-exempt split recipients](https://github.com/solana-labs/solana/issues/33300) | @CriesofCarrots | yes |
| Cdkc8PPTeTNUPoZEfCY5AyetUrEdkZtNPMgz58nqyaHD | v1.17.5 | 486 | 542 | [switch to new ELF parser](https://github.com/solana-labs/solana/issues/30497) | @Lichtso | |
| 3NKRSwpySNwD3TvP5pHnRmkAQRsdkXWRr1WaQh8p4PWX | v1.17.5 | 413 | 502 | [reject callx r10 bpf instructions](https://github.com/solana-labs/solana/issues/24310) | @jackcmay | |
| 8199Q2gMD2kwgfopK5qqVWuDbegLgpuFUFHCcUJQDN8b | v1.17.5 | 416 | 502 | [error on syscall / bpf function hash collisions](https://github.com/solana-labs/solana/issues/24261) | @jackcmay | |
| A16q37opZdQMCbe5qJ6xpBB9usykfv8jZaMkxvZQi4GJ | v1.17.5 | 490 | 546 | [enable alt_bn128 syscall](https://github.com/solana-labs/solana/issues/28909) | @Lichtso | |
| 7axKe5BTYBDD87ftzWbk5DfzWMGyRvqmWTduuo22Yaqy | v1.17.0 | 553 | 598 | [New vote state to track vote latency](https://github.com/solana-labs/solana/issues/31264) | @AshwinSekar | |

### Pending Devnet Activation
| Key | Version | Testnet | Devnet | Description | Owner | Comms Required |
|-----|---------|---------|--------|-------------|-------| -------------- |


### Pending Testnet Activation
| Key | Version | Testnet | Devnet | Description | Owner | Comms Required |
|-----|---------|---------|--------|-------------|-------| -------------- |
| EWme9uFqfy1ikK1jhJs8fM5hxWnK336QJpbscNtizkTU | v1.17.2 | | | [Update hashes per tick 2.8M](https://github.com/solana-labs/solana/issues/33601) | @bw-solana | |
| 8C8MCtsab5SsfammbzvYz65HHauuUYdbY2DZ4sznH6h5 | v1.17.2 | | | [Update hashes per tick 4.4M](https://github.com/solana-labs/solana/issues/33602) | @bw-solana | |
| 8We4E7DPwF2WfAN8tRTtWQNhi98B99Qpuj7JoZ3Aikgg | v1.17.2 | | | [Update hashes per tick 7.6M](https://github.com/solana-labs/solana/issues/33603) | @bw-solana | |
| BsKLKAn1WM4HVhPRDsjosmqSg2J8Tq5xP2s2daDS6Ni4 | v1.17.2 | | | [Update hashes per tick 9.2M](https://github.com/solana-labs/solana/issues/33604) | @bw-solana | |
| FKu1qYwLQSiehz644H6Si65U5ZQ2cp9GxsyFUfYcuADv | v1.17.2 | | | [Update hashes per tick 10M](https://github.com/solana-labs/solana/issues/33605) | @bw-solana | |
| prpFrMtgNmzaNzkPJg9o753fVvbHKqNrNTm76foJ2wm | v1.17.5 | | | [Validate fee collector account](https://github.com/solana-labs/solana/issues/33888) | @jstarry | |
| 2KKG3C6RBnxQo9jVVrbzsoSh41TDXLK7gBc9gduyxSzW | v1.17.5 |  | | [add Redelegate instruction to stake program](https://github.com/solana-labs/solana/issues/26765) | @HaoranYi | |
| EBq48m8irRKuE7ZnMTLvLg2UuGSqhe8s8oMqnmja1fJw | v1.17.5 |     |     | [enable big modular exponentiation](https://github.com/solana-labs/solana/issues/29882) | @samkim-crypto | |
| EJJewYSddEEtSZHiqugnvhQHiWyZKjkFDQASd7oKSagn | v1.17.5 | | | [Enable altbn128 compression](https://github.com/solana-labs/solana/issues/33398) | @samkim-crypto | |
| HooKD5NC9QNxk25QuzCssB8ecrEzGt6eXEPBUxWp1LaR | v1.17.5 | | | [last restart slot sysvar/syscall](https://github.com/solana-labs/solana/issues/32177) | @mvines | |
| 5TuppMutoyzhUSfuYdhgzD47F92GL1g89KpCZQKqedxP | v1.17.5 | | | [sol_remaining_compute_units syscall](https://github.com/solana-labs/solana/issues/33325) | @mvines | |
| FL9RsQA6TVUoh5xJQ9d936RHSebA1NLQqe3Zv9sXZRpr | v1.17.5 | | | [Enable Poseidon hash syscall](https://github.com/solana-labs/solana/issues/33073) | @samkim-crypto | |
| CJzY83ggJHqPGDq8VisV3U91jDJLuEaALZooBrXtnnLU | v1.18.0 |     |     | [Disable rent fees collection](https://github.com/solana-labs/solana/issues/33946) | @Haoran Yi| |
| zk1snxsc6Fh3wsGNbbHAJNHiJoYgF29mMnTSusGx5EJ | v1.17.12 |      |     | [enable zk token proof program](https://github.com/solana-labs/solana/issues/32613) | @samkimcrypto  |  |
| 6YsBCejwK96GZCkJ6mkZ4b68oP63z2PLoQmWjC7ggTqZ | v1.17.23 |      |     | [read duplicate proofs from blockstore](https://github.com/solana-labs/solana/issues/34532) | @AshwinSekar  |  |
| dupPajaLy2SSn8ko42aZz4mHANDNrLe8Nw8VQgFecLa | v1.17.23 |      |     | [LastIndex and Erasure duplicate proofs](https://github.com/solana-labs/solana/issues/34543) | @AshwinSekar  |  |
| mrkPjRg79B2oK2ZLgd7S3AfEJaX9B6gAF3H9aEykRUS | v1.18.0 |      |     | [generate duplicate proofs for merkle root conflicts](https://github.com/solana-labs/solana/issues/34641) | @AshwinSekar  |  |
| eca6zf6JJRjQsYYPkBHF3N32MTzur4n2WL4QiiacPCL | v1.17.17 |      |     | [Restrict curve25519 multiscalar multiplication vector lengths](https://github.com/solana-labs/solana/issues/34850) | @samkimcrypto  |  |

### Features are BLOCKED
DO NOT ACTIVATE!
| Key | Version | Testnet | Devnet | Description | Owner | Comms Required |
|-----|---------|---------|--------|-------------|-------| -------------- |
| 2ry7ygxiYURULZCrypHhveanvP5tzZ4toRwVp89oCNSj | v1.16.0 |     |     | [Validator applies cost tracker to blocks during replay](https://github.com/solana-labs/solana/issues/29595) | @taozhu-chicago, blocked on https://github.com/solana-labs/solana/issues/31379 | |
| EaQpmC6GtRssaZ3PCUM5YksGqUdMLeZ46BQXYtHYakDS | v1.16.0 |     |      | [include transaction loaded accounts data size in base fee calculation](https://github.com/solana-labs/solana/issues/30657) | @taozhu-chicago - block on #27839 and #30366 | Yes |
| HTW2pSyErTj4BV6KBM9NZ9VBUJVxt7sacNWcf76wtzb3 | v1.17.5 | 277 | 368 | [blake3 syscall](https://github.com/solana-labs/solana/issues/27099) | @jackcmay blocked on user demand | |
| EenyoWx9UMXYKpR8mW5Jmfmy2fRjzUtM7NduYMY8bx33 | v1.17.0 | | | [Enable account data direct mapping](https://github.com/solana-labs/solana/issues/29708) | @alessandrod | |
| 9LZdXeKGeBV6hRLdxS1rHbHoEUsKqesCC2ZAPTPKJAbK | v1.17.0 | 430 | 386 | [Increase transaction account lock limit](https://github.com/solana-labs/solana/issues/27241) | @jstarry - Blocked for mainnet activation pending benchmarking | |
| GDH5TVdbTPUpRnXaRyQqiKUa7uZAbZ28Q2N9bhbKoMLm | v1.17.0 | 419 |     | [loosen cpi restrictions](https://github.com/solana-labs/solana/issues/26641) | @jstarry -- blocked by direct mapping and perf/cost modelling | |
| 41tVp5qR1XwWRt5WifvtSQyuxtqQWJgEK8w91AtBqSwP | v1.18.0 | | | [Partitioned epoch rewards - blocked on #33888](https://github.com/solana-labs/solana/issues/32166) | @HaoranYi, blocked on RPC support | |
| 8GdovDzVwWU5edz2G697bbB7GZjrUc6aQZLWyNNAtHdg | v1.17.1 | | | [Programify feature gate program](https://github.com/solana-labs/solana/issues/33547) | @buffalojoec | |
| 2URMmUo78tana2quSMcWBvc6tBMZP83zM9gUMjA6tJiv | v1.18.0 |     |     | [Switch program deployment to SBPFv2](https://github.com/solana-labs/solana/issues/32314) | @Lichtso | |
| 7rcw5UtqgDTBBv2EcynNfYckgdAaH1MAsCjKgXMkN7Ri | v1.18.0 | 496 | 556 | [enable curve25519 syscalls](https://github.com/solana-labs/solana/issues/29612) | @samkim-crypto | |

### Features are HELD
DO NOT ACTIVATE!
| Key | Version | Testnet | Devnet | Description | Owner | Comms Required |
|-----|---------|---------|--------|-------------|-------| -------------- |
| Gz1aLrbeQ4Q6PTSafCZcGWZXz91yVRi7ASFzFEr1U4sa | v1.14.12 |     |     | [experiments different turbine fanouts for propagating shreds](https://github.com/solana-labs/solana/pull/29393) | @behzadnouri | |
| 2oXpeh141pPZCTCFHBsvCwG2BtaHZZAtrVhwaxSy6brS | v1.18.0 | | | [Timely vote credits](https://github.com/solana-labs/solana/issues/32857) | @AshwinSekar | Requires community vote, strongly prefer to wait until new feature-gate program doesn't require trusted setup for this vote |