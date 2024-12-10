This guide is for operators who have had trouble generating a snapshot in the past, or would like to better understand how snapshots and ledger work together.

## Context
In order to process a transaction the validator needs information about the existing state of the blockchain. That state could be determined by starting at genesis and replaying every transaction that has ever been included in a block. Replaying that many transactions is impractical, so instead we use snapshots.

The agave-validator process stores several kinds of state on disk, including ledger and snapshots:
* ledger - a list of transactions, packed into blocks. Due to space limitations most nodes only retain the last 1-2 days worth of transactions in their local ledger.
* snapshots
  * full - a complete set of information about a specific block, containing all the state necessary to replay transactions for the next block. These are named `snapshot-<slot>-<hash>.tar.zst`.
  * incremental - A set of differences that can be applied to a full snapshot to fast-forward to a subsequent block without replaying all the transactions in between. These are named `incremental-snapshot-<base slot>-<slot>-<hash>.tar.zst`.

By default Agave generates a full snapshot every 25,000 blocks and an incremental snapshot every 100 blocks. 

Transactions can only be replayed going forward, not in reverse, so if you have a snapshot for slot X, and a ledger containing nearby blocks you can generate a snapshot for slot X+1, X+2, etc, but not X-1 or earlier slots.

In order to generate a snapshot for slot X you need:
* A snapshot for slot S, where S < X
* A ledger containing all the blocks from slots (S, X]

Note that the snapshot for slot S can be either of these:
* A full snapshot at S
* A full snapshot at R, and an incremental snapshot for S that is based on R

There are three common reasons you can't make a snapshot for slot X
1) You don't have a snapshot for any slots <X. This often happens if your validator keeps running after the rest of the cluster halts. Depending on your snapshot retention settings the snapshots will be deleted when newer snapshots are created. Since it's not possible to replay backwards these newer snapshots can't be used to generate a snapshot for slot X
2) You have a snapshot for S (where S < X) but your ledger doesn't contain all the blocks in range (S, X]. This usually happens if your validator stopped (or disconnected) before the cluster reached slot X.
3) You have the necessary snapshots and ledger, but you also have a newer snapshot and the agave-ledger-tool is trying to use the newer snapshot.

#1 can be avoided by making sure to halt your node at the appointed time when testnet has planned restarts.

#2 is tricky. For planned restarts the first 33% of stake to halt their nodes usually end up in this situation. For future testnet restarts Anza and the Solana Foundation will halt our nodes just before the appointed time, to reduce the number of operators who end up in this situation.

#3 can be resolved by looking at the slot numbers in the snapshot file names and moving newer (larger slot number) snapshots to a backup directory so that agave-ledger-tool finds only the correct snapshot.


