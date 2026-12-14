---
title: "Costruire LabelWatch: gestire dati openFDA reali e disomogenei"
type: article
layout: article
lang: it
slug: label-watch-architecture
permalink: /it/entries/label-watch-architecture/
date: 2026-12-11
category: "Ingegneria del software"
read_time: 4
image: "/images/articles/label-watch-architecture/cover.png"
thumbnail: "/images/articles/label-watch-architecture/cover.png"
cover: "/images/articles/label-watch-architecture/cover.png"
cover_alt: "Report di confronto in Markdown generato da LabelWatch"
thumbnail_alt: "Anteprima del report di confronto di LabelWatch"
excerpt: "Lezioni apprese nello sviluppo di una pipeline Python che elabora in streaming gli archivi openFDA in DuckDB e confronta le revisioni tramite set_id."
---

Ho sviluppato [LabelWatch](https://github.com/RavinduGoonewardena/label_watch) per andare oltre i dataset già puliti e pronti tipici dei notebook Jupyter. Lavorare con i dati reali delle etichette farmaceutiche dell'API openFDA ha significato affrontare schemi incoerenti, grandi archivi JSON e stato persistente sia da CLI che da interfaccia web.

## Superare i limiti dell'API con una cache ibrida

L'API openFDA impone un limite di 1.000 record per singola query e limita le operazioni con paginazione. Scaricare ripetutamente decine di migliaia di record via HTTP è lento e soggetto a rate-limit.

LabelWatch adotta quindi un modello ibrido:

1. **Ingestione bulk iniziale:** Scarica i pacchetti ZIP openFDA e indicizza i metadati principali in un database locale DuckDB (`fda.duckdb`).
2. **Polling mirato:** Interroga `https://api.fda.gov/drug/label.json` solo per gli specifici `set_id` presenti nella watchlist (`tracked_drugs`).

In questo modo la ricerca locale è istantanea, mentre il rilevamento delle modifiche si basa sempre sui dati live più recenti.

## Streaming di grandi JSON senza esaurire la RAM

Il primo approccio estraeva ogni ZIP su disco, caricava i JSON in DataFrame `pandas` e li concatenava in memoria, saturando rapidamente la RAM a causa delle colonne non uniformi tra i file.

Riscrivere `unpacker.py` per leggere i record in streaming direttamente dagli archivi ZIP tramite `ijson` a piccoli batch verso `final_dataset.csv` ha reso l'ingestione veloce, sicura per la memoria e tollerante ai campi mancanti.

## Perché il nome non basta: usare `set_id`

Monitorare un farmaco solo per nome commerciale o generico non è affidabile, perché più produttori, dosaggi e formulazioni condividono lo stesso nome. LabelWatch filtra per produttore e forma farmaceutica e ancora ogni elemento al `set_id` di openFDA, che resta invariato tra le revisioni dell'etichetta mentre l'`id` del singolo record cambia.

## Conclusione

Sviluppare LabelWatch ha trasformato una sperimentazione con un'API in un'applicazione Python completa basata su ETL in streaming (`ijson`), storage analitico locale (`DuckDB`), confronto testuale (`difflib`), riepiloghi opzionali con LLM locale (`Ollama`) e doppia interfaccia `Typer`/`NiceGUI`.
