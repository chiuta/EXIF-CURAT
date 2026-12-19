# EXIF-CURAT — Curățător și auditor de metadate: vezi și elimini datele ascunse din fișiere, parsere sigure pe memorie, licență permisivă.

[English](README.md) · **Română** · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md)

<!-- p0-notice -->
> **PRE-ALPHA:** PRE-ALPHA: acest proiect NU elimină complet metadatele. Există doar un schelet timpuriu, care tratează doar JPEG: elimină segmentele Exif/XMP (APP1) și IPTC (APP13), comentariile și datele de după final, dar păstrează profilul ICC și toate celelalte segmente (unele pot încă purta date identificatoare). PNG, WebP, HEIC, TIFF, PDF, Office și video nu sunt tratate, iar rezultatul nu e verificat printr-o re-scanare. Nu-l folosi pentru anonimizarea fișierelor: o falsă siguranță e mai rea decât lipsa unui instrument.

Versiune: 0.1.0-alpha.1 · Ultima actualizare: 2026-11-22

🌐 https://exif-curat.chiuta.ro

## Stare

Schelet timpuriu (pre-alfa): workspace-ul se compilează, iar testele trec în CI. Fiecare funcție planificată este o sarcină deschisă în `docs/issues/`.

## Compilare și testare

```bash
cargo test --workspace
cargo run -p exif-curat-cli -- scan photo.jpg
```

## Contribuie

Citește `CONTRIBUTING.md`, alege o sarcină etichetată `good first issue` din `docs/issues/` și deschide un pull request. Nicio contribuție nu e prea mică: un rând de tabel, un test sau o traducere contează.

## Implementare independentă

Scrisă pornind de la specificații publice și manuale; nu s-a copiat cod sursă de la terți (vezi `CLEANROOM.md`).

<!-- fff:quality:start -->
## Calitate și securitate

- **Raportarea vulnerabilităților:** vezi `SECURITY.md`.
- **Actualizări ale dependențelor:** Dependabot este activat (`.github/dependabot.yml`).

Detaliile ultimelor verificări (formatare, linting, teste, audit al dependențelor) se găsesc în README-ul principal.
<!-- fff:quality:end -->

## Licență

Apache-2.0 — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Sprijin

Trade-free: fără urmărire, fără reclame. Dacă ți-e de folos, poți sprijini autorul: https://buymeacoffee.com/echo.of.the.strings
