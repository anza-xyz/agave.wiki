
## Edit
As of 2026-10-26 21:50 UTC testnet is back online. The instructions below are no longer relevant. Nodes that haven't yet joined the cluster will need to update their shred version, download a snapshot, and start normally:

    --expected-shred-version 52352 \

***

## Summary
As previously announced on [Discord](https://discord.com/channels/428295358100013066/895740485140906054/1562520371813417031), Testnet was intentionally halted on October 26th, 2026 around 12:00 UTC as part of routine stabilization process. The following instructions are provided to operators in order to participate in the cluster restart.

## Operator Instructions

### Optional Configuration
For convenience, these environment variables can be configured for use in subsequent commands. The paths should match what is configured for your validator. Note that if unspecified, snapshots will be read from and written to the ledger directory.
```
export LEDGER_DIR=<your-ledger-path>
export SNAPSHOTS_DIR=<your-snapshots-path>
```

### Step 0: Update to the latest software version

The latest recommended software versions are as follows:
- Agave: v4.4.0-beta.1
- Firedancer: v26.10.4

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
Slot: 457066978
Bank hash: EuNFjT2f2qNjhBX1zvGTaezjkvnLopvJ5qSaHfStoPsw
```

### Step 3: Create restart snapshot in 2 steps

1) Run the following command to create a snapshot:
```
agave-ledger-tool create-snapshot \
--incremental \
--ledger $LEDGER_DIR \
--snapshots $SNAPSHOTS_DIR \
--  457066978 $SNAPSHOTS_DIR
```

The output should include this at (or near) the end:

```
Successfully created snapshot for slot 457066978, hash EuNFjT2f2qNjhBX1zvGTaezjkvnLopvJ5qSaHfStoPsw: ledger-snapshots/snapshot-457066978-XXXXX.tar.zst
Shred version: 4457
```

2) Hard fork

```
agave-ledger-tool create-snapshot \
--ledger $LEDGER_DIR \
--snapshots $SNAPSHOTS_DIR \
--hard-fork 457066979 \
--hashes-per-tick sleep \
--  457066978 $SNAPSHOTS_DIR
```

### Step 4: Verify created snapshot

The output from the previous step should include the following at (or near) the end:
```
Successfully created snapshot for slot ..., hash ...: ledger/snapshot-2580606-XXXX.tar.zst
Shred version: ...
```
The values should match the following

```
Slot: 457066979
Hash Dq36Y8g1hrsRNCGJjTGhrBUoF8x7o1QuFYLFQPQy6W1e
Shred version: 52352
```

### Step 5: Update validator configuration

Perform the following client specific configuration

#### Agave
Add these arguments to your validator startup script:

--wait-for-supermajority 457066979 \
--expected-shred-version 52352 \
--expected-bank-hash Dq36Y8g1hrsRNCGJjTGhrBUoF8x7o1QuFYLFQPQy6W1e \


#### Firedancer

Remove any stale snapshots, then add these parameters into [consensus] section of the configuration file:
```
expected_shred_version = 52352
wait_for_supermajority_at_slot = 457066979
wait_for_supermajority_with_bank_hash = "Dq36Y8g1hrsRNCGJjTGhrBUoF8x7o1QuFYLFQPQy6W1e"
```

**Important:** wait_for_vote_to_start_leader must be set to "auto" (the default)

### Step 6: Restart validator and wait for supermajority

The restarted validator will load the snapshot for slot 457066979 and wait for 80% of stake to come online before resuming normal block production/validation.

If running Agave, look for the following periodic log message to confirm the node is waiting:
```
Waiting for 80% of activated stake at slot 457066979 to be in gossip...
```

Stake participation can be tracked by running the following command:
```
agave-validator --ledger $LEDGER_DIR monitor
```
