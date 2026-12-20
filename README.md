# SigmaOS-brightness-control

Display brightness control for SigmaOS — keyed brightness levels with persistent store and OSD-style reporting.

- **Category:** Desktop/UI
- **Engine:** power_display
- **Language:** Rust

## Usage

```sh
sigmaos-brightness-control [--store PATH] <command>
# commands: register <key> <value> · unregister <key> · get <key> · list · stats
```

Backlight/device brightness registry; integrates with `SigmaOS-power-mgmt` policies.

## Build & Test

```sh
cargo build
cargo test
```

Tests follow AAA pattern (`tests/integration_test.rs`).

Part of the SigmaOS multi-repository component ecosystem.

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector and registry
