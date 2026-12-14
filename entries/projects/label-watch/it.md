---
title: "LabelWatch: Monitoraggio delle modifiche alle etichette FDA"
type: project
layout: case-study
lang: it
slug: label-watch
permalink: /it/entries/label-watch/
date: 2026-12-11
year: 2026
image: "/images/projects/label-watch/cover.png"
thumbnail: "/images/projects/label-watch/cover.png"
cover: "/images/projects/label-watch/cover.png"
cover_alt: "Interfaccia web NiceGUI di LabelWatch con le etichette monitorate"
thumbnail_alt: "Anteprima dell'interfaccia web NiceGUI di LabelWatch"
label: "PROGETTO"
role: "Creatore e Sviluppatore"
technologies: [Python, DuckDB, openFDA API, Typer, NiceGUI, ijson, Ollama]
code: "https://github.com/RavinduGoonewardena/label_watch"
demo: ""
paper: ""
excerpt: "Un'applicazione Python che recupera, memorizza in cache e confronta le etichette dei farmaci dall'API openFDA, con CLI interattiva e dashboard web NiceGUI."
---

LabelWatch è un'applicazione Python per monitorare le modifiche alle etichette farmaceutiche utilizzando i dati pubblici della FDA, consentendo di tracciare specifici foglietti illustrativi tramite `set_id` e generare report di confronto in Markdown.

## Problema

Seguire gli aggiornamenti delle etichette FDA (come `boxed_warning`, `contraindications`, `warnings_and_cautions`, `adverse_reactions` e `drug_interactions`) è complesso con semplici query API. L'API openFDA impone un limite di 1.000 record per richiesta, i nomi dei farmaci variano tra produttori e forme farmaceutiche, e i file JSON massivi risultano troppo pesanti e disomogenei per essere caricati interamente in memoria.

## Approccio

LabelWatch combina una cache analitica locale con interrogazioni mirate all'API live:

- **Ingestione in streaming:** `unpacker.py` legge gli archivi ZIP openFDA in streaming tramite `ijson` senza estrarli su disco, scrivendo direttamente in CSV senza saturare la RAM.
- **Cache DuckDB e Watchlist:** `database_reader.py` indicizza i metadati in `fda.duckdb` per ricerche rapide per nome commerciale, generico, produttore e forma farmaceutica, ancorando il monitoraggio al `set_id` stabile di openFDA.
- **Motore di snapshot e diff:** `compare.py` interroga l'API openFDA per ciascun `set_id` monitorato, confronta le sezioni con la baseline salvata tramite `difflib` e genera report in Markdown.
- **Doppia interfaccia e AI locale opzionale:** Offre sia una CLI interattiva (`Typer`, `InquirerPy`, `Questionary`) sia una dashboard web `NiceGUI`, oltre a riepiloghi opzionali generati localmente tramite `Ollama` (`qwen3:0.6b` come default).

## Risultato

Un'applicazione Python completa e strutturata capace di gestire schemi farmaceutici reali e irregolari, supportando profili di monitoraggio personalizzabili oltre al profilo predefinito `default_drug_info` da 15 sezioni, con report riproducibili sia da terminale che da browser.
