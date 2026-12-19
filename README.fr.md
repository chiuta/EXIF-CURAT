# EXIF-CURAT — Nettoyeur et auditeur de métadonnées : voir et supprimer les données cachées des fichiers, analyseurs sûrs en mémoire, licence permissive.

[English](README.md) · [Română](README.ro.md) · **Français** · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md)

<!-- p0-notice -->
> **PRÉ-ALPHA:** PRÉ-ALPHA : ce projet NE supprime PAS complètement les métadonnées. Il n'existe qu'un squelette précoce, limité au JPEG : il retire les segments Exif/XMP (APP1) et IPTC (APP13), les commentaires et les données de fin, mais conserve le profil ICC et tous les autres segments (certains peuvent encore contenir des données identifiantes). PNG, WebP, HEIC, TIFF, PDF, Office et vidéo ne sont pas traités, et le résultat n'est pas vérifié par une nouvelle analyse. Ne l'utilisez pas pour anonymiser des fichiers : une fausse sécurité est pire que pas d'outil.

Version : 0.1.0-alpha.1 · Dernière mise à jour : 2026-11-22

🌐 https://exif-curat.chiuta.ro

## État

Squelette précoce (pré-alpha) : le workspace compile et les tests passent en CI. Chaque fonctionnalité prévue est une tâche ouverte dans `docs/issues/`.

## Compiler et tester

```bash
cargo test --workspace
cargo run -p exif-curat-cli -- scan photo.jpg
```

## Contribuer

Lisez `CONTRIBUTING.md`, choisissez une tâche étiquetée `good first issue` dans `docs/issues/` et ouvrez une pull request. Aucune contribution n'est trop petite : une ligne de table, un test ou une traduction comptent.

## Implémentation indépendante

Écrite à partir de spécifications publiques et de manuels ; aucun code source tiers n'a été copié (voir `CLEANROOM.md`).

<!-- fff:quality:start -->
## Qualité et sécurité

- **Signalement des vulnérabilités :** voir `SECURITY.md`.
- **Mises à jour des dépendances :** Dependabot est activé (`.github/dependabot.yml`).

Le détail des derniers contrôles (formatage, linting, tests, audit des dépendances) figure dans le README principal.
<!-- fff:quality:end -->

## Licence

Apache-2.0 — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Soutien

Trade-free : ni pistage ni publicité. Si cela vous est utile, vous pouvez soutenir l'auteur : https://buymeacoffee.com/echo.of.the.strings
