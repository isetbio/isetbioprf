# Project Specification: Biophysical Simulation of BOLD Signals via ISETBio

## 1. Project Overview
This project establishes a computational bridge between microscopic biophysical retinal processing and macroscopic fMRI BOLD (Blood-Oxygen-Level Dependent) signals. By leveraging the **ISETBio** (Image Systems Engineering Toolbox for Biology) framework, we simulate individual retinal ganglion cell (RGC) responses to visual stimuli at a high temporal resolution ($1\text{ ms}$). These multi-dimensional biological signals are then downsampled, temporally integrated, and convolved with a Hemodynamic Response Function (HRF) to yield synthetic BOLD data. 

The ultimate goal is to process this synthetic data through a standard population receptive field (pRF) modeling workflow. By doing so, we can isolate exactly how individual structural and optical variations in the eye propagate forward to alter downstream macro-scale retinotopic maps in early visual cortex ($V_1, V_2, V_3$).

```
   [ 300s Visual Stimulus ]
        |
        | (1 ms frames / 30Hz or 60Hz inputs)
        v
+-------------------------------------------------------------+
| 1. EYE MODULE (Optics & Retinal Mosaic)                     |
|                                                             |
|   [ Extreme Eye 1 ]              [ Extreme Eye 2 ]          |
|    (To Be Decided)                (To Be Decided)           |
|         |                              |                    |
|         v                              v                    |
|   Voltage Response (V1)          Voltage Response (V7)      |
|                                                             |
|   * Scale: ~50,000 Retinal Ganglion Cells (RGCs)            |
|   * Temporal Resolution: 1 ms                               |
+-------------------------------------------------------------+
        |
        | [ TASK 2: DATA REDUCTION & DOWN-SAMPLING ]
        | (Spatial pooling / RF aggregation into "Representative Units")
        v
+-------------------------------------------------------------+
| 2. TEMPORAL BRIDGING & HEMODYNAMIC CONVOLUTION              |
|                                                             |
|   Integrated Neural Signal (0.5s - 1s bins)                 |
|         |                                                   |
|         v (Convolve with Canonical HRF)                     |
|   Synthetic BOLD Response (1s TR per Volume)                 |
+-------------------------------------------------------------+
        |
        | (Forward Projection)
        v
+-------------------------------------------------------------+
| 3. CORTICAL MAPPING (pRF Estimation)                        |
|                                                             |
|   [ Simulated BOLD ] ----> [ Compare & Fit ] <---- [ Real fMRI BOLD ]
|                                    |
|                                    v
|                     Retinotopic Map Parameter Estimates
|                            (V1, V2, V3...)
+-------------------------------------------------------------+
```

---

## 2. Core Objectives
* **Biophysical Simulation:** Model detailed RGC voltage outputs over a complete $300\text{ s}$ stimulus presentation using the `isetbio` pipeline.
* **Scale Integration:** Bridge the immense multi-scale gap between millisecond-level neural dynamics ($1\text{ ms}$) and volume-level fMRI acquisition ($1\text{ s}$ TR).
* **Synthetic BOLD Generation:** Establish a forward-modeling pipeline utilizing a unified HRF model to map neural energy to hemodynamic signals.
* **Tractability Optimization:** Mitigate the computational footprint of managing continuous micro-scale metrics for approximately $50,000$ RGC cells simultaneously.

---

## 3. Key Pipeline Parameters & Strategy Constraints

### 3.1 HRF Implementation Strategy
To isolate the direct impact of eye anatomy and optical quality on pRF estimations, we will keep the Hemodynamic Response Function **constant across all virtual subjects**. 
* **Model Type:** Canonical HRF (e.g., double-gamma function).
* **Constraint:** No cross-subject HRF fitting will occur in the initial pipeline version. 
* **Rationale:** By locking down the vascular parameters, any variance or systematic warp observed in the final retinotopic parameter estimates can be purely attributed to the upstream optical/retinal modifications.

### 3.2 "Extreme Eyes" Feature Space
The pipeline will benchmark two diametrically opposed structural eye profiles to evaluate maximum signal divergence. The exact physical components to vary are explicitly separated as open design options for the next iteration:
* **Option A:** Variations in Optical Quality / Point Spread Function (PSF) (e.g., perfect diffraction-limited optics vs. highly aberrant corneal geometries).
* **Option B:** Variations in Retinal Mosaic Tiling (e.g., high-density foveal packing vs. structural receptor dropouts/low-density variations).
* **Option C:** Variations in Macular Pigment or Photoreceptor efficiency.

### 3.3 The Computational Scaling Problem
An `isetbio` grid containing $\sim 50,000$ RGCs generating continuous floating-point voltage signals at $1000\text{ Hz}$ across a $300\text{ s}$ window yields a data matrix of size:
$$\text{Total Samples} = 50,000 \times (300 \times 1,000) = 1.5 \times 10^{10} \text{ points per condition}$$
Running this raw matrix directly into cortical models is computationally intractable. A core mandate of this project is designing an automated compression layer to compress this spatial matrix before hemodynamic convolution.

---

## 4. Proposed Main Tasks

### Task 1: Environment Setup & Baseline Simulation
* Configure the `isetbio` modeling framework to read standard visual stimulus protocols ($30 	ext{ Hz} / 60 	ext{ Hz}$ frame rates).
* Simulate full $300\text{ s}$ voltage traces at a native $1\text{ ms}$ step size for two test cases.
* Establish baseline storage protocols and verification checks for raw `.mat` or HDF5 output streams.

### Task 2: Data Downsampling Strategy (Decision Required)
* **Goal:** Research and implement a spatial reduction method to collapse the $50,000$ high-dimensional RGC channels into manageable channels.
* **Proposed Candidates:**
  1. *Spatial Pooling:* Average RGC outputs using Gaussian pooling kernels matched to typical downstream visual cortical receptive fields.
  2. *Retinal Tiling / ROI Masking:* Restrict initial analysis to localized foveal/parafoveal patches rather than the entire simulated surface.
  3. *Dimensionality Reduction:* Apply Principal Component Analysis (PCA) or tensor decomposition along the spatial axes.

### Task 3: Temporal Bridging & Integration
* Construct an integration window algorithm to accumulate or average continuous millisecond voltage outputs into discretized temporal bins aligned with fMRI collection intervals (e.g., $500\text{ ms}$ or $1000\text{ ms}$ bins).
* Ensure temporal interpolation is locked perfectly to visual stimulus frame changes to avoid phase shifting.

### Task 4: Forward BOLD Convolution & pRF Fitting
* Pipeline the downsampled integrated signals directly through the uniform canonical HRF convolution matrix.
* Format the resulting synthetic BOLD time series to exactly match the input structure required by standard stimulus-driven pRF estimation tools.
* Extract retinotopic maps ($X, Y$ positions, and $\sigma$ receptive field sizes) for visual regions $V_1, V_2,$ and $V_3$.

### Task 5: Empirical Validation
* Compare synthetic BOLD curves alongside real-world fMRI time series data collected from human participants viewing identical stimulus patterns.
* Quantify the mathematical errors introduced by conventional stimulus-only pRF methods compared to this biophysically grounded pipeline.
