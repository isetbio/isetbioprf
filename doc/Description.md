# Project: Biophysical Simulation of BOLD Signals via ISETBio

## Project Overview
This project aims to bridge the gap between microscopic biophysical retinal models and macroscopic fMRI signals. By utilizing the **ISETBio** framework, we will simulate neuronal responses (RGC voltages) to visual stimuli at high temporal resolution ($1\text{ ms}$) and propagate these signals through a model to generate synthetic BOLD responses. This approach will allow us to validate the relationship between population receptive field (pRF) modeling parameters and the underlying neural activity, specifically isolating how retinal/optical variations influence downstream pRF estimates.

## Core Objectives
* **Biophysical Simulation:** Model retinal ganglion cell (RGC) responses to a $300\text{ s}$ visual stimulus using the `isetbio` pipeline.
* **Scale Integration:** Develop a method to bridge high-temporal-resolution neural activity ($1\text{ ms}$) with the lower-temporal-resolution fMRI acquisition ($1\text{ s}$ per volume).
* **Synthetic BOLD Generation:** Produce synthetic BOLD signals from simulated neural activity to assess if they match observed data.
* **Tractability:** Implement efficient data reduction strategies for the $50,000$ RGCs to ensure computational feasibility.


## Key Constraints & Parameters
* **HRF Strategy:** For the initial implementation, we will utilize a canonical Hemodynamic Response Function (HRF) kept constant across subjects. This ensures that any observed differences in pRF parameter estimates are attributable to retinal/optical differences rather than hemodynamic variation.
* **Extreme Eye Variables:** We will define two "extreme" eye models to test signal propagation. The specific physiological variables (e.g., optical PSF, cone density, or specific retinal tiling characteristics) are to be determined.

## Proposed Main Tasks

### 1. Baseline Simulation & Environment Setup
* Configure the `isetbio` pipeline to simulate RGC voltage output over the $300\text{ s}$ stimulus duration at $1\text{ ms}$ resolution.
* Define and simulate two "extreme" eye models to establish a baseline for how optical and retinal differences propagate to neural voltage signals.

### 2. Downsampling & Computational Strategy
* **Task:** Determine the optimal strategy for reducing $50,000$ RGCs to a computationally tractable signal.
* **Approach:** Evaluate spatial pooling techniques, receptive-field-based averaging, or other dimensionality reduction methods to create "representative units" that maintain biological significance without overwhelming memory/compute capacity.

### 3. Temporal Bridging
* Implement a pipeline to integrate millisecond-scale voltage activity into volumes aligned with the fMRI Repetition Time (TR) (e.g., $1\text{ s}$).
* Map integrated neural activity to the downstream hemodynamic model.

### 4. BOLD Modeling & Forward Simulation
* Apply the canonical HRF convolution to the aggregated neural signals to produce synthetic BOLD time series.
* Compare these synthetic time series with standard pRF models currently used in the workflow.

### 5. Validation
* Compare synthetic BOLD signals derived from the biophysical model against real fMRI data collected under identical stimulus conditions.
* Quantify the improvement (if any) in pRF parameter estimates when using biophysically grounded inputs versus traditional stimulus-based modeling.

