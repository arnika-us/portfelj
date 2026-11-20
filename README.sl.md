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
  <a href="https://portfelj.net/sl/get-the-app.html">Namestitev</a> ·
  <a href="https://github.com/arnika-us/portfelj/releases">Izdaje</a> ·
  <a href="CHANGELOG.md">Dnevnik sprememb</a>
</p>

---

Portfelj je orodje za pregledovanje in pretvorbo flex poročil Interactive Brokers. Pregledujte in iščite vse transakcije v svojih poročilih ter jih pretvorite v obrazce XML, združljive z eDavki (Doh-KDVP, Doh-Div, D-IFI), ali v CSV (kmalu na voljo). Že danes ga lahko uporabljate v terminalu, kmalu pa tudi kot namizno aplikacijo.

## Namizna aplikacija — kmalu

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/app-dark.webp">
  <img src="assets/app-light.webp" alt="Namizna aplikacija Portfelj">
</picture>

Namizna aplikacija za macOS, Windows in Linux, zgrajena na istem jedru kot orodje CLI. Prenašajte in pregledujte flex poročila, preglejte posle, dividende in korporacijska dejanja ter izvozite datoteke XML za eDavke brez uporabe terminala.

> [!TIP]
> Spremljajte ta repozitorij (**Watch → Custom → Releases**) in GitHub vas bo obvestil, ko bo aplikacija izšla.

## Orodje CLI

Na voljo že zdaj za Windows, macOS in Linux (x64 in ARM64).

```sh
# Prenos flex poročil neposredno z IBKR
portfelj flex web-service download 2026

# Pregled zaključnih poslov v letu 2026
portfelj ledger --tax-year 2026

# Pretvorba v obrazce XML, združljive z eDavki
portfelj edavki --tax-year 2026
```

## Funkcionalnosti

- **Flex explorer** za iskanje vrednostnih papirjev in poslov v vaših poročilih
- **Knjiga poslov** s povezovanjem po metodi FIFO, v valuti posla ali v evrih
- **Izvoz XML za eDavke**: obrazci Doh-KDVP, Doh-Div in D-IFI, združljivi z eDavki
- **Izvoz CSV** (kmalu na voljo)
- **Neposreden prenos flex poročil** z IBKR, brez ročnega izvoza
- **Korporacijska dejanja**: razcepitve in združitve delnic, prevzemi, odcepitve, spremembe izdaje, zapadlost zakladnih menic
- **Prenosi med računi** IB, vključno s selitvami med podružnicami IB
- **Prihajate od drugega borznega posrednika?** Ročno vnesite prenesene pozicije

## Namestitev

| Platforma | Ukaz |
|---|---|
| macOS | `brew install arnika-us/portfelj/portfelj` |
| Windows | Prenesite datoteko `.msi` z [Izdaj](https://github.com/arnika-us/portfelj/releases) |
| Ubuntu / Debian | Prenesite datoteko `.deb` z [Izdaj](https://github.com/arnika-us/portfelj/releases) in zaženite `sudo dpkg -i portfelj_*.deb` |

Podrobna navodila in preverjanje podpisa namestitvenih datotek najdete na [portfelj.net/sl/get-the-app](https://portfelj.net/sl/get-the-app.html).

## Dokumentacija

- [Nastavitev flex poročil](https://portfelj.net/sl/flex-reports.html)
- [Izvoz](https://portfelj.net/sl/edavki.html)
- [Korporacijska dejanja](https://portfelj.net/sl/corporate-actions.html)
- [Prenosi](https://portfelj.net/sl/trade-transfers.html)
- [Aktivacija aplikacije](https://portfelj.net/sl/activate.html)
- [Podpora](https://portfelj.net/sl/support.html)

## Licenca

Portfelj je lastniška programska oprema in zahteva aktivacijo. Na voljo je brez kakršnih koli jamstev. Portfelj je zgolj orodje za pretvorbo podatkov iz vaših poročil. To ni davčno ali naložbeno svetovanje. Pred oddajo preverite vse podatke in preberite izjavo o omejitvi odgovornosti, prikazano ob prvem zagonu.
