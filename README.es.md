# EXIF-CURAT — Limpiador y auditor de metadatos: ver y eliminar datos ocultos de los archivos, analizadores seguros en memoria, licencia permisiva.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · **Español** · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md)

<!-- p0-notice -->
> **PRE-ALFA:** PRE-ALFA: este proyecto NO elimina completamente los metadatos. Solo existe un esqueleto inicial, limitado a JPEG: quita los segmentos Exif/XMP (APP1) e IPTC (APP13), los comentarios y los datos finales, pero conserva el perfil ICC y los demás segmentos (algunos pueden aún contener datos identificativos). PNG, WebP, HEIC, TIFF, PDF, Office y vídeo no se tratan, y el resultado no se verifica con un nuevo análisis. No lo uses para anonimizar archivos: una falsa sensación de seguridad es peor que no tener herramienta.

Versión: 0.1.0-alpha.1 · Última actualización: 2026-11-22

🌐 https://exif-curat.chiuta.ro

## Estado

Esqueleto inicial (pre-alfa): el workspace compila y las pruebas pasan en CI. Cada función prevista es una tarea abierta en `docs/issues/`.

## Compilar y probar

```bash
cargo test --workspace
cargo run -p exif-curat-cli -- scan photo.jpg
```

## Contribuir

Lee `CONTRIBUTING.md`, elige una tarea con la etiqueta `good first issue` en `docs/issues/` y abre un pull request. Ninguna contribución es demasiado pequeña: una fila de tabla, una prueba o una traducción cuentan.

## Implementación independiente

Escrita a partir de especificaciones públicas y manuales; no se ha copiado código fuente de terceros (véase `CLEANROOM.md`).

<!-- fff:quality:start -->
## Calidad y seguridad

- **Notificación de vulnerabilidades:** véase `SECURITY.md`.
- **Actualizaciones de dependencias:** Dependabot está activado (`.github/dependabot.yml`).

Los detalles de las últimas comprobaciones (formato, linting, pruebas, auditoría de dependencias) están en el README principal.
<!-- fff:quality:end -->

## Licencia

Apache-2.0 — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Apoyo

Trade-free: sin rastreo ni publicidad. Si te resulta útil, puedes apoyar al autor: https://buymeacoffee.com/echo.of.the.strings
