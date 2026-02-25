---
title: "README"
author: "Beatriz"
date: "2026-02-25"
output: html_document
editor_options: 
  chunk_output_type: console
---
# Gene Co-expression Network Analysis (WGCNA) in Breast Cancer 🧬

## 📌 Project Overview
This repository contains the scripts developed during my Master's project. The main goal is to investigate the molecular complexity of breast cancer through the construction of gene co-expression networks.

## 🔬 Biological Context
Breast cancer is a highly heterogeneous disease. Instead of analyzing genes in isolation, this project uses the **WGCNA** (Weighted Gene Co-expression Network Analysis) method to identify "modules" of genes that work together. These modules help us understand the biological pathways driving different tumor subtypes and their clinical features.

## 📂 Repository Structure
* `_quarto.yml`: Project configuration file.
* `index.qmd`: Home page and study presentation.
* `Rede_beatriz.qmd`: Main script containing the *Soft Threshold* calculation and WGCNA network construction.
* `Gráficos.qmd`: Script for data visualization and results.
* `Ref.qmd`: Bibliographical references.

## 🛠️ Tools & Technologies
* **Language:** R
* **Documentation:** Quarto (Markdown)
* **Main Packages:** `WGCNA`, `tidyverse`