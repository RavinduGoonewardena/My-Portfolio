---
title: "Bank Churn Analysis: From Isolated Notebook to Modular ML Project"
type: project
layout: case-study
lang: en
slug: bank-churn-analysis
permalink: /entries/bank-churn-analysis/
date: 2026-12-18
year: 2026
image: "https://t3.ftcdn.net/jpg/08/08/99/46/360_F_808994683_OUZEZt581lOYP0H2zGRXMZKJ5g87jkjx.jpg"
thumbnail: "https://static.vecteezy.com/system/resources/thumbnails/028/114/605/small/realistic-of-calculator-money-and-paper-with-graphic-chart-on-table-ai-generative-free-photo.jpg"
cover: ""
cover_alt: ""
thumbnail_alt: ""
label: "PROJECT"
role: "Creator & Developer"
technologies: [Python, Cookiecutter Data Science, scikit-learn, XGBoost, Keras, TensorFlow, imbalanced-learn, Pandas, Matplotlib, Seaborn, Ruff, pytest]
code: "https://github.com/RavinduGoonewardena/Bank-Churn-Analysis"
demo: ""
paper: ""
excerpt: "A classic bank customer churn prediction project refactored from a single isolated notebook into a structured, modular Python package using Cookiecutter Data Science."
---

Bank Churn Analysis marks the start of my data science journey. On the surface, it is a classic machine learning analysis for predicting bank customer churn, testing multiple models, and deriving business recommendations. The real learning point of the exercise, however, was using **Cookiecutter Data Science (CCDS)** to transform a single, isolated Jupyter notebook into a structured, readable, testable, and reusable Python project.

## Problem

Exploratory data science work often starts in a single monolithic notebook where data loading, cleaning, feature engineering, visualization, and model training are tightly coupled. While convenient for quick experiments, that structure makes it hard to read, reproduce, test, or reuse individual components.

## Approach

I refactored the workflow into a modular `bank_churn_predictions` Python package following the Cookiecutter Data Science template:

- **Sequential, Focused Notebooks:** Split the analysis into five clear stages (`01. preliminary_data_understanding.ipynb` through `05. hyperparameter_tuning_and_model_selection.ipynb`) covering initial data understanding, EDA, preprocessing and feature engineering, modeling, and hyperparameter tuning.
- **Modular Source Code (`bank_churn_predictions/`):** Extracted reusable logic into dedicated modules: `config.py`, `dataset.py`, `preprocessing.py`, `features.py`, `plots.py`, and `modeling/` (`train.py` and `predict.py`).
- **Modeling & Tuning:** Implemented `RandomForestClassifier` (with `class_weight="balanced"`) and `XGBClassifier` pipelines using `RandomizedSearchCV` optimizing for F1 score, alongside dependencies for `imbalanced-learn` and `Keras`/`TensorFlow` experimentation.
- **Project Tooling:** Configured `pyproject.toml` with `flit_core` packaging, `ruff` for linting and import sorting, `pytest` scaffolding in `tests/`, `Makefile` automation, and `uv.lock` for reproducible environments.

## Result

The result is a clean, maintainable machine learning repository that separates exploratory notebooks from production-style Python modules, establishing a solid engineering foundation for future data science projects.
