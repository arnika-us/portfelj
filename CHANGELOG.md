# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.12.1] - 2027-01-01

### Fixed

- Accept license keys entered with hyphens


## [0.12.0] - 2026-12-31

### Added

- Add commission to the CSV trade export
- Add homebrew cask for the Portfelj GUI app

### Changed

- [Breaking] Sign the macOS desktop app and command line tool with an Apple Developer ID and notarize them. Desktop app 0.11.0 and older can't update to this version, install it from the DMG once.
- [Breaking] Require macOS 10.15 or later
- Move sensitive data such as Flex Web Service credentials to Keychain, shared by the desktop app and command line tool

### Fixed

- Fix parsing of flex reports with transfers from other brokers or transfer lots


## [0.11.0] - 2026-12-26

### Added

- Realized P/L screen in the desktop app, with cost basis, proceeds and commission of positions closed in a year
- Show realized profit and loss in `portfelj ledger --tax-year`
- Show commissions with `portfelj ledger --commission` and the "Show commissions" view option in the desktop app

### Changed

- Desktop app remembers view options between launches
- Positions list keeps the selected position and scroll position when switching screens


## [0.10.0] - 2026-12-21

### Added

- Add subscribable rights issue handling
- Add handling for securities delisted as worthless
- Show symbols a security was previously known by in the desktop app and `portfelj ledger`
- `portfelj ledger --symbol` also matches previous symbols
- Desktop app search supports `^ab`, `ab$`, `^ab$` and `~ab`, as in the CLI

### Changed

- Leave lapsed rights and other zero-value securities out of Doh-KDVP, Doh-IFI and the CSV trade export
- Rename trade columns "Quantity" and "Balance" to "Change" and "Quantity", including in the CSV trade export
- Desktop app search matches the start of words in names and lists exact symbol matches first
- Security details in the desktop app can be selected and copied as text, replacing the copy buttons for ISIN and contract ID
- Trade transfers fill in the account ID when all flex reports belong to one account, and keep the picked security if adding fails
- Use the system proxy settings on macOS and Windows

### Fixed

- Fix online security lookup for trade transfers and `portfelj ib-contract`


## [0.9.0] - 2026-12-19

### Added

- Add forward split handling for stocks
- Desktop app for macOS (Apple silicon and Intel) as a DMG on the GitHub releases page. It isn't notarized yet, so macOS blocks the first launch: open it with "Open Anyway" in System Settings → Privacy & Security.
- On macOS, updates can be installed from the desktop app's Settings. When you choose to install one, the app downloads the DMG, verifies it and restarts as the new version.

### Changed

- The macOS command line tool is signed with the same certificate as the desktop app.


## [0.8.0] - 2026-12-14

### Added

- Desktop app for Linux and Windows: the `portfelj-app` package in the apt repository, `portfelj_app_<version>_…` deb downloads (amd64 and arm64), and MSI installers for x64 and arm64. The macOS app follows once it's signed and notarized.
- Desktop app checks for updates when it starts and shows in the sidebar when one is available. Settings shows the release notes and checks again on request. On Windows it downloads the signed installer, verifies it and runs it.
- `portfelj activation get --refresh` checks the license with the activation server, even if it was checked recently. A license key used on too many devices is only checked again this way, or by entering the key with `portfelj activation set`.

### Changed

- [Breaking] On Windows, the CLI is now called "Portfelj CLI" and installs to `C:\Program Files\Portfelj CLI`, because the desktop app installs to `C:\Program Files\Portfelj`. The installer moves the CLI and updates `PATH`. If your PowerShell profile loads completions from `C:\Program Files\Portfelj\portfelj.ps1`, change it to `C:\Program Files\Portfelj CLI\portfelj.ps1`.
- Use shared HTTP connection pool for majority of network tasks.
- The Windows installer downloaded by `portfelj software-update upgrade` and the desktop app is checked against the SHA-256 digest GitHub publishes for it.
- `portfelj ledger --tax-year` now needs a license only for the current and previous tax year (and future years), going by the activation server’s clock. Older years and `ledger` without `--tax-year` work without a license. `export` and `edavki` still always need one.

### Fixed

- When the activation server can’t be reached, the cached activation is used if it’s still active and not expired. Before, the license counted as inactive once the cached check was more than 24 hours old. Rejections from the server, like an invalid key, still apply.
- Network requests now time out, so a network that doesn’t pass traffic no longer hangs commands.
- `portfelj software-update upgrade` no longer fails to start the installer when the download path contains a space.
- `portfelj software-update upgrade` no longer cuts off the end of the downloaded installer, which then failed signature validation.
- `portfelj activation buy` no longer says "You're all set!" when the entered license key isn't active, for example when it's used on too many devices. It shows the status and exits with an error.


