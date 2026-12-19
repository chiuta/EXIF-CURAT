# EXIF-CURAT — Metaadat-tisztító és -ellenőr: rejtett adatok megtekintése és eltávolítása fájlokból, memóriabiztos elemzők, megengedő licenc.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · **Magyar**

<!-- p0-notice -->
> **PRE-ALFA:** PRE-ALFA: ez a projekt NEM távolítja el teljesen a metaadatokat. Csak egy korai váz létezik, amely kizárólag JPEG-et kezel: eltávolítja az Exif/XMP (APP1) és IPTC (APP13) szegmenseket, a megjegyzéseket és a záró adatokat, de megtartja az ICC-profilt és az összes többi szegmenst (egyesek még hordozhatnak azonosító adatot). A PNG, WebP, HEIC, TIFF, PDF, Office és videófájlok nincsenek kezelve, az eredményt pedig nem ellenőrzi újraszkennelés. Ne használja fájlok anonimizálására: a hamis biztonságérzet rosszabb, mint az eszköz hiánya.

Verzió: 0.1.0-alpha.1 · Utolsó frissítés: 2026-11-22

🌐 https://exif-curat.chiuta.ro

## Állapot

Korai váz (pre-alfa): a workspace lefordul, a tesztek a CI-ben lefutnak. Minden tervezett funkció nyitott feladat a `docs/issues/` mappában.

## Fordítás és tesztelés

```bash
cargo test --workspace
cargo run -p exif-curat-cli -- scan photo.jpg
```

## Közreműködés

Olvasd el a `CONTRIBUTING.md` fájlt, válassz egy `good first issue` címkéjű feladatot a `docs/issues/` mappából, és nyiss pull requestet. Nincs túl kicsi hozzájárulás: egy táblázatsor, egy teszt vagy egy fordítás is számít.

## Független megvalósítás

Nyilvános specifikációk és tankönyvek alapján íródott; harmadik fél forráskódját nem másoltuk (lásd `CLEANROOM.md`).

<!-- fff:quality:start -->
## Minőség és biztonság

- **Sebezhetőségek jelentése:** lásd a `SECURITY.md` fájlt.
- **Függőségfrissítések:** a Dependabot be van kapcsolva (`.github/dependabot.yml`).

A legutóbbi ellenőrzések (formázás, linting, tesztek, függőségi audit) részletei a fő README-ben találhatók.
<!-- fff:quality:end -->

## Licenc

Apache-2.0 — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Támogatás

Trade-free: nincs követés, nincs reklám. Ha hasznos számodra, támogathatod a szerzőt: https://buymeacoffee.com/echo.of.the.strings
