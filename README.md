# Speech Perception fMRI Analysis – Soler-Vidal et al. (2022)

## 📖 Project Description
This project uses the dataset [ds004302](https://openneuro.org/datasets/ds004302/versions/1.0.0), from Soler-Vidal et al. (2022), which investigates activation patterns during **speech perception** in healthy participants and individuals with schizophrenia (with and without auditory hallucinations).

The fMRI task follows a **block design** with three main experimental conditions:

- **Word lists** (spoken neutral words)  
- **Sentence lists** (neutral spoken sentences)  
- **Reversed speech** (acoustically reversed sentences)  

A low-level **white noise** condition serves as baseline.  

---

## 🎯 Objectives
The analysis pipeline focuses on:  

### 🔹 Preprocessing
- Import data, inspect metadata, and discard first 10 volumes  
- Coregistration of functional ↔ anatomical images  
- Brain masking (functional & anatomical)  
- Visualization of slices and overlays  
- Temporal filtering (band-pass)  
- Slice timing correction (interleaved acquisition)  
- Spatial smoothing with Gaussian kernel  

### 🔹 Seed Analysis
- Correlation mapping of a seed voxel in the auditory cortex  
- Compare results with Neurosynth meta-analyses  

### 🔹 Statistical Parametric Mapping
- Construct expected BOLD responses via HRF convolution  
- Fit voxel-wise linear models  
- Permutation-based significance testing  
- Multiple comparison corrections (Bonferroni, Benjamini–Hochberg FDR)  
