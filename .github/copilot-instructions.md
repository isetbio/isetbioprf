# Project Guidelines

## Code Style for Inline Suggestions
- Prefer vectorized operations for both MATLAB and Python, considering the large matrix sizes (e.g., $50,000$ spatial channels $\times\ 300,000$ temporal ticks).
- Naming conventions should reflect domain entities: `hrf` (Hemodynamic Response Function), `bold_signal`, `rgc_voltage`, etc.
- In Python scripts, assume numerical computing with NumPy/SciPy/PyTorch and prefer modern data science conventions.

## Architecture
- The frontend simulated the biophysics (retina/RGCs) using ISETBio.
- Outputs are transformed into predicted fMRI BOLD signals and population Receptive Field (pRF) estimates.
- The project bridges MATLAB (for ISETBio) and Python (for ML and further pRF analysis).

## Build and Test
- All Python commands must assume the micromamba environment `votcloc` (e.g., run via `micromamba run -n votcloc ...`).
- Never create or configure new Python environments `venv` or `conda` in this repository.

## Conventions
- See `doc/biophysical_bold_pipeline.md` for data shapes, pipeline staging, and the specific MLP approaches.
- Data exchange between MATLAB and Python happens via `.mat` and `HDF5` files; suggest methods for robust cross-language data handling.
