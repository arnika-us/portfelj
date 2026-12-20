<p align="center">
  <img src="assets/logo.svg" alt="Portfelj" width="96">
</p>

<h1 align="center">Portfelj</h1>

<p align="center">
  Inspect and convert Interactive Brokers flex reports.
</p>

<p align="center">
  <b>English</b> · <a href="README.sl.md">Slovenščina</a>
</p>

<p align="center">
  <a href="https://portfelj.net">Website</a> ·
  <a href="https://portfelj.net/download/app.html">Install</a> ·
  <a href="https://github.com/arnika-us/portfelj/releases">Releases</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

---

Portfelj is a tool for inspecting and converting Interactive Brokers flex reports. Browse and search every transaction in your reports, and convert them to CSV or to XML forms compatible with eDavki (Doh-KDVP, Doh-Div, D-IFI). Use it from the desktop app or from the terminal.

## Desktop app

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/app-dark.webp">
  <img src="assets/app-light.webp" alt="Portfelj desktop app">
</picture>

A native app for macOS, Windows and Linux built on the same engine as the CLI. Download and browse flex reports, review trades, dividends and corporate actions, and export to CSV or XML files for eDavki without opening a terminal.

## Command line tool

For the terminal and scripting. Available for Windows, macOS and Linux (x64 and ARM64).

```sh
# Download flex reports straight from IBKR
portfelj flex web-service download 2026

# View closing trades in 2026
portfelj ledger --tax-year 2026

# Export to CSV
portfelj export csv -h

# Convert to XML forms compatible with eDavki
portfelj edavki --tax-year 2026
```

## Features

- **Flex explorer** for searching securities and transactions in your reports
- **Transaction ledger** with FIFO lot matching, in the trade currency or in euros
- **CSV export** for spreadsheets and other tools
- **eDavki XML export**: Doh-KDVP, Doh-Div and D-IFI forms compatible with eDavki
- **Direct flex download** from IBKR, no manual exports
- **Corporate actions**: splits, reverse splits, mergers, spin-offs, issue changes, T-bill maturities
- **Account transfers** between IB accounts, including IB branch migrations
- **Migrating from another broker**: import transferred positions manually

## Install

### Desktop app

| Platform | Command |
|---|---|
| macOS | Download the `portfelj_app_*_macos_universal.dmg` from [Releases](https://github.com/arnika-us/portfelj/releases) and drag Portfelj to Applications |
| Windows | Download the `portfelj_app_*.msi` from [Releases](https://github.com/arnika-us/portfelj/releases) |
| Ubuntu / Debian | `sudo apt install portfelj-app` from the [Arnika APT repository](#apt-repository) |

See [portfelj.net/download/app](https://portfelj.net/download/app.html) for step-by-step instructions and how to verify installer signatures.

> [!NOTE]
> The macOS app isn't notarized by Apple yet, so macOS blocks the first launch. After [verifying the app](https://portfelj.net/download/app.html), open System Settings → Privacy & Security and click **Open Anyway** next to the message about Portfelj.

### Command line tool

| Platform | Command |
|---|---|
| macOS | `brew install arnika-us/portfelj/portfelj` |
| Windows | Download the `portfelj_cli_*.msi` from [Releases](https://github.com/arnika-us/portfelj/releases) |
| Ubuntu / Debian | `sudo apt install portfelj` from the [Arnika APT repository](#apt-repository) |

See [portfelj.net/download/cli](https://portfelj.net/download/cli.html) for step-by-step instructions and how to verify installer signatures.

### APT repository

On Ubuntu 24.04, Debian 13 or newer (x86_64 or arm64), set up the Arnika APT repository at `apt.arnika.tech` once:

```sh
curl -fsSLO https://apt.arnika.tech/arnika-archive-keyring.deb
sudo dpkg -i arnika-archive-keyring.deb
sudo apt update
```

Then install the desktop app (`portfelj-app`), the command line tool (`portfelj`), or both. Updates arrive with the rest of your system through `sudo apt upgrade`. The `.deb` packages are also available from [Releases](https://github.com/arnika-us/portfelj/releases).

## Documentation

- [Setting up flex reports](https://portfelj.net/flex-reports.html)
- [Export](https://portfelj.net/export.html)
- [Corporate actions](https://portfelj.net/corporate-actions.html)
- [Transfers](https://portfelj.net/trade-transfers.html)
- [Activation](https://portfelj.net/activate.html)
- [Support](https://portfelj.net/support.html)

## License

Portfelj is proprietary software and requires activation. It's provided as is. Portfelj is merely a tool for converting the data in your reports. It is not tax or investment advice. Check all figures before you submit them, and read the liability disclaimer shown on first run.
