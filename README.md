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
  <a href="https://portfelj.net/get-the-app.html">Install</a> ·
  <a href="https://github.com/arnika-us/portfelj/releases">Releases</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

---

Portfelj is a tool for inspecting and converting Interactive Brokers flex reports. Browse and search every transaction in your reports, and convert them to XML forms compatible with eDavki (Doh-KDVP, Doh-Div, D-IFI) or CSV (coming soon). Use it from the terminal today, or from the desktop app once it ships.

## Desktop app — coming soon

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/app-dark.webp">
  <img src="assets/app-light.webp" alt="Portfelj desktop app">
</picture>

A native app for macOS, Windows and Linux built on the same engine as the CLI. Download and browse flex reports, review trades, dividends and corporate actions, and export XML files for eDavki without opening a terminal.

> [!TIP]
> Watch this repository (**Watch → Custom → Releases**) to get notified when the app is released.

## Command line tool

Available now for Windows, macOS and Linux (x64 and ARM64).

```sh
# Download flex reports straight from IBKR
portfelj flex web-service download 2026

# View closing trades in 2026
portfelj ledger --tax-year 2026

# Convert to XML forms compatible with eDavki
portfelj edavki --tax-year 2026
```

## Features

- **Flex explorer** for searching securities and transactions in your reports
- **Transaction ledger** with FIFO lot matching, in the trade currency or in euros
- **eDavki XML export**: Doh-KDVP, Doh-Div and D-IFI forms compatible with eDavki
- **CSV export** (coming soon)
- **Direct flex download** from IBKR, no manual exports
- **Corporate actions**: splits, reverse splits, mergers, spin-offs, issue changes, T-bill maturities
- **Account transfers** between IB accounts, including IB branch migrations
- **Migrating from another broker**: import transferred positions manually

## Install

| Platform | Command |
|---|---|
| macOS | `brew install arnika-us/portfelj/portfelj` |
| Windows | Download the `.msi` from [Releases](https://github.com/arnika-us/portfelj/releases) |
| Ubuntu / Debian | Download the `.deb` from [Releases](https://github.com/arnika-us/portfelj/releases), then `sudo dpkg -i portfelj_*.deb` |

See [portfelj.net/get-the-app](https://portfelj.net/get-the-app.html) for step-by-step instructions and how to verify installer signatures.

## Documentation

- [Setting up flex reports](https://portfelj.net/flex-reports.html)
- [Export](https://portfelj.net/edavki.html)
- [Corporate actions](https://portfelj.net/corporate-actions.html)
- [Transfers](https://portfelj.net/trade-transfers.html)
- [Activation](https://portfelj.net/activate.html)
- [Support](https://portfelj.net/support.html)

## License

Portfelj is proprietary software and requires activation. It's provided as is. Portfelj is merely a tool for converting the data in your reports. It is not tax or investment advice. Check all figures before you submit them, and read the liability disclaimer shown on first run.
