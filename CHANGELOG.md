# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.4.4] - 2026-12-27
### Fixed
- `kettle find` could miss a kettle that was online, because it asked every address only once, and an idle kettle
  doesn't always answer the first time. Now it keeps asking for up to 20 seconds and stops as soon as the kettle
  answers. `kettle setup` searches for the full 20 seconds, because it doesn't know yet which device is yours.
- The search could also silently skip some addresses when the send queue was full. Now it sends to them again.

## [1.4.3] - 2026-12-09
### Added
- Added some recommendations if 'kettle find' can't find a kettle, but should.
  For example, after re-connect and IP change.

## [1.4.2] - 2026-12-02
### Added
- When a command (`boil`, `warm`, `cancel`, `status`, `info`, `hello`) gets no reply from the kettle at its saved IP,
  it asks `Run kettle find? [y/N]`. On `y` it searches the network for the kettle, saves the new IP and runs the
  command again. Without a terminal it only prints the hint. Not asked when `--ip` is given.

## [1.4.1] - 2026-11-08
### Changed
- The Homebrew formula is renamed to `kettle-x2p-cli` (as on PyPI), because `kettle` is taken in homebrew-core:
  use `brew install kettle-x2p-cli`. The installed command is still `kettle`.

## [1.4.0] - 2026-11-04
### Added
- `--verbose` (`-v`) after the command (`boil`, `warm`, `shell`) shows the "About to send set_properties" request.
  Before the command `-v` is still `--version`.
- `--force-on` (`-f`) for `boil` and `warm`: also writes `on=true` (2,7), for a kettle that stays idle after the
  normal request.
- `--keep` takes the time as `h:mm` too: `--keep 1:30` is 1.5 hours.

### Changed
- `boil` and `warm` no longer print the "About to send set_properties" block unless `--verbose` is given
  (`--dry-run` still prints the request).
- When the kettle is still idle after `boil` or `warm`, the message depends on the water: colder than the target
  suggests `--force-on`, at or above the target says there was nothing to heat.
- No fault is shown as `no fault (0)` (was `OK (0)`) in `status`, and the same way in the line printed before
  heating and in the `status:` line printed after it. That line now has the same shape as the one before heating,
  `status: water at 70 C, idle, no fault (0).`, without the word `fault` in front of the fault.
- The heating state shows its target, `heating to 70 C`, in `status` and in the line printed after `boil`/`warm`.
  Only the word `heating` is coloured.
- Minimum supported Python is now 3.10 (3.9 reached end of life in October 2025).

## [1.3.1] - 2026-10-28
### Added
- Coloured output in a terminal: the help and usage lines (the same colours on every Python version), `status`
  (state, fault, temperatures), heating and setup steps, warnings and errors, and `--debug` lines. Piped or
  redirected output stays plain; `NO_COLOR=1` turns the colours off, `FORCE_COLOR=1` keeps them.

## [1.3.0] - 2026-10-21
### Added
- `-y` as a short form of `--yes`.

### Changed
- The fault is shown as `OK (0)` or `something wrong (N)` in `status`, in the line printed after `boil`/`warm`
  and in the refusal to heat.
- `status` shows the target mode with its name and code, like the state: `heating (0)`, `boiling (1)`,
  `preset 1 (10)` to `preset 6 (15)`, and `unknown (N)` for any other code.

## [1.2.0] - 2026-10-20
### Changed
- **Breaking:** `--yes`, `--dry-run`, `--timeout` and `--debug` now go after the command, like `--keep`
  (`kettle warm 70 --dry-run`, not `kettle --dry-run warm 70`). Before the command they are rejected with a hint.
  In `kettle shell` they can be given once for the whole session (`kettle shell --yes`) or per command.
- `--help` and the README list the options in two blocks: call options (before the command: `--ip`, `--token`,
  `--force-model`) and command options (after it: `--keep`, `--yes`, `--dry-run`, `--timeout`, `--debug`).
- The `usage:` line shows them behind the command too, and spells every option in its long form (`--help`, not `-h`).

## [1.1.0] - 2026-10-19
### Added
- `stop` as an alias of `cancel`.
- `-v` as a short form of `--version`.
- `--keep [[temp] hours]` (`-k`) for `boil` and `warm`: keep the water warm after heating. The time is in hours (1-24,
  fractions like `1.5` work). The temperature defaults to the heating target (99 °C for `boil`), the time to 1 hour;
  a single value is the time (`warm 70 -k 2`).
- `--ip`, `--timeout` and `--force-model` are now described in `--help`.

### Changed
- **Breaking:** `warm-to <temp>` and `warm-keep <temp> <minutes>` are replaced by a single `warm <temp>`. Without
  `--keep` the kettle stops after heating; `warm-keep 80 120` is now `warm 80 --keep 2` (the time is in hours).
- `kettle --help` output was updated.

## [1.0.1] - 2026-10-18
### Added
- A standalone Windows binary, `kettle.exe` (built with Nuitka, not code-signed), is attached to GitHub releases for
  Windows users without Python.

## [1.0.0] - 2026-10-16
### Added
- Initial release, available from [PyPI](https://pypi.org/project/kettle-x2p-cli/) (`pip install kettle-x2p-cli`),
  the [mane tap](https://github.com/ManeFunction/homebrew-tap) (`brew install kettle`) and GitHub releases.
  Local control of the Xiaomi Smart Kettle 2 Pro (EU, `xiaomi.kettle.v20`) over the LAN:
  `boil`, `warm-to <temp>`, `warm-keep <temp> <minutes>`, `cancel` and `status`, plus an interactive `shell`.
- `kettle setup`: guided first-time setup with on-screen instructions. It explains how to pair the kettle in the
  Xiaomi Home app, where to get the token extractor, asks for the token (hidden input), finds the kettle on the
  network by trying the token on each Xiaomi device, then verifies and saves it.
- `info`, `find` (re-locates the kettle after an IP change) and `hello` (raw handshake, for diagnostics).
- `provision` for an advanced, experimental Wi-Fi setup of a kettle in setup mode.
- Safety checks before heating: the kettle must be `xiaomi.kettle.v20`, idle, without a fault and on its base;
  the exact writes are printed and confirmed (`--yes` is required without a terminal). `--dry-run` prints the
  requests without sending anything.
- Config in `~/.config/kettle/config.json` (mode 600). The client re-handshakes and re-syncs the device
  timestamp on its own.
- No dependencies: AES-128-CBC is implemented in pure Python (checked against the FIPS-197 and NIST SP 800-38A
  test vectors).
