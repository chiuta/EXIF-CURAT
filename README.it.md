# EXIF-CURAT — Sanificatore e revisore di metadati: vedi e rimuovi i dati nascosti dai file, parser sicuri in memoria, licenza permissiva.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · **Italiano** · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md)

<!-- p0-notice -->
> **PRE-ALPHA:** PRE-ALPHA: questo progetto NON rimuove completamente i metadati. Esiste solo uno scheletro iniziale, limitato al JPEG: elimina i segmenti Exif/XMP (APP1) e IPTC (APP13), i commenti e i dati in coda, ma mantiene il profilo ICC e tutti gli altri segmenti (alcuni possono ancora contenere dati identificativi). PNG, WebP, HEIC, TIFF, PDF, Office e video non sono gestiti e il risultato non è verificato da una nuova scansione. Non usarlo per anonimizzare file: una falsa sicurezza è peggio di nessuno strumento.

Versione: 0.1.0-alpha.1 · Ultimo aggiornamento: 2026-11-22

🌐 https://exif-curat.chiuta.ro

## Stato

Scheletro iniziale (pre-alfa): il workspace compila e i test passano in CI. Ogni funzione prevista è un'attività aperta in `docs/issues/`.

## Compilare e testare

```bash
cargo test --workspace
cargo run -p exif-curat-cli -- scan photo.jpg
```

## Contribuire

Leggi `CONTRIBUTING.md`, scegli un'attività con etichetta `good first issue` in `docs/issues/` e apri una pull request. Nessun contributo è troppo piccolo: una riga di tabella, un test o una traduzione contano.

## Implementazione indipendente

Scritta a partire da specifiche pubbliche e manuali; nessun codice sorgente di terzi è stato copiato (vedi `CLEANROOM.md`).

<!-- fff:quality:start -->
## Qualità e sicurezza

- **Segnalazione delle vulnerabilità:** vedere `SECURITY.md`.
- **Aggiornamenti delle dipendenze:** Dependabot è attivo (`.github/dependabot.yml`).

I dettagli degli ultimi controlli (formattazione, linting, test, audit delle dipendenze) si trovano nel README principale.
<!-- fff:quality:end -->

## Licenza

Apache-2.0 — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Sostegno

Trade-free: niente tracciamento, niente pubblicità. Se ti è utile, puoi sostenere l'autore: https://buymeacoffee.com/echo.of.the.strings
