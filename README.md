<h1 align="center">Setup and fit ICA on epochs</h1>

<p align="center">
  Fits an ICA decomposition to epoched MEG/EEG data with MNE-Python, with optional band-pass filtering before the fit, and outputs the ICA solution, component plots and an HTML QC report.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.761"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.761-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Fits an ICA decomposition to epoched MEG/EEG data with MNE-Python, with optional band-pass filtering before the fit, and outputs the ICA solution, component plots and an HTML QC report.**

Reads the epochs with `mne.read_epochs`, optionally filters them in place with `epochs.filter(l_freq, h_freq)` when `l_freq` or `h_freq` is set (the filtered data is used for the fit but not saved), then fits `mne.preprocessing.ICA` (`fastica`, `infomax` or `picard`). The number of components is `n_components` or, when it is empty, 50 or the rank of the data, whichever is smaller. It saves the ICA object, plots the topographies and the properties of every component, and builds an `mne.Report`. Use it on epoched data before an ICA-apply App to remove artifact components. A `product.json` reports the filter applied, the number of epochs and components, the fraction of variance explained per channel type and an image of the components.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/epochs` |
| **Outputs** | `neuro/meeg/mne/ica` · `generic/image/png` · `report/html` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 8 CPUs · 20 GB memory · 1 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.761](https://doi.org/10.25663/brainlife.app.761) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `epo` | `neuro/meeg/mne/epochs` | yes | Epoched MEG/EEG data (MNE epochs `.fif`) to decompose. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/ica` | The fitted ICA decomposition (`ica.fif`). |
| `out_figs` | `generic/image/png` | Topographies of the components (`components_topo_NN.png`) and a property plot of each component (`component_NN.png`). |
| `out_report` | `report/html` | HTML QC report with the ICA decomposition (`report_ica.html`). |

<details>
<summary><b>Parameters</b> (9)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `n_components` | number | `min(50, data rank)` | Number of principal components (from the pre-whitening PCA step) passed to the ICA algorithm during fitting. When empty, 50 or the rank of the data (`mne.compute_rank(..., rank="info")`, summed over channel types), whichever is smaller. |
| `l_freq` | number | empty | Low cut-off (Hz) for high-pass filtering the epochs before ICA. Empty means no high-pass. The filtered data is not saved; use a filtering App if you need filtered data downstream. |
| `h_freq` | number | empty | High cut-off (Hz) for low-pass filtering the epochs before ICA. Empty means no low-pass. The filtered data is not saved. |
| `method` | string | `required` | ICA algorithm passed to `ICA(method=...)`: `fastica`, `infomax` or `picard`. Use `fit_params` for extended Infomax or Picard. The App has no fallback and fails if it is empty; the brainlife.io form pre-fills `fastica`. |
| `noise_cov` | string | empty | Noise covariance for pre-whitening, passed unchanged to `ICA(noise_cov=...)`. Leave empty: channels are then z-standardized by channel type before the PCA whitening. A text value is not converted to a covariance and makes the fit fail. |
| `random_state` | number | empty | Seed of the NumPy random number generator. When empty, the seed is drawn from the operating system and results differ from run to run; set a value for reproducible fits. The brainlife.io form pre-fills `42`, so runs from the form are reproducible unless you clear it. |
| `max_iter` | string | `auto` | Maximum number of iterations during the fit. `auto` sets 1000 for `fastica` and 500 for `infomax` and `picard`. Only `auto` can be used: the value is passed as a string and MNE rejects any other string (a number such as `500` is not converted to an integer). |
| `allow_ref_meg` | boolean | `false` | Allow ICA on MEG reference channels. |
| `fit_params` | string | empty | Additional parameters for the ICA algorithm, written as a Python dict expression (e.g. `dict(extended=True)`) and evaluated by the App; see FastICA, `picard()` and `infomax()`. If it cannot be parsed, a warning is printed and the parameters are ignored. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

