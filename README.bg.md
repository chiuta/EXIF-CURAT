# EXIF-CURAT — Почистване и одит на метаданни: вижте и премахнете скритите данни от файловете, парсери, безопасни по отношение на паметта, разрешителен лиценз.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · **Български** · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Версия: 0.1.0-alpha.1 · Последна актуализация: 2026-11-22

🌐 https://exif-curat.chiuta.ro

## Състояние

Ранен скелет (pre-alpha): работното пространство се компилира и тестовете минават в CI. Всяка планирана функция е отворена задача в `docs/issues/`.

## Компилиране и тестване

```bash
cargo test --workspace
cargo run -p exif-curat-cli -- scan photo.jpg
```

## Допринесете

Прочетете `CONTRIBUTING.md`, изберете задача с етикет `good first issue` от `docs/issues/` и отворете pull request. Никой принос не е твърде малък: ред в таблица, тест или превод се отчитат.

## Независима реализация

Написано по публични спецификации и учебници; не е копиран изходен код на трети страни (вижте `CLEANROOM.md`).

## Лиценз

MIT — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Подкрепа

Trade-free: без проследяване, без реклами. Ако е полезно, можете да подкрепите автора: https://buymeacoffee.com/echo.of.the.strings
