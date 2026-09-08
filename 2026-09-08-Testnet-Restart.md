## Summary
As previously announced on [Discord](https://discord.com/channels/428295358100013066/594138785558691840/1545129492996161707), Testnet was intentionally halted on September 8, 2026 around 10:00 UTC as part of routine stabilization process. The following instructions are provided to operators in order to participate in the cluster restart.

## Operator Instructions

### Optional Configuration
For convenience, these environment variables can be configured for use in subsequent commands. The paths should match what is configured for your validator. Note that if unspecified, snapshots will be read from and written to the ledger directory.
```
export LEDGER_DIR=<your-ledger-path>
export SNAPSHOTS_DIR=<your-snapshots-path>
```

### Step 0: Update to the latest software version

The latest recommended software versions are as follows:
- Agave: v4.3.0-rc.0
- Frankendancer: v0.1202.40302

### Step 1: Stop the validator process if you have not already done so

### Step 2: Verify latest optimistically confirmed slot

Run the following command to check your node’s latest optimistically confirmed slot:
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

### Step 3: Create restart snapshot

Run the following command to create a snapshot with several activated feature gate accounts removed:
```
agave-ledger-tool create-snapshot \
--ledger $LEDGER_DIR \
--snapshots $SNAPSHOTS_DIR \
--hard-fork 440004501 \
-- 440004500 $SNAPSHOTS_DIR
```
### Step 4: Verify created snapshot

The output from the previous step should include the following at (or near) the end:
```
Successfully created snapshot for slot ...
Capitalization change: ...
Shred version: ...
```

The values should match the following
```
Slot: 440004500
Hash: 6H2BY7bkpY5zMugNnKTZ1fMgZfrRDTQs1uN5HRUcBv2t
Shred version: 45567
```

### Step 5: Update validator configuration

Perform the following client specific configuration

#### Agave
Add these arguments to your validator startup script:
```
--wait-for-supermajority 440004500 \
--expected-shred-version 45567 \
--expected-bank-hash 6H2BY7bkpY5zMugNnKTZ1fMgZfrRDTQs1uN5HRUcBv2t \
```

#### Frankendancer

Add these parameters into `[consensus]` section of the configuration file:
```
expected_shred_version = 45567
wait_for_supermajority_at_slot = 440004500
expected_bank_hash = "6H2BY7bkpY5zMugNnKTZ1fMgZfrRDTQs1uN5HRUcBv2t"
```

### Step 6: Restart validator and wait for supermajority

The restarted validator will load the snapshot for slot 440004501 and wait for 80% of stake to come online before resuming normal block production/validation.

If running Agave, look for the following periodic log message to confirm the node is waiting:
```
Waiting for 80% of activated stake at slot 440004500 to be in gossip...
```

Stake participation can be tracked by running the following command:
```
agave-validator --ledger $LEDGER_DIR monitor
```
