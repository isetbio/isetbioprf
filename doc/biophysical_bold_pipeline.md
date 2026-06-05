# Project Specification: Biophysical Simulation of BOLD Signals via ISETBio

## 1. Project Overview
This project establishes a computational bridge between microscopic biophysical retinal processing and macroscopic fMRI BOLD (Blood-Oxygen-Level Dependent) signals. By leveraging the **ISETBio** (Image Systems Engineering Toolbox for Biology) framework, we simulate individual retinal ganglion cell (RGC) responses to visual stimuli at a high temporal resolution ($1\text{ ms}$). These multi-dimensional biological signals are then downsampled, temporally integrated, and convolved with a Hemodynamic Response Function (HRF) to yield synthetic BOLD data. 

The ultimate goal is to process this synthetic data through a standard population receptive field (pRF) modeling workflow. By doing so, we can isolate exactly how individual structural and optical variations in the eye propagate forward to alter downstream macro-scale retinotopic maps in early visual cortex ($V_1, V_2, V_3$).

![Biophysical BOLD Pipeline Flowchart](images/pipeline_flowchart.svg)

---

## 2. Core Objectives
* **Biophysical Simulation:** Model detailed RGC voltage outputs over a complete $300\text{ s}$ stimulus presentation using the `isetbio` pipeline.
* **Scale Integration:** Develop a method to bridge the immense multi-scale gap between millisecond-level neural dynamics ($1\text{ ms}$) and volume-level fMRI acquisition ($1\text{ s}$ TR).
* **Synthetic BOLD Generation:** Produce synthetic BOLD signals from simulated neural activity to assess if they match observed data and establish a forward-modeling pipeline.
* **Tractability Optimization:** Implement efficient data reduction strategies for the approximately $50,000$ RGCs to ensure computational feasibility.

---

## 3. Key Pipeline Parameters & Strategy Constraints

### 3.1 Photocurrent Strategy
The current calculation is slow and depends on Fred Rieke's complex model, which involves nonlinearities. Speeding this up is a priority. We aim to simulate the photocurrent model to produce a large number of examples, then train a Multilayer Perceptron (MLP) to closely approximate the current without the complex computational overhead.

### 3.2 HRF Implementation Strategy
To isolate the direct impact of eye anatomy and optical quality on pRF estimations, we will keep the Hemodynamic Response Function **constant across all virtual subjects**. 
* **Model Type:** Canonical HRF (e.g., double-gamma function).
* **Constraint:** No cross-subject HRF fitting will occur in the initial pipeline version. 
* **Rationale:** By locking down the vascular parameters, any variance or systematic warp observed in the final retinotopic parameter estimates can be purely attributed to the upstream optical/retinal modifications.

### 3.3 "Extreme Eyes" & Frontend Variables
The pipeline will benchmark two diametrically opposed structural eye profiles to evaluate maximum signal divergence. We will define a range of frontend models to test the impact of physiological parameters using **adaptive optics** estimates.
* **Data Sources:** Existing datasets from Thibos and Pablo Artal on optics.
* **Simulation Capabilities:** Technology for varying cone mosaic properties (e.g., density, dichromats).
* **Open Design Options:**
    * **Option A:** Variations in Optical Quality / Point Spread Function (PSF).
    * **Option B:** Variations in Retinal Mosaic Tiling (e.g., high-density foveal packing vs. structural receptor dropouts).
    * **Option C:** Variations in Macular Pigment or Photoreceptor efficiency.

### 3.4 The Computational Scaling Problem
An `isetbio` grid containing $\sim 50,000$ RGCs generating continuous floating-point voltage signals at $1000\text{ Hz}$ across a $300\text{ s}$ window yields a data matrix of size:
$$\text{Total Samples} = 50,000 \times (300 \times 1,000) = 1.5 \times 10^{10} \text{ points per condition}$$
Running this raw matrix directly into cortical models is computationally intractable. A core mandate is designing an automated compression layer to reduce this spatial matrix before hemodynamic convolution.

---

## 4. Proposed Main Tasks

### Task 1: Environment Setup & Baseline Simulation
* **Stimulus Generation:** Configure the framework to produce visual stimuli on the monitor (e.g., using `oi` sequences).
* **Photoreceptor Currents:** Efficiently calculate photocurrents from the cones (potentially using the MLP approximation mentioned in Section 3.1).
* **RGC Voltage Output:** Use Nicolas Cottaris' methods to simulate ON/OFF parvocellular RGC voltage output over the $300\text{ s}$ duration at $1\text{ ms}$ resolution.
* **Baseline Verification:** Establish storage protocols for raw `.mat` or HDF5 output streams and verify two "extreme" eye models.

### Task 2: Data Downsampling Strategy (Decision Required)
* **Goal:** Research and implement a spatial reduction method to collapse the $50,000$ high-dimensional RGC channels into manageable "representative units."
* **Proposed Candidates:**
  1. *Spatial Pooling:* Average RGC outputs using Gaussian pooling kernels matched to typical downstream visual cortical receptive fields.
  2. *Retinal Tiling / ROI Masking:* Restrict initial analysis to localized foveal/parafoveal patches.
  3. *Dimensionality Reduction:* Apply Principal Component Analysis (PCA) or tensor decomposition along the spatial axes.

### Task 3: Temporal Bridging & Integration
* Construct an integration window algorithm to accumulate or average continuous millisecond voltage outputs into discretized temporal bins aligned with fMRI collection intervals (e.g., $1\text{ s}$ TR).
* Ensure temporal interpolation is locked perfectly to visual stimulus frame changes to avoid phase shifting.

### Task 4: Forward BOLD Convolution & pRF Fitting
* Pipeline the downsampled integrated signals directly through the uniform canonical HRF convolution matrix.
* Format the resulting synthetic BOLD time series to exactly match the input structure required by standard stimulus-driven pRF estimation tools.
* Extract retinotopic maps ($X, Y$ positions, and $\sigma$ receptive field sizes) for visual regions $V_1, V_2,$ and $V_3$.

### Task 5: Empirical Validation
* Compare synthetic BOLD curves alongside real-world fMRI time series data collected from human participants viewing identical stimulus patterns.
* Quantify the mathematical errors or improvements introduced by using biophysically grounded inputs compared to traditional stimulus-only pRF methods.
