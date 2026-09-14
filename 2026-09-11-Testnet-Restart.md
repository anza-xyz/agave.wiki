## Edit

As of September 14, 2026 15:00 UTC Testnet is back online. The instructions below are no longer relevant. Nodes that haven't yet joined the cluster will need to update their shred version, download a snapshot, and start normally:
```
--expected-shred-version 4457
```

## Summary

Testnet was intentionally halted on September 8, 2026 around 10:00 UTC as part of the routine stabilization process. The restart attempted on September 9 did not succeed as the cluster was unable to finalize a block past the restart slot of 440004500

The restart slot is unchanged at 440004500, but the hard fork is now registered **at** slot 440004500 rather than at 440004501. 
This changes both the shred version and the restart bank hash, so a node that restarts with a snapshot built from the old instructions cannot join the cluster.

| | September 9 attempt | This restart |
|---|---|---|
|Hard fork slot|440004501|440004500|
|Shred version|45567|**4457**|
|Restart bank hash|6H2BY7bkpY5zMugNnKTZ1fMgZfrRDTQs1uN5HRUcBv2t|**8goR7im7b3ZzQLWSNQymoZN1HhciXTEMqi1botrXra8x**|

Do **not** delete your ledger.

## Operator Instructions

### Optional Configuration

For convenience, these environment variables can be configured for use in later commands. 
The paths should match what is configured for your validator. 
Note that if unspecified, snapshots will be read from and written to the ledger directory.
```
export LEDGER_DIR=<your-ledger-path>
export SNAPSHOTS_DIR=<your-snapshots-path>
```

### Step 0: Update to the latest software version

The latest recommended software versions are as follows:
- Agave: v4.3.0-rc.0
- Firedancer: v26.09.2
- Frankendancer: v0.1202.40302

### Step 1: Stop the validator process if you have not already done so

### Step 2: Remove any snapshot created for the September 9 attempt

**This step is required.** A hard fork at slot 440004500 is silently ignored if the snapshot being loaded is itself at slot 440004500, because that bank is already frozen. 
If you leave an old 440004500 snapshot in `$SNAPSHOTS_DIR`, Step 4 will simply reproduce it, with the old shred version and the old bank hash.

List the snapshots present:
```
ls $SNAPSHOTS_DIR/snapshot-*
```

Delete any full snapshot for slot 440004500, for example:
```
rm $SNAPSHOTS_DIR/snapshot-440004500-*.tar.zst
```

The base for Step 4 must be a snapshot taken **before** the halt, that is, a full snapshot at a slot below 440004500 plus any incremental below 440004500. 
If you no longer have one, fetch a pre-halt snapshot before continuing.

### Step 3: Verify your pre-halt state

Run the following command to check your node's latest optimistically confirmed slot:
```
agave-ledger-tool blockstore latest-optimistic-slots \
--ledger $LEDGER_DIR \
--exclude-vote-only-slots
```

The expected output is:
```
Slot: 440004500
Bank hash: 6H2BY7bkpY5zMugNnKTZ1fMgZfrRDTQs1uN5HRUcBv2t
```

This is the **pre-hard-fork** hash of slot 440004500, which is why it is the same value as in the previous instructions. The restart snapshot you create in Step 4 will have a different hash.

If you participated in the September 9 attempt, your blockstore also contains slots above 440004500, but none of them were ever optimistically confirmed, so this command still reports 440004500. Those slots require no action; the validator discards them automatically on startup.

### Step 4: Create restart snapshot

Note that `--hard-fork` is 440004500, the same slot as the snapshot itself.
```
agave-ledger-tool create-snapshot \
--ledger $LEDGER_DIR \
--snapshots $SNAPSHOTS_DIR \
--hard-fork 440004500 \
-- 440004500 $SNAPSHOTS_DIR
```

### Step 5: Verify created snapshot

The output from the previous step should include the following at (or near) the end:
```
Successfully created snapshot for slot ...
Shred version: ...
```

The values must match the following:
```
Slot: 440004500
Hash: 8goR7im7b3ZzQLWSNQymoZN1HhciXTEMqi1botrXra8x
Shred version: 4457
```

You should also see this line earlier in the output, confirming the hard fork was applied:
```
WARN solana_runtime::bank] hard fork at slot 440004500 by hashing [1, 0, 0, 0, 0, 0, 0, 0]:
  5cQvWSxrNgjVuLEvYUu8xiWXAJw1ZHc1BiM8aVDPxn7 => 8goR7im7b3ZzQLWSNQymoZN1HhciXTEMqi1botrXra8x
```

If you instead get shred version `45567` and hash `6H2BY7bkpY5zMugNnKTZ1fMgZfrRDTQs1uN5HRUcBv2t`, the hard fork was ignored because an old 440004500 snapshot was used as the base. Return to Step 2 and re-run Step 4. Do not proceed with that snapshot.

### Step 6: Update validator configuration

Perform the following client specific configuration.

#### Agave

Add these arguments to your validator startup script:
```
--wait-for-supermajority 440004500 \
--expected-shred-version 4457 \
--expected-bank-hash 8goR7im7b3ZzQLWSNQymoZN1HhciXTEMqi1botrXra8x \
```

`--wait-for-supermajority 440004500` is required. Besides gating the restart, it is what triggers the automatic discard of the slots left over from the September 9 attempt.

#### Firedancer

Remove any stale snapshots, then modify the `config.toml`:

```
[consensus]
    expected_shred_version = 4457
    wait_for_supermajority_with_bank_hash = "8goR7im7b3ZzQLWSNQymoZN1HhciXTEMqi1botrXra8x"
    wait_for_vote_to_start_leader = false
[snapshots]
    incremental_snapshots = false
    [snapshots.sources]
        servers = [ ] # list of http(s) addresses to download, optional
        [snapshots.sources.gossip]
            allow_any = false
            allow_list = [ ] # list of pubkeys to download, optional
```

**Important:** current Firedancer does NOT treat stale wait-for-supermajority config as a no-op. Post-Restart, revert the changes to the config.toml (keeping expected_shred_version). This can be done while the validator is running. Future release(s) will not require this cleanup step.

#### Frankendancer

Add these parameters into the `[consensus]` section of the configuration file:
```
expected_shred_version = 4457
wait_for_supermajority_at_slot = 440004500
expected_bank_hash = "8goR7im7b3ZzQLWSNQymoZN1HhciXTEMqi1botrXra8x"
```

### Step 7: Restart validator and wait for supermajority

The restarted validator will load the snapshot for slot 440004500 and wait for 80% of stake to come online before resuming normal block production/validation.

If running Agave, look for the following periodic log message to confirm the node is waiting:
```
Waiting for 80% of activated stake at slot 440004500 to be in gossip...
```
