# rustup: `rustup update` wipes the scratch files of other rustup processes

A plain `rustup update` ends by deleting everything in `$RUSTUP_HOME/downloads`
and `$RUSTUP_HOME/tmp` (`src/cli/rustup_mode.rs`, "cleaning up downloads & tmp
directories"). It does this whatever other rustup processes are doing.

The patch attached to this repo adds three tests to `tests/suite/cli_crash.rs` that show the
effect on a second process. Each test asserts the current (wrong) behaviour.

| Test | Second process | Result |
|---|---|---|
| `update_wipes_downloads_of_concurrent_install` | `rustup toolchain install nightly`, parked before the rename of its first download | `could not rename 'downloaded' file from '….partial'` |
| `update_wipes_tmp_of_concurrent_install` | same, parked after it unpacked a component | `could not read package manifest file: '…/tmp/…/manifest.in'` |
| `update_wipes_rollback_backups_of_concurrent_update` | `rustup update nightly`, parked in the middle of its transaction | rollback fails, and the nightly that worked before is unusable |

In the first two tests the `rustup update` has nothing to do: `stable` is
installed and up to date, and `nightly` is not installed yet.

## Run

Tested on on Linux x86_64 (Ubuntu 24.04.6 LTS).

```sh
git clone https://github.com/rust-lang/rustup && cd rustup
git checkout 57bc6e5f
git apply repro.patch
cargo test --features test --test test_bonanza -- cli_crash::update_wipes
```

Expected:

```
test suite::cli_crash::update_wipes_downloads_of_concurrent_install ... ok
test suite::cli_crash::update_wipes_rollback_backups_of_concurrent_update ... ok
test suite::cli_crash::update_wipes_tmp_of_concurrent_install ... ok
```