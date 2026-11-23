# pyKES O2/H2 App

This repository packages the Streamlit workflow used for simultaneous O2/H2 analysis in photocatalytic water-splitting experiments. It is built on top of `pyKES` and focuses on ingesting experiment metadata plus raw sensor files, processing the time series, and visualizing the resulting dataset.

## What It Does

The app provides three main steps:

1. Upload experiment metadata and raw measurement files.
2. Inspect time-series plots for raw, smoothed, and rate-derived signals.
3. Review analysis results such as extracted maximum rates.

Supported uploads include O2 and H2 data for liquid-phase and O2 data for gas-phase measurements. Raw files are expected as CSV or TXT inputs, and the app uses the experiment metadata table to map each file to the correct processing function. H2 and O2 data recorded in the same experiment can be processed together from one metadata row (measured analyte `H2+O2`) via the H2 + O2 uploader.

## Requirements

- Python 3.9 or newer
- `pyKES>=0.2.4`
- `numpy>=1.24.4`
- `pandas>=2.0.3`
- `scipy>=1.10.1`

## Install

From the repository root:

```bash
pip install -e .
```

If you are using an existing environment that already contains the dependencies, make sure `pyKES` is available before launching the app.

## Run Locally

The Streamlit entrypoint is [`src/pykes_o2_h2_app/streamlit_app/Home.py`](src/pykes_o2_h2_app/streamlit_app/Home.py).

```bash
streamlit run src/pykes_o2_h2_app/streamlit_app/Home.py
```

The app configuration lives in [`src/pykes_o2_h2_app/config.py`](src/pykes_o2_h2_app/config.py). It wires together the metadata lookup, raw file readers, and processing functions used by the upload page.

## Static Deploy

The repository also includes a static deploy setup in [`deploy/`](deploy/). To rebuild the browser bundle and serve it locally:

```bash
python deploy/build.py
cd deploy
python -m http.server 8000
```

Then open `http://localhost:8000` in a browser.

## Versioning

pyKES version

* Raising floor for pyKES dependency in [`pyproject.toml`](pyproject.toml), then
```bash
uv lock --refresh
uv sync
```

App version

* Updating version in [`pyproject.toml`](pyproject.toml)
```bash
git tag v0.1.1
git push origin v0.1.1
```
* Creating release from tag in GitHub


## Repository Layout

- [`src/pykes_o2_h2_app/data_parsing/`](src/pykes_o2_h2_app/data_parsing/) contains the raw readers and signal-processing helpers.
- [`src/pykes_o2_h2_app/streamlit_app/`](src/pykes_o2_h2_app/streamlit_app/) contains the Streamlit entrypoint and pages.
- [`src/tests/`](src/tests/) contains tests on synthetic data (run with `pytest`).
- [`data/`](data/) stores example measurement files used for local development and testing.
- [`deploy/`](deploy/) contains the static browser bundle entrypoint and build script.

## Processing Overview

The processing pipeline applies experiment-specific offset correction, Savitzky-Golay smoothing, polynomial fitting, and derivative-based rate extraction. O2 gas-phase rates are additionally normalized by catalyst mass to report rates in mmol g^-1 h^-1. Before the rate extraction, a linear leakage baseline is subtracted. It is fitted to the dark period before irradiation, or to a window the operator sets per sensor in the overview sheet, and can be switched off per sensor (see [`docs/baseline_correction.md`](docs/baseline_correction.md)).

## Contributing

Contributions are welcome. Please open a pull request if you want to propose a change.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
