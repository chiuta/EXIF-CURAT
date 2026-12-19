# EXIF-CURAT — Limpador e auditor de metadados: ver e remover dados ocultos de ficheiros, analisadores seguros em memória, licença permissiva.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · **Português** · [Deutsch](README.de.md) · [Magyar](README.hu.md)

<!-- p0-notice -->
> **PRÉ-ALFA:** PRÉ-ALFA: este projeto NÃO remove completamente os metadados. Existe apenas um esqueleto inicial, limitado a JPEG: remove os segmentos Exif/XMP (APP1) e IPTC (APP13), os comentários e os dados finais, mas mantém o perfil ICC e todos os outros segmentos (alguns ainda podem conter dados identificativos). PNG, WebP, HEIC, TIFF, PDF, Office e vídeo não são tratados, e o resultado não é verificado por uma nova análise. Não o use para anonimizar ficheiros: uma falsa sensação de segurança é pior do que não ter ferramenta.

Versão: 0.1.0-alpha.1 · Última atualização: 2026-11-22

🌐 https://exif-curat.chiuta.ro

## Estado

Esqueleto inicial (pré-alfa): o workspace compila e os testes passam no CI. Cada funcionalidade prevista é uma tarefa aberta em `docs/issues/`.

## Compilar e testar

```bash
cargo test --workspace
cargo run -p exif-curat-cli -- scan photo.jpg
```

## Contribuir

Leia `CONTRIBUTING.md`, escolha uma tarefa com a etiqueta `good first issue` em `docs/issues/` e abra um pull request. Nenhuma contribuição é demasiado pequena: uma linha de tabela, um teste ou uma tradução contam.

## Implementação independente

Escrita a partir de especificações públicas e manuais; não foi copiado código-fonte de terceiros (ver `CLEANROOM.md`).

<!-- fff:quality:start -->
## Qualidade e segurança

- **Comunicação de vulnerabilidades:** consulte `SECURITY.md`.
- **Atualizações de dependências:** o Dependabot está ativado (`.github/dependabot.yml`).

Os detalhes das últimas verificações (formatação, linting, testes, auditoria de dependências) estão no README principal.
<!-- fff:quality:end -->

## Licença

Apache-2.0 — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Apoio

Trade-free: sem rastreamento nem publicidade. Se lhe for útil, pode apoiar o autor: https://buymeacoffee.com/echo.of.the.strings
