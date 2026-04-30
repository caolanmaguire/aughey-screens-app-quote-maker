<p align="center">
  <img src="assets/TrialSight.png" alt="TrialSight Logo" width="400"/>
</p>

<h1 align="center">TrialSight</h1>

<p align="center">
  <em>AI-Driven Clinical Trial Decision-Support & Risk-Mitigation Platform</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.10+-blue?style=flat-square&logo=python"/>
  <img src="https://img.shields.io/badge/jupyter-notebook-orange?style=flat-square&logo=jupyter"/>
  <img src="https://img.shields.io/badge/data-ClinicalTrials.gov-green?style=flat-square"/>
  <img src="https://img.shields.io/badge/status-in%20development-yellow?style=flat-square"/>
  <img src="https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square"/>
</p>

---

## What is TrialSight?

80–90% of drugs fail in clinical development. Many of these failures are preventable — 
caused by design flaws that could have been identified before a trial began.

TrialSight is an AI-powered platform that allows researchers to input their planned 
trial parameters and receive a probabilistic risk assessment based on historical trial 
data from ClinicalTrials.gov. The output is a traffic light score — red, amber, or 
green — indicating likelihood of success, alongside a breakdown of which design 
features are driving risk.

---

## Features

- Ingests real AACT / ClinicalTrials.gov data
- Gradient Boosting risk model with cross-validated ROC-AUC scoring
- Traffic light output (Red / Amber / Green) with feature-level risk breakdown
- Works on any trial type — oncology, neurology, cardiovascular, metabolic
- Plug-and-play: swap in your own trial parameters in one cell

---

## Setup

### Requirements

- Python 3.10+
- Jupyter Notebook or JupyterLab

### Install dependencies

```bash
