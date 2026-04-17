# Modelling Volatility Dynamics Between Commodity ETFs and Their Net Asset Value

![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white)
![Status](https://img.shields.io/badge/Status-In%20Progress-yellow?style=for-the-badge)
![License](https://img.shields.io/badge/License-Academic-blue?style=for-the-badge)
![University](https://img.shields.io/badge/Universit%C3%A9-Laval-red?style=for-the-badge)
![Chapter](https://img.shields.io/badge/PhD%20Thesis-Chapter%202-purple?style=for-the-badge)

---

## Description

This repository contains the LaTeX source files for **Chapter 2** of my PhD thesis in Finance at Universit&eacute; Laval. The paper examines **volatility transmission** between commodity ETFs and their underlying assets using high-frequency realized variance data across multiple sampling frequencies.

## Authors

| Name | Role | Affiliation |
|------|------|-------------|
| **Simon-Pierre Boucher** | PhD Student | Universit&eacute; Laval |
| **Marie-H&eacute;l&egrave;ne Gagnon** | Professor of Finance | Universit&eacute; Laval |
| **Gabriel J. Power** | Professor of Finance | Universit&eacute; Laval |

## Abstract

We examine volatility transmission between commodity ETFs and their underlying assets using high-frequency realized variance data across multiple sampling frequencies. Analyzing crude oil, gold, silver, and natural gas ETFs with **HAR-X models** and **Bayesian VAR**, we document systematic heterogeneity in volatility spillovers across commodity types and market structures. We find that using high-frequency 1-minute data is essential to document significant transmission of volatility. Precious metals exhibit strong unidirectional transmission from underlying assets to ETFs, while energy commodities show bidirectional transmission with asymmetries. Sampling frequency critically affects transmission measurement, and jumps rather than diffusion drive the main component of volatility transmission.

## ETFs Analyzed

| ETF | Commodity | Type | Underlying |
|-----|-----------|------|------------|
| **GLD** | Gold | Physically-backed | LBMA Gold Price |
| **SLV** | Silver | Physically-backed | LBMA Silver Price |
| **USO** | Crude Oil | Futures-based | WTI Futures (CME) |
| **UNG** | Natural Gas | Futures-based | Henry Hub Futures (CME) |

## Methodology

- **HAR (Heterogeneous Autoregressive) Models** - Captures long-memory characteristics of realized volatility across daily, weekly, and monthly horizons
- **HAR-X Extensions** - Incorporates cross-market spillover effects
- **Bayesian VAR (BVAR)** - Minnesota prior shrinkage for flexible time-varying interdependencies
- **Realized Variance Decomposition** - Jump vs. continuous components using Barndorff-Nielsen & Shephard bipower variation
- **Sampling Frequencies** - 1-minute, 5-minute, and 30-minute intervals

## Repository Structure

```
.
├── chapitre2.tex          # Main LaTeX document
├── master.bib             # Bibliography (BibTeX)
├── sections/
│   ├── 01_introduction.tex
│   ├── 03_data.tex
│   ├── 04_methods.tex
│   ├── 05_results.tex
│   └── 06_conclusion.tex
├── figures/
│   ├── figures.tex
│   ├── fig1_direction_transmission.pdf
│   ├── fig2_jump_vs_continuous.pdf
│   ├── fig3_frequency_effect.pdf
│   ├── fig4_asymmetry_heatmap.pdf
│   ├── *_rv.pdf            # Realized variance plots
│   └── *_irf.pdf           # Impulse response functions
├── tables/
│   └── tables.tex
└── archive/
```

## Keywords

`ETF volatility transmission` `commodity markets` `realized variance` `HAR models` `market microstructure` `high-frequency data` `Bayesian VAR`

## JEL Classification

**G12** - Asset Pricing | **G13** - Contingent Pricing | **G14** - Information and Market Efficiency | **C32** - Time-Series Models

## Sample Period

**January 2010 - January 2023** (13 years)

Data source: Bloomberg Terminal (tick-by-tick), CME, LBMA

## Compilation

```bash
pdflatex chapitre2.tex
bibtex chapitre2
pdflatex chapitre2.tex
pdflatex chapitre2.tex
```

## Contact

**Simon-Pierre Boucher**
PhD Student in Finance, Universit&eacute; Laval
Quebec City, QC, Canada
