# kettle

Control your [Xiaomi Smart Kettle 2 Pro](https://www.mi.com/global/product/xiaomi-smart-kettle-2-pro/) from the
terminal: boil, heat to a temperature, keep warm for up to 24 hours, check the state or stop it. kettle talks to the
kettle directly over your own Wi-Fi. Once set up, it needs no Xiaomi Home app and no cloud.

```
brew install manefunction/tap/kettle-x2p-cli
```
```
pip install kettle-x2p-cli
```

I wrote it for the EU model (BHR9107EU, `xiaomi.kettle.v20`, 1.7 L, 1800 W) and tested it on firmware `2.2.7_0016`.
It needs nothing but Python. The repo is both the tool and a documented protocol reference ([SPEC.md](https://github.com/ManeFunction/kettle-x2p-cli/blob/main/SPEC.md)).
I made it for fun, but setting a kettle from the terminal while working turned out pretty neat :)

```
$ kettle warm 80 --keep 2
warm to 80 C and keep warm at 80 C for 2 h: water at 41 C, idle, no fault (0).
Start heating? [y/N] y
status: water at 41 C, heating to 80 C, no fault (0).
```

## Features

| Command | What it does |
|---|---|
| `kettle setup` | Guided first-time setup: asks for the token, finds the kettle, checks and saves it. |
| `kettle boil` | Heats to boiling (99 °C, the kettle's boil mode), then stops. |
| `kettle warm <40-99>` | Heats to that temperature in °C, then stops. |
| `kettle cancel` (or `stop`) | Stops heating / keep-warm. |
| `kettle status` | State, current temperature, target, fault, keep-warm settings. |
| `kettle shell` | Interactive session with the same commands. |
| `kettle info` | Model, firmware and MAC from the kettle. |
| `kettle find` | Finds the kettle on the network again if its IP changed. |

### Call options

Go right after `kettle`, before the command.

- `--ip <address>` - Kettle IP address (default: the one saved by `kettle setup`).
- `--token <32 hex>` - Kettle token (default: the saved one).
- `--force-model` - Send commands even to a model other than `xiaomi.kettle.v20`. The property IDs may differ there, so only use it if you know they match.
- `-h`, `--help` - Show the help and exit.
- `-v`, `--version` - Show the version and exit.

### Command options

Go after the command, e.g. `kettle warm 70 --dry-run`. `kettle <command> --help` shows the ones it accepts.

- `-k`, `--keep [[<40-99>] <1-24>]` - For `boil` and `warm`: after heating, keep the water warm at that temperature for that many hours (fractions like `1.5` and `h:mm` like `1:30` work). Both parts are optional: the temperature defaults to the heating target (99 °C for `boil`), the time to 1 hour, and a single value is the time.
- `-y`, `--yes` - For `boil`, `warm` and `shell`: skip the heating confirmation.
- `-v`, `--verbose` - For `boil`, `warm` and `shell`: show the `set_properties` request before heating. After the command, `-v` is `--verbose`; before it, `-v` is still `--version`.
- `-f`, `--force-on` - For `boil` and `warm`: also write `on=true` (2,7). Normally not needed: the request alone starts heating. Use it only if `kettle` reports that the kettle stayed idle although the water is colder than the target.
- `--dry-run` - For `boil`, `warm`, `cancel`, `shell` and `provision`: print the requests, send nothing.
- `--timeout <seconds>` - Seconds to wait for a reply from the kettle (default: 3).
- `--debug` - Print the raw packets and requests.

`--yes`, `--verbose`, `--dry-run`, `--timeout` and `--debug` can also be given to `kettle shell`, then they apply to every command typed in it.

**Safety.** Heating commands refuse to start unless the kettle is a `xiaomi.kettle.v20`, idle, on its base and
reporting no fault. A status read that fails or is unclear never starts anything. They ask `y/N` first; add
`--verbose` to see exactly what they will send. Without a terminal, `--yes` is required. This model has no water-level
reading, so low water only shows up as a fault code. Heat water remotely only when you know the kettle has water in it.

## Installation

Install **kettle** with `brew` or `pip` if you can: they also keep it up to date.

1) **brew (Recommended for Mac and Linux users)**
    - Run `brew tap manefunction/tap && brew trust manefunction/tap` in your terminal to add my tap (app source), if you haven't already.
    - Run `brew install kettle-x2p-cli` to install the app.
    - Verify the installation with `kettle --version`.
    - That's it: run `kettle` from any folder.
2) **pip (Recommended for everyone with a Python environment)**
    - Check that you have Python 3.10 or newer: run `python --version` in your terminal. Mac and Linux usually have it
      already; on Windows, get it from the [official website](https://www.python.org/downloads/).
    - Run `pip install kettle-x2p-cli` to install the app from [PyPI](https://pypi.org/project/kettle-x2p-cli). On a
      Mac you may need `pip3` instead of `pip`. Newer systems may ask you to use a virtual environment; then run
      `pipx install kettle-x2p-cli` instead. The package is called `kettle-x2p-cli`; the command is `kettle`.
    - Verify the installation with `kettle --version`.
    - That's it: run `kettle` from any folder.
3) **Ready-to-use Windows binary (for Windows users without Python)**
    - Download `kettle.exe` from the [GitHub Releases](https://github.com/ManeFunction/kettle-x2p-cli/releases) page.
    - It isn't code-signed, so the first time you run it, Windows SmartScreen may warn about an unrecognized
      publisher. Click "More info" → "Run anyway".
    - In Command Prompt or PowerShell, `cd` to the folder with `kettle.exe` and run `.\kettle.exe --version`.
    - That's it: run `.\kettle.exe` from that folder.
4) **From source (for advanced users)**
    - Clone the repository or download the source code from GitHub.
    - Go to the folder with the code in your terminal and run `pip install .`
    - Verify the installation with `kettle --version`.

I built and tested kettle on macOS and Linux. It should work on Windows too, but I haven't tested it there: CI only
checks that the Windows binary starts and reports the right version.

Update it with `pip install --upgrade kettle-x2p-cli` or `brew upgrade`. kettle keeps your settings in
`~/.config/kettle/`, outside the install, so upgrading or reinstalling never loses them.

## First-time setup

Run `kettle setup` and follow the instructions on the screen. It takes about five minutes the first time and is
never needed again unless you re-pair the kettle.

1. **Add the kettle to the Xiaomi Home app** (iOS / Android) so it joins your 2.4 GHz Wi-Fi.
2. **Get the kettle's token** with the free, open-source
   [Xiaomi Cloud Tokens Extractor](https://github.com/PiotrMachowski/Xiaomi-Cloud-Tokens-Extractor). The setup
   screen shows the exact commands for Windows, macOS and Linux. It asks for your Xiaomi login and lists your devices
   with their tokens; copy the 32-character token of *Xiaomi Smart Kettle 2 Pro* (`xiaomi.kettle.v20`).
3. **Paste the token** into `kettle setup` (the input is hidden). It scans your network, tries the token on every
   Xiaomi device it finds, and the one that answers is your kettle.
4. It checks the model and saves everything to `~/.config/kettle/config.json` (readable by you only).

Then try `kettle status`. Reserve the kettle's address in your router (DHCP reservation) so it never moves; if it
does, `kettle find` locates it again.

For scripts, skip the prompts: `kettle --token <token> --ip <ip> setup`. Note that a token typed on the command
line is visible in your shell history, so the interactive prompt is the safer way.

### Why the Xiaomi app and cloud are needed once

The kettle talks to the local network with a secret 16-byte token, and only Xiaomi's cloud keeps it for you.
On firmware `2.2.7` the kettle changes that token when it joins your Wi-Fi, so the token it shows while in
setup mode stops working afterwards. I tried the alternatives (including the app's own extra provisioning parameters,
`kettle provision --app-params`); none gave a usable token without the cloud. After the one-time extraction,
all control is local. If you re-pair or reset the kettle, the token changes and you run `kettle setup` again.

## Usage

```bash
kettle status                  # what is it doing?
kettle boil                    # asks for confirmation, then heats to boiling
kettle warm 70                 # 70 °C, then stop (green tea)
kettle warm 85 --keep 1.5      # 85 °C and keep it there for 1.5 hours
kettle warm 85 --keep 1:30     # the same, written as hours:minutes
kettle warm 85 -k 60 2         # 85 °C, then keep it at 60 °C for 2 hours
kettle warm 60 --keep          # 60 °C and keep 60 °C for the default hour
kettle boil -k 60 2            # boil, then keep at 60 °C for 2 hours
kettle boil -k 3               # boil and keep 99 °C for 3 hours
kettle boil --keep             # boil and keep 99 °C for an hour
kettle stop                    # stop everything (same as cancel)
kettle warm 70 --dry-run       # show what would be sent
kettle shell                   # keep a session open
```

In `kettle shell` you type the same commands without the `kettle` prefix (`boil`, `warm 70`, `status`, `stop`, `quit`).
Keep-warm time is limited by the kettle to 1-24 hours, and the target temperature to 40-99 °C; anything
else is rejected before it is sent.

Output is coloured in a terminal and plain when piped or redirected. Set `NO_COLOR=1` to turn the colours off,
or `FORCE_COLOR=1` to keep them in a pipe.

### Troubleshooting

- **"no reply from ..."**: the kettle is offline, the IP changed (`kettle find`), or the token is out of date
  (the kettle silently ignores requests it cannot decrypt). Run `kettle setup` again if you re-paired it.
- **Setup does not find the kettle**: your computer and the kettle must be on the same network (no guest network
  or VLAN between them). You can enter the IP by hand; it is in your router's client list.
- **"kettle fault: something wrong (N)"**: check the water level and that the kettle sits on its base. Fault codes are
  not documented by Xiaomi; `no fault (0)` means none.

## How it works

The kettle speaks Xiaomi's *miio* protocol over UDP port 54321: a hello handshake that returns the device id and
a timestamp, then JSON-RPC calls encrypted with AES-128-CBC keyed from the token. Its functions are described by
a MIoT spec (service/property numbers); the ones used here are listed in [SPEC.md](https://github.com/ManeFunction/kettle-x2p-cli/blob/main/SPEC.md). The client is a few hundred
lines of standard-library Python, including its own AES, and handles re-handshakes and timestamp drift by itself.

## Notes

kettle is an unofficial project and is not affiliated with Xiaomi.

## Special thanks

- [python-miio](https://github.com/rytilahti/python-miio) for documenting the miio protocol.
- [Xiaomi Cloud Tokens Extractor](https://github.com/PiotrMachowski/Xiaomi-Cloud-Tokens-Extractor) by Piotr Machowski.
- [miot-spec.org](https://home.miot-spec.com/) for the device specs, and username-andrey for
  [Xiaomi Smart Kettle integration for Home Assistant](https://github.com/username-andrey/xiaomi-smart-kettle-ha).

## Author

kettle is made by Ilia Petrov-Komotskii ([Mane Function](https://github.com/ManeFunction)). If you like it, you can [support me on GitHub Sponsors](https://github.com/sponsors/ManeFunction).

## Repository info

This repo follows the [Conventional Commits](https://www.conventionalcommits.org/) specification.

[![GitHub release (latest by date)](https://img.shields.io/github/v/release/ManeFunction/kettle-x2p-cli)](https://github.com/ManeFunction/kettle-x2p-cli/releases/latest)
[![GitHub All Releases](https://img.shields.io/github/downloads/ManeFunction/kettle-x2p-cli/total)](https://github.com/ManeFunction/kettle-x2p-cli/releases)
[![PyPI version](https://img.shields.io/pypi/v/kettle-x2p-cli)](https://pypi.org/project/kettle-x2p-cli/)
[![PyPI downloads](https://img.shields.io/pypi/dm/kettle-x2p-cli)](https://pypi.org/project/kettle-x2p-cli/)
[![GitHub Sponsors](https://img.shields.io/github/sponsors/ManeFunction?label=Sponsor&logo=GitHubSponsors&style=flat)](https://github.com/sponsors/ManeFunction)
