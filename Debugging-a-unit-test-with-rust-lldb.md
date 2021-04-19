When a unit test is failing, running it inside a debugger is a useful tool to have in your tool belt.  This page contains info about setting up and running unit tests with `rust-lldb`.

## Procedure

1. Build the code in debug mode (debug mode is the default mode for `cargo build`)
    - This is obvious, but worthwhile to mention.  It's likely that the code has already built and the tests have been run, which prompted the reason to run the test(s) in a debugger.
1. Locate the binary to debug
    - The unit test binaries are in `target/debug/deps`.
    - Binaries have a hash appended as a string to the end of the binary's filename.
1. Launch `rust-lldb`
    - `$ rust-lldb target/debug/deps/solana_binary_to_debug-SOMEHASH`
1. Set a breakpoint
    - `(lldb) breakpoint set -r test_name_here`
1. Run
    - `(lldb) run -- test_name_here`