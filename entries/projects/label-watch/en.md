---
title: "LabelWatch: Monitoring FDA Drug Label Changes"
type: project
layout: case-study
lang: en
slug: label-watch
permalink: /entries/label-watch/
date: 2026-12-11
year: 2026
image: "/images/projects/label-watch/cover.png"
thumbnail: "/images/projects/label-watch/cover.png"
cover: "/images/projects/label-watch/cover.png"
cover_alt: "LabelWatch NiceGUI web interface showing monitored drug labels"
thumbnail_alt: "LabelWatch NiceGUI web interface preview"
label: "PROJECT"
role: "Creator & Developer"
technologies: [Python, DuckDB, openFDA API, Typer, NiceGUI, ijson, Ollama]
code: "https://github.com/RavinduGoonewardena/label_watch"
demo: ""
paper: ""
excerpt: "A Python application that retrieves, caches, and diffs pharmaceutical drug labeling data from the openFDA API, with both a CLI and a NiceGUI web dashboard."
---

LabelWatch is a Python application for monitoring pharmaceutical drug label changes using publicly available FDA data, allowing users to track specific labels by `set_id` and generate structured Markdown change reports. More information about specific features and demonstration can be found [here](https://www.linkedin.com/posts/ravindu-goonewardena-567a1437a_datascience-dataengineering-python-ugcPost-7537037540848156672-mMVu/)

## Problem

Tracking updates to FDA drug labels (such as `boxed_warning`, `contraindications`, `warnings_and_cautions`, `adverse_reactions`, and `drug_interactions`) across thousands of products is difficult with raw API queries alone. The openFDA API enforces a 1,000-record fetch limit per query, drug names alone are ambiguous across manufacturers and dosage forms, and bulk JSON partitions are too large and inconsistently structured to load naively into memory.

## Approach

LabelWatch combines a local analytical cache with targeted live API polling:

- **Streaming Bulk Ingestion:** `unpacker.py` streams openFDA bulk ZIP partitions directly into CSV using `ijson` without extracting archives to disk, avoiding RAM exhaustion.
- **Local DuckDB Cache & Watchlist:** `database_reader.py` indexes label metadata into `fda.duckdb` for fast search by brand/generic name, manufacturer, and dosage form, anchoring monitored entries on openFDA's stable `set_id`.
- **Snapshot & Diff Engine:** `compare.py` polls the live openFDA Drug Label API for tracked `set_id`s, diffs monitored sections against stored baselines using `difflib`, and generates Markdown comparison reports.
- **Dual Interface & Optional Local AI:** Provides both an interactive terminal CLI (`Typer`, `InquirerPy`, `Questionary`) and a browser-based `NiceGUI` dashboard, plus optional plain-English change summaries via a local `Ollama` instance (`qwen3:0.6b` by default).

## Result

The result is a complete, end-to-end Python application that handles messy, real-world pharmaceutical schemas, supports customizable monitoring profiles alongside the 15-field `default_drug_info` profile, and delivers reproducible Markdown diff reports through both CLI and web workflows.
