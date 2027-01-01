# rsemu-cpu-xtensa

[![CI](https://github.com/rsemu/rsemu-cpu-xtensa/actions/workflows/ci.yml/badge.svg)](https://github.com/rsemu/rsemu-cpu-xtensa/actions/workflows/ci.yml)
[![crates.io](https://img.shields.io/crates/v/rsemu-cpu-xtensa.svg)](https://crates.io/crates/rsemu-cpu-xtensa)
[![docs.rs](https://img.shields.io/docsrs/rsemu-cpu-xtensa)](https://docs.rs/rsemu-cpu-xtensa)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Xtensa LX6/LX7 CPU core for the rsemu emulator.

Part of [rsemu](https://github.com/rsemu/rsemu), a multiplatform emulator in
pure Rust built bottom-up on a generic framework. rsemu is split into one
crate per family (CPU cores, device families, buses, host frontends), each in
its own repository under [github.com/rsemu](https://github.com/rsemu), so a
program can depend on exactly the parts it runs. `rsemu` itself is the CLI and
browser frontend over all of them.

## Using it

Add these dependencies to `Cargo.toml`.

```toml
[dependencies]
rsemu-core = "0.2"
rsemu-cpu-xtensa = { version = "0.2", features = ["cpu-xtensa"] }
```

Put this in `src/main.rs` and run `cargo run` to check the registered classes.

```rust
use rsemu_core::machine::Catalog;

fn main() -> rsemu_core::Result<()> {
    let mut catalog = Catalog::new();
    rsemu_cpu_xtensa::register(&mut catalog)?;
    assert!(catalog.registry().get("cpu.xtensa").is_some());
    Ok(())
}
```

The component feature is `cpu-xtensa`.
The default features are `std` and `cpu-xtensa`. See [Cargo.toml](Cargo.toml)
for the full feature list. For a `no_std` build with `alloc`, set
`default-features = false` on both dependencies and keep the component features
you need.

The rsemu dependencies declared by this crate are `rsemu-float`, `rsemu-core`.

## Diagnosing an ESP32 restart

`Device::diagnostics()` samples each core without consuming a pending
reset or interrupt. Compare `pc` and `sp` (the current window's A1) with
the firmware map. `held` reports the external hold input, `waiting`
reports WAITI and `reset_pending` indicates a latched reset request.
The core also reports `cycles`, `cycle_debt`, `ccount` and `bus_faults`.

For a load exception, check `ps`, `epc1`, `exccause` and `excvaddr`.
For example, a cause of 28 is LoadProhibited. These are the current
special register values. They may survive a return from an exception.
Compare the board's loader attempt count across samples to distinguish
repeated boots from a core parked at the reset vector.

## Pending input at a checkpoint

The CPU saves interrupt levels, rising edges awaiting sampling, a pending
reset pulse and the hold input. After a restore, a short pulse still reaches
the next instruction boundary even if the line has already returned low.
This includes a software reset from the ESP32 RTC controller. Saving leaves
the original processor's inputs pending. When restoring devices by hand,
call `Device::after_load` after restoring the input wires, as `Machine::load`
does. That prevents an already asserted level from causing another pulse.

Version 4 CPU payloads still load. They recorded only the interrupt levels,
so a pulse pending at the checkpoint cannot be recovered from them. A
machine restores wired hold levels from its saved nets. Embedders using
`Lines::set_hold` directly should reapply the hold when loading version 4.

## Developing

Clone [rsemu-dev](https://github.com/rsemu/rsemu-dev) and run these commands
from its root.

```sh
./clone-all.sh
cd crates/rsemu-cpu-xtensa
cargo test --all-features
```

The script checks out the crates side by side and writes
`crates/.cargo/config.toml`. Run Cargo inside the crate directory to use
the local dependencies. Each checkout has its own Git history.

See [the project guidelines](https://github.com/rsemu/rsemu/blob/master/CLAUDE.md)
for design rules, source provenance and commit conventions.

## License

MIT. See [LICENSE](LICENSE).
