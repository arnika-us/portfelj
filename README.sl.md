<p align="center">
  <img src="assets/logo.svg" alt="Portfelj" width="96">
</p>

<h1 align="center">Portfelj</h1>

<p align="center">
  Pregledujte in pretvarjajte flex poročila Interactive Brokers.
</p>

<p align="center">
  <a href="README.md">English</a> · <b>Slovenščina</b>
</p>

<p align="center">
  <a href="https://portfelj.net/sl/">Spletna stran</a> ·
  <a href="https://portfelj.net/sl/download/app.html">Namestitev</a> ·
  <a href="https://github.com/arnika-us/portfelj/releases">Izdaje</a> ·
  <a href="CHANGELOG.md">Dnevnik sprememb</a>
</p>

---

Portfelj je orodje za pregledovanje in pretvorbo flex poročil Interactive Brokers. Pregledujte in iščite vse transakcije v svojih poročilih ter jih pretvorite v CSV ali v obrazce XML, združljive z eDavki (Doh-KDVP, Doh-Div, D-IFI). Uporabljate ga lahko kot namizno aplikacijo ali v terminalu.

## Namizna aplikacija

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/app-dark.webp">
  <img src="assets/app-light.webp" alt="Namizna aplikacija Portfelj">
</picture>

Namizna aplikacija za macOS, Windows in Linux, zgrajena na istem jedru kot orodje CLI. Prenašajte in pregledujte flex poročila, preglejte posle, dividende in korporacijska dejanja ter izvozite podatke v CSV ali datoteke XML za eDavke brez uporabe terminala.

## Orodje CLI

Za delo v terminalu in skripte. Na voljo za Windows, macOS in Linux (x64 in ARM64).

```sh
# Prenos flex poročil neposredno z IBKR
portfelj flex web-service download 2026

# Pregled zaključnih poslov v letu 2026
portfelj ledger --tax-year 2026

# Izvoz v CSV
portfelj export csv -h

# Pretvorba v obrazce XML, združljive z eDavki
portfelj edavki --tax-year 2026
```

## Funkcionalnosti

- **Flex explorer** za iskanje vrednostnih papirjev in poslov v vaših poročilih
- **Knjiga poslov** s povezovanjem po metodi FIFO, v valuti posla ali v evrih
- **Izvoz CSV** za preglednice in druga orodja
- **Izvoz XML za eDavke**: obrazci Doh-KDVP, Doh-Div in D-IFI, združljivi z eDavki
- **Neposreden prenos flex poročil** z IBKR, brez ročnega izvoza
- **Korporacijska dejanja**: razcepitve in združitve delnic, prevzemi, odcepitve, spremembe izdaje, zapadlost zakladnih menic
- **Prenosi med računi** IB, vključno s selitvami med podružnicami IB
- **Prihajate od drugega borznega posrednika?** Ročno vnesite prenesene pozicije

## Namestitev

### Namizna aplikacija

| Platforma | Ukaz |
|---|---|
| macOS | Prenesite datoteko `portfelj_app_*_macos_universal.dmg` z [Izdaj](https://github.com/arnika-us/portfelj/releases) in povlecite Portfelj v mapo Aplikacije |
| Windows | Prenesite datoteko `portfelj_app_*.msi` z [Izdaj](https://github.com/arnika-us/portfelj/releases) |
| Ubuntu / Debian | `sudo apt install portfelj-app` iz [repozitorija APT podjetja Arnika](#repozitorij-apt) |

Podrobna navodila in preverjanje podpisa namestitvenih datotek najdete na [portfelj.net/sl/download/app](https://portfelj.net/sl/download/app.html).

> [!NOTE]
> Aplikacija za macOS še ni notarizirana pri Applu, zato macOS prepreči prvi zagon. Ko [preverite pristnost aplikacije](https://portfelj.net/sl/download/app.html), odprite Sistemske nastavitve → Zasebnost in varnost (System Settings → Privacy & Security) in ob sporočilu o aplikaciji Portfelj kliknite **Vseeno odpri** (**Open Anyway**).

### Orodje CLI

| Platforma | Ukaz |
|---|---|
| macOS | `brew install arnika-us/portfelj/portfelj` |
| Windows | Prenesite datoteko `portfelj_cli_*.msi` z [Izdaj](https://github.com/arnika-us/portfelj/releases) |
| Ubuntu / Debian | `sudo apt install portfelj` iz [repozitorija APT podjetja Arnika](#repozitorij-apt) |

Podrobna navodila in preverjanje podpisa namestitvenih datotek najdete na [portfelj.net/sl/download/cli](https://portfelj.net/sl/download/cli.html).

### Repozitorij APT

Na Ubuntu 24.04, Debian 13 ali novejšem (x86_64 ali arm64) enkrat nastavite repozitorij APT podjetja Arnika na `apt.arnika.tech`:

```sh
curl -fsSLO https://apt.arnika.tech/arnika-archive-keyring.deb
sudo dpkg -i arnika-archive-keyring.deb
sudo apt update
```

Nato namestite namizno aplikacijo (`portfelj-app`), orodje CLI (`portfelj`) ali oboje. Posodobitve prejmete skupaj s preostankom sistema z ukazom `sudo apt upgrade`. Paketi `.deb` so na voljo tudi na strani [Izdaj](https://github.com/arnika-us/portfelj/releases).

## Dokumentacija

- [Nastavitev flex poročil](https://portfelj.net/sl/flex-reports.html)
- [Izvoz](https://portfelj.net/sl/export.html)
- [Korporacijska dejanja](https://portfelj.net/sl/corporate-actions.html)
- [Prenosi](https://portfelj.net/sl/trade-transfers.html)
- [Aktivacija aplikacije](https://portfelj.net/sl/activate.html)
- [Podpora](https://portfelj.net/sl/support.html)

## Licenca

Portfelj je lastniška programska oprema in zahteva aktivacijo. Na voljo je brez kakršnih koli jamstev. Portfelj je zgolj orodje za pretvorbo podatkov iz vaših poročil. To ni davčno ali naložbeno svetovanje. Pred oddajo preverite vse podatke in preberite izjavo o omejitvi odgovornosti, prikazano ob prvem zagonu.