## [0.7.0] - 2026-11-25

### Added

- Add command to buy subscription via CLI: `portfelj activation buy`
- Mask license key entry in CLI commands. `portfelj activation set` without `--key` prompts for key entry.
- Add export to CSV. See `portfelj export csv -h` for more info.

### Changed

- [Breaking] Remove `--cinema-mode` and `--table-style` CLI options. Use `CINEMA_MODE=true` and the new `TABLE_STYLE=<style>` environment variables instead.

### Removed

- [Breaking] Stop shipping the Windows zip archive. Install the CLI with the MSI installer instead.

### Fixed

- Fix error message garbling the terminal when a CLI prompt is interrupted with Ctrl+C.


## [0.6.1] - 2026-11-22

### Changed

- Rename CLI downloads to `portfelj_cli_<version>_…` (`portfelj-cli-<version>-…` for macOS), to tell them apart from the upcoming desktop app.
- `portfelj software-update check` on macOS says to update with `brew upgrade portfelj` instead of listing downloads.

### Removed

- Stop attaching the macOS archives to releases. They're published with the Homebrew tap, install the CLI with `brew install arnika-us/portfelj/portfelj`.
- [Breaking] Stop shipping the macOS pkg installer. Install the CLI with Homebrew instead. To remove a pkg install, delete `/usr/local/bin/portfelj` and the `portfelj` completions under `/usr/local/share`, then run `sudo pkgutil --forget net.portfelj.cli`.

### Fixed

- Make `portfelj software-update` only consider the CLI's own downloads, so that `upgrade` on Windows doesn't install the desktop app's MSI once releases include it.
- List the Linux arm64 downloads in `portfelj software-update check`, which showed nothing on Linux arm64.


## [0.6.0] - 2026-11-08

### Changed

- [Breaking] SSL certificate migration on a backend.
- [Breaking] Temporarily disable support for Keychain on macOS due to excessive password prompts until codesigning is available. There is no migration path for apps that already used Keychain prior to this upgrade.
- [Breaking] Store secrets in Secret Service on Linux instead of kernel keyutils, which lose them after a reboot. Requires a running Secret Service provider such as GNOME Keyring or KWallet. Secrets stored in keyutils are not migrated.


## [0.5.2] - 2026-10-27

### Changed

- Reduce download size of Homebrew distribution.


## [0.5.1] - 2026-10-27

### Changed

- End year-to-date flex reports on the last weekday, e.g. Friday when downloading over the weekend
- Stop downloading flex reports once IBKR blocks the Flex Web Service token for 24 hours after too many failed attempts (error 1025)
- Retry flex report downloads whenever IBKR asks to try again shortly, with requests spaced 6 seconds apart to stay within IBKR's limit of 10 requests per minute
- Explain expired or invalid tokens and invalid query IDs when downloading flex reports


## [0.5.0] - 2026-10-19

### Added

- Add shell completions via `portfelj completions <SHELL>`, installed by Homebrew, deb, pkg and MSI installers
- Add ability to download flex reports directly from IBKR (e.g: `portfelj flex web-service download 2026`)

### Changed

- Recognize all IBKR order types and the `LF` notes code; unknown order types and notes codes no longer prevent flex reports from loading

### Removed

- Breaking: remove `--xml-dir` parameter from `edavki` and `ledger` CLI commands. Default `flex` folder in the current directory is used instead.


## [0.4.0] - 2026-03-02

### Added

- Add distribution for ARM64 Linux builds

### Changed

- Streamline integration with external data provider services


## [0.3.2] - 2026-03-02

### Changed

- Improve XML parsing performance


## [0.3.1] - 2025-12-28

### Added

- [Windows] Add automatic updates on Windows. Example: `portfelj software-update upgrade`

### Fixed

- [Windows] Fix issues with missing vcruntime140.dll


## [0.3.0] - 2025-12-26

### Added

- EDGAR: add company sector in the output when available
- Add offline cache for tickers and business data for over 12,000 companies trading on the US exchanges
- Add support for dividends (Doh-Div)
- Display "report date" for corporate actions and cash transactions to indicate when corrections take place.
- Add software update check. Example: `portfelj software-update check`

### Changed

- [Linux] Breaking: change deb installation directory from `/usr/local/bin` to `/usr/bin`

### Fixed

- Handle special reverse split involving issue change
- Handle mergers with multiple share distributions


## [0.2.1] - 2025-12-06

### Added

- Add missing transaction codes: automatic exercise (AEx), automatic FX conversion (AFx), margin violation (L)


## [0.2.0] - 2025-07-20

### Added

- Add D-IFI generator
- Add option to override working directory via `-w` or `--working-directory`


## [0.1.0] - 2025-05-18

### Added

- Initial release
