# EXIF-CURAT — Metadaten-Bereiniger und -Prüfer: versteckte Daten in Dateien sehen und entfernen, speichersichere Parser, permissive Lizenz.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · **Deutsch** · [Magyar](README.hu.md)

<!-- p0-notice -->
> **PRE-ALPHA:** PRE-ALPHA: Dieses Projekt entfernt Metadaten NICHT vollständig. Es existiert nur ein früher Rohbau, der ausschließlich JPEG behandelt: Er entfernt die Segmente Exif/XMP (APP1) und IPTC (APP13), Kommentare und angehängte Daten, behält aber das ICC-Profil und alle anderen Segmente (manche können weiterhin identifizierende Daten enthalten). PNG, WebP, HEIC, TIFF, PDF, Office und Video werden nicht behandelt, und das Ergebnis wird nicht durch erneutes Scannen geprüft. Nicht zum Anonymisieren von Dateien verwenden: falsche Sicherheit ist schlimmer als kein Werkzeug.

Version: 0.1.0-alpha.1 · Letzte Aktualisierung: 13.11.2026

🌐 https://exif-curat.chiuta.ro

## Status

Frühes Grundgerüst (Pre-Alpha): Das Workspace baut, und die Tests laufen in der CI durch. Jede geplante Funktion ist eine offene Aufgabe in `docs/issues/`.

## Bauen und testen

```bash
cargo test --workspace
cargo run -p exif-curat-cli -- scan photo.jpg
```

## Mitmachen

Lies `CONTRIBUTING.md`, wähle in `docs/issues/` eine Aufgabe mit dem Label `good first issue` und öffne einen Pull Request. Kein Beitrag ist zu klein: eine Tabellenzeile, ein Test oder eine Übersetzung zählt.

## Unabhängige Implementierung

Geschrieben nach öffentlichen Spezifikationen und Lehrbüchern; es wurde kein fremder Quellcode kopiert (siehe `CLEANROOM.md`).

<!-- fff:quality:start -->
## Qualität und Sicherheit

- **Schwachstellen melden:** siehe `SECURITY.md`.
- **Abhängigkeits-Updates:** Dependabot ist aktiviert (`.github/dependabot.yml`).

Details zu den letzten Prüfungen (Formatierung, Linting, Tests, Abhängigkeitsprüfung) stehen in der Haupt-README.
<!-- fff:quality:end -->

## Lizenz

Apache-2.0 — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Unterstützung

Trade-free: kein Tracking, keine Werbung. Wenn es dir nützt, kannst du den Autor unterstützen: https://buymeacoffee.com/echo.of.the.strings
