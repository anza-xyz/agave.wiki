# Overview
This page seeks to explain why features are used, how they work, and some of the mechanics for setting them up. Enablement is in a separate wiki page [here](https://github.com/solana-labs/solana/wiki/Feature-Activation-Process).

# Why Features?
Features are useful for ensuring the entire cluster is in sync when enabling some capability. Without features, each validator would asynchronously enable the capability whenever they decide to update or pass some config parameter.

# How do Features Work?
Features work by creating a keypair so that features can be identified by a pubkey (and activated via private key). The set of active/inactive features are stored in the Bank, and the set of active features gets updated on epoch boundaries. Conditional logic can then be used in the code to query whether a feature has been activated.

# How do I add a feature?
Note: These instructions provide mechanics on January '23. It is possible specific commands will have changed since then.
1. Create keypair (make sure to save this so it can be used for activation later!)
1. Link the pubkey to a feature module in `feature_set.rs`
1. Add the feature module id and short description to the `FEATURE_NAMES` HashMap in `feature_set.rs`
1. Add whatever conditional logic is necessary (specific to your feature - e.g. `if bank.feature_set.is_active(&feature_set::my_feature::id())`)
1. Create a new Feature Gate issue on GitHub. For example, [#24352](https://github.com/solana-labs/solana/issues/24352)
1. Update the [Feature Gate Activation Schedule](https://github.com/solana-labs/solana/wiki/Feature-Gate-Activation-Schedule) page
1. After code has been pushed in, refer to [Feature Activation Process](https://github.com/solana-labs/solana/wiki/Feature-Activation-Process) for next steps