This page is meant to provide steps to help identify and narrow down the cause of consensus failures.

## Identifying a Consensus Break
- Typical log statements
- RAM consumption
- Lack of roots
- ...

## Finding the Offending Slot
- Scan logs + mention typical log statements to look for
- Make sure blockhash matches

For the rest of this guide, `BREAK_SLOT` will refer to the slot where the failure was identified.

## Finding the Offending Transaction
### Collect a Ledger
Once the offending slot is known, the first step is collecting a ledger to reliably and quickly reproduce the issue. This process can be a little complicated in itself, and more details on this can be found TODO. Namely, a ledger with the following is needed to replay:
- A snapshot at slot `SNAPSHOT_SLOT` where `SNAPSHOT_SLOT` < `BREAK_SLOT`.
- The shreds (transaction data) for slots [`SNAPSHOT_SLOT`, `BREAK_SLOT`].
   - For good measure and if available, grab the shreds for slot `SNAPSHOT_SLOT - 1` as well.
- The cluster specific `genesis.bin` file.
   - Running `solana-validator` will sync this so this file can be copied from the node that break was found on.

### Reproduce Locally
With a ledger in-hand, `solana-ledger-tool verify` can be used to replay `BREAK_SLOT` with the following command:
```
$ solana-ledger-tool verify --ledger LEDGER_DIR --halt-at-slot BREAK_SLOT
```
Replaying will log bank hashes; the log statement to look for is:
```
[TIMESTAMP INFO  solana_runtime::bank] bank frozen: SLOT hash: BANK_HASH accounts_delta: ACCOUNT_HASH signature_count: M last_blockhash: BLOCK_HASH capitalization: N
```

Perform the following steps to confirm that the correct & incorrect behavior can be reproduced locally:
1. Backup the `rocksdb` folder somewhere just incase.
1. Using the command above, replay with the cluster majority software version and confirm the correct bank hash is calculated for `BREAK_SLOT`.
1. Using the command above, replay with the version that broke and confirm the incorrect bank hash is calculated for `BREAK_SLOT`.

### Log Updated Accounts

Looking at list of updated accounts will shed some light on which transaction had a different result between the two software versions. The following patch is a simple change that will log all updated accounts.
<details>
<summary>Patch to Print Updated Accounts</summary>

```rust
diff --git a/runtime/src/accounts_db.rs b/runtime/src/accounts_db.rs
index 4893f3104c..34a9f02d33 100644
--- a/runtime/src/accounts_db.rs
+++ b/runtime/src/accounts_db.rs
@@ -5937,7 +5937,7 @@ impl AccountsDb {
             hashes.retain(|(pubkey, _hash)| !self.is_filler_account(pubkey));
         }
 
-        let ret = AccountsHash::accumulate_account_hashes(hashes);
+        let ret = AccountsHash::accumulate_account_hashes(slot, hashes);
         accumulate.stop();
         let mut uncleaned_time = Measure::start("uncleaned_index");
         self.uncleaned_pubkeys.insert(slot, dirty_keys);
diff --git a/runtime/src/accounts_hash.rs b/runtime/src/accounts_hash.rs
index 54aaa5c475..252dd44833 100644
--- a/runtime/src/accounts_hash.rs
+++ b/runtime/src/accounts_hash.rs
@@ -3,6 +3,7 @@ use {
     rayon::prelude::*,
     solana_measure::measure::Measure,
     solana_sdk::{
+        clock::Slot,
         hash::{Hash, Hasher},
         pubkey::Pubkey,
     },
@@ -487,9 +488,13 @@ impl AccountsHash {
         )
     }
 
-    pub fn accumulate_account_hashes(mut hashes: Vec<(Pubkey, Hash)>) -> Hash {
+    pub fn accumulate_account_hashes(slot: Slot, mut hashes: Vec<(Pubkey, Hash)>) -> Hash {
         Self::sort_hashes_by_pubkey(&mut hashes);
-
+        if slot == 0 {
+            for hash in hashes.iter() {
+                warn!("Updated Account: {:?}", hash);
+            }
+        }
         Self::compute_merkle_root_loop(hashes, MERKLE_FANOUT, |i| i.1)
     }
```
</details>

Perform the following steps to finally narrow down on divergent trasnaction:
1. Apply the above patch - make sure to plug in the actual value of `BREAK_SLOT`.
1. Replay with both the good and bad software versions using the same command as above; however, make the following tweaks to get more verbose output and write to file (make sure to change the output log filename for good and bad):
```
$ RUST_LOG=solana=debug solana-ledger-tool verify --ledger LEDGER_DIR --halt-at-slot BREAK_SLOT 2> {good|bad}_output.log
```
3. Run the following command on each output file to parse out the "Updated Account" statements.
```
$ < {good|bad}_output.log grep "Updated Account: .*" > {good|bad}_updated_accounts.txt
```
4. Diff the files from previous step that contain all updated accounts for each software version, and note any differing accounts (the pubkey is first element in tuple). Suppose that `DIFF_PUBKEY` is the / one of the accounts that has different state.
5. Run `solana-ledger-tool slot` to display all transaction information for that slot, and search for account from previous step:
```
$ solana-ledger-tool slot BREAK_SLOT -vv | grep DIFF_PUBKEY
```

## Finding the Root Cause
At this point, it should be known which transaction caused the consensus break. However, that may not provide enough insight to actually solve the underlying problem. Here are some tips 

### Examine Transaction Details
Look for things that might be "special" about this transaction, such as the slot, involved programs, last deploy date, read/write, etc.

### Lookup Transaction Error
If a transaction had different result between versions, it is very possible that it failed on one version. Log output might contain some more information, such as an error for why the transaction failed. To find this log output:
1. Note one of the signatures for the transaction in question from `solana-ledger-tool slot` output.
1. Search the log output from replay for this signature (log level must at least include debug to get anything useful here):
```
$ < output.log grep TX_SIGNATURE
```

### Git Bisect
Given that replaying should only take several minutes, running a bisect to find the breaking commit should be doable in a reasonable amount of time.