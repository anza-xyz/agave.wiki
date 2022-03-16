This page is meant to provide steps to help identify and narrow down the cause of consensus failures.

## Identifying a Consensus Break
- Typical log statements
- RAM consumption
- Lack of roots
- ...

## Finding the Offending Slot
- Scan logs + mention typical log statements to look for

For the rest of this guide, `BREAK_SLOT` will refer to the slot where the failure was identified.

## Finding the Offending Transaction
Once the offending slot is known, the next step is collecting a ledger to reliably and quickly reproduce the issue. This process can be a little complicated in itself, and more details on this can be found TODO. Namely, a ledger with the following is needed to replay:
- A snapshot at slot `SNAPSHOT_SLOT` where `SNAPSHOT_SLOT` < `BREAK_SLOT`.
- The shreds (transaction data) for slots [`SNAPSHOT_SLOT`, `BREAK_SLOT`].
   - For good measure and if available, grab the shreds for slot `SNAPSHOT_SLOT - 1` as well.
- The cluster specific `genesis.bin` file.
   - Running `solana-validator` will sync this so this file can be copied from the node that break was found on.

With a ledger in-hand, `solana-ledger-tool verify` can be used to replay up to `BREAK_SLOT`:
```
solana-ledger-tool verify --ledger LEDGER_DIR --halt-at-slot BREAK_SLOT
```

Perform the following steps to confirm that the correct & incorrect behavior can be reproduced locally:
1. Backup the `rocksdb` folder somewhere just incase **(see note below).
1. Using the command above, replay with the cluster majority software version and confirm the correct bank hash is calculated for `BREAK_SLOT`.
1. Using the command above, replay with the version that broke and confirm the incorrect bank hash is calculated for `BREAK_SLOT`.

- Apply patch / re-run with debug / grep logs for updated accounts / diff / ledger-tool slot -vv 

** This step can be removed once https://github.com/solana-labs/solana/pull/23391 has hit stable branch.

## Finding the Root Cause
