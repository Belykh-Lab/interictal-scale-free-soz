## interictal-scale-free-soz

Code for preprocessing, spectral parameterization, statistical analysis, and figure generation for the manuscript:

*Interictal Scale-Free Neural Dynamics Identify Epileptogenic Cortex*

## Overview

This repository contains the code used to compute power spectral densities (PSDs), fit broadband aperiodic spectral models, and perform the patient-level analyses reported in the manuscript. The shared workflow focuses on interictal and ictal intracranial EEG data and includes the preprocessing and analysis steps needed to reproduce the main results.

## Data source

The intracranial EEG data analyzed in this project are publicly available from OpenNeuro as the HUP iEEG Epilepsy Dataset (`ds004100`, version `1.1.3`).

## Repository structure

- `notebooks/` reproducible analysis notebooks
  - `01_psd_and_fooof_broadband_parameter_extraction.ipynb`
  - `02_patient_level_analyses.ipynb`
- `requirements.txt` Python package requirements, including the FOOOF/specparam package and related analysis dependencies

## Notebook description

### 1. PSD and broadband spectral parameter extraction
`01_psd_and_fooof_broadband_parameter_extraction.ipynb`

Computes channel-wise Welch power spectral densities (PSDs) from resampled intracranial EEG recordings and fits broadband spectral models to extract aperiodic parameters, including slope, offset, and exponent.

### 2. Patient-level analyses
`02_patient_level_analyses.ipynb`

Contains the patient-level analyses used for the manuscript figures, including within-patient SOZ vs non-SOZ comparisons and across-patient summary analyses.

## Requirements

The code was written in Python and uses standard scientific Python packages, including:

- `numpy`
- `pandas`
- `scipy`
- `matplotlib`
- `tqdm`
- `specparam`
- `jupyter`

Install dependencies with:

```bash
pip install -r requirements.txt
## Status
This repository is publicly available and accompanies the manuscript published in Communications Medicine.