1. Open the App at [doi.org/10.25663/brainlife.app.761](https://doi.org/10.25663/brainlife.app.761).
2. Select the epoched data (`neuro/meeg/mne/epochs`) from your project as the `epo` input.
3. Optionally set `l_freq` / `h_freq` to filter the epochs before fitting, and adjust `n_components`, `method`, `max_iter`, `fit_params` and the other parameters as needed.
4. Press **Execute**.
5. The ICA solution (`ica.fif`) is saved to the project as `neuro/meeg/mne/ica` and the QC report as `report/html`; a component image and the explained-variance summary are shown in the output viewer.

### Locally

You need [Singularity/Apptainer](https://apptainer.org/); the App runs in `brainlifemeeg/mne:1.12.1`.

1. Clone this repository with its `brainlife_utils` submodule:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/ica-fit-epo.git
   cd ica-fit-epo
   ```

2. Create `config.json` with the path to your input and the parameters:

   ```json
   {
       "epo": "/path/to/sub-01_task-example_epo.fif",
       "n_components": "",
       "l_freq": "",
       "h_freq": "",
       "method": "fastica",
       "noise_cov": "",
       "random_state": 42,
       "max_iter": "auto",
       "allow_ref_meg": false,
       "fit_params": ""
   }
   ```

3. Run `./main`. The outputs are written to `out_dir/`, `out_figs/` and `out_report/`, and `product.json` to the working directory.

## Configuration Parameters

| key | type | default | description |
|---|---|---|---|
| `n_components` | number | `min(50, data rank)` | Number of principal components (from the pre-whitening PCA step) passed to the ICA algorithm during fitting. When empty, 50 or the rank of the data (`mne.compute_rank(..., rank="info")`, summed over channel types), whichever is smaller. |
| `l_freq` | number | empty | Low cut-off (Hz) for high-pass filtering the epochs before ICA. Empty means no high-pass. Filtering is applied if `l_freq` or `h_freq` is set; the filtered data itself is not saved. |
| `h_freq` | number | empty | High cut-off (Hz) for low-pass filtering the epochs before ICA. Empty means no low-pass. See `l_freq`. |
| `method` | string | `required` | ICA algorithm passed to `ICA(method=...)`: `fastica`, `infomax` or `picard`. Use `fit_params` for extended Infomax or Picard. The App has no fallback and fails if it is empty; the brainlife.io form pre-fills `fastica`. |
| `noise_cov` | string | empty | Noise covariance for pre-whitening, passed unchanged to `ICA(noise_cov=...)`. Leave empty: channels are then z-standardized by channel type before the PCA whitening. A text value is not converted to a covariance and makes the fit fail. |
| `random_state` | number | empty | Seed of the NumPy random number generator. When empty, the seed is drawn from the operating system and results differ from run to run; set a value for reproducible fits. The brainlife.io form pre-fills `42`, so runs from the form are reproducible unless you clear it. |
| `max_iter` | string | `auto` | Maximum number of iterations during the fit. `auto` sets 1000 for `fastica` and 500 for `infomax` and `picard`. Only `auto` can be used: the value is passed as a string and MNE rejects any other string (a number such as `500` is not converted to an integer). |
| `allow_ref_meg` | boolean | `false` | Allow ICA on MEG reference channels. |
| `fit_params` | string | empty | Additional parameters for the ICA algorithm, written as a Python dict expression (e.g. `dict(extended=True)`) and evaluated by the App; see FastICA, `picard()` and `infomax()`. If it cannot be parsed, a warning is printed and the parameters are ignored. |

## Local Testing

```bash
# Edit config.json to point "epo" at a real epoched .fif file, then:
python main.py
```

## Technical Details

- Uses MNE-Python's `ICA` class for decomposition.
- Channels are pre-whitened before ICA fitting: they are z-standardized by channel type, then whitened with PCA. A noise covariance cannot be supplied through the config (see `noise_cov`).
- Explained variance ratios are computed per channel type for diagnostic purposes.
- Generates an interactive QC report using `mne.Report`.
- Results are compatible with `ICA-apply-epo` for component exclusion.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Setup and fit ICA on epochs. brainlife.io App. [doi:10.25663/brainlife.app.761](https://doi.org/10.25663/brainlife.app.761)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Maximilien Chaumon (https://github.com/dnacombo)
- Saeed Zahran (https://github.com/zahransa)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
