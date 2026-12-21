# SigmaOS-brightness-control

Display brightness control for SigmaOS — keyed brightness levels with persistent store and OSD-style reporting.

## Overview

`SigmaOS-brightness-control` — Display brightness control via sysfs backlight. It follows the fleet-wide
engineering principles: single responsibility, fail-fast errors, secure
defaults, AAA-tested code, and SigmaOS identity only.

## Component Contract

See `COMPONENT.toml` for the machine-readable contract (`provides`,
`depends_on`, maturity). See `AGENTS.md` for agent/contributor rules.

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector and registry
