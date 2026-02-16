# photoreceptor_fit

> Compound photoreceptor sensitivity fitting -- RMSE and BIC model comparison for spectral opponency models.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#E8F4FD', 'primaryBorderColor': '#7BA7C9', 'primaryTextColor': '#2C3E50', 'secondaryColor': '#FDF2E9', 'secondaryBorderColor': '#D4A574', 'secondaryTextColor': '#2C3E50', 'tertiaryColor': '#EAFAF1', 'tertiaryBorderColor': '#82C9A1', 'tertiaryTextColor': '#2C3E50', 'lineColor': '#5D6D7E', 'textColor': '#2C3E50', 'background': '#FFFFFF', 'mainBkg': '#E8F4FD', 'nodeBorder': '#7BA7C9', 'clusterBkg': '#F8F9FA', 'clusterBorder': '#BDC3C7', 'fontSize': '14px'}}}%%
graph LR
    A[Spectral Data]:::input --> B[Candidate Models]
    B --> C[Fit Optimization]
    C --> D[Model Comparison<br/>RMSE, BIC]
    D --> E[Best Model]:::output

    classDef input fill:#FDF2E9,stroke:#D4A574
    classDef output fill:#EAFAF1,stroke:#82C9A1
```

## Overview

photoreceptor_fit implements compound spectral sensitivity fitting using the Quick pooling model (Quick, 1974) and spectral opponency extensions. Given experimental action spectra (e.g., from pupillometry or melatonin suppression studies), the toolkit fits weighted combinations of photoreceptor templates and evaluates competing models using RMSE, log-likelihood, and Bayesian Information Criterion (BIC).

The tool supports multiple opponency models from the literature, including additive-only models (McDougal and Gamlin, 2010) and opponent models where S-cones and/or M-cones act as inhibitory inputs (Spitschan et al., 2014; Woelders et al., 2018).

## Key Features

- **Quick pooling model** -- weighted combination of photoreceptor sensitivities following McDougal and Gamlin (2010)
- **Spectral opponency** -- inhibitory cone contributions per Spitschan et al. (2014) and Woelders et al. (2018)
- **Model comparison** -- quantitative selection via RMSE, log-likelihood, and BIC
- **Time-course fitting** -- track how photoreceptor contributions evolve over stimulus duration
- **Age-dependent analysis** -- separate fitting for young and older observer groups
- **Dual implementation** -- MATLAB for fitting, R for publication-quality visualization
- **Literature models** -- built-in support for Rea et al. (2005), Takahashi et al. (2011), and melanopic templates

## Quick Start

### MATLAB (fitting)

```matlab
% Run the main fitting script
TRY_melatonin_models
```

### R (visualization)

```r
# Open in RStudio and Run All (Ctrl+Alt+R)
source("R_code/plot_matlab_fitting.R")
```

## Project Structure

```
photoreceptor_fit/
├── quick_pooling/          # Quick pooling model implementation (MATLAB)
├── data/                   # Input spectral sensitivity datasets
├── data_out_from_matlab/   # Fitted parameters exported from MATLAB
├── figures_out/            # Generated figures (fitting results, model comparisons)
├── images_biblio/          # Reference figures from literature
├── TRY_melatonin_models.m  # Main MATLAB entry point
└── visualize_pooling_models.m  # Pooling model visualization
```

## Citation

If you use this software in your research, please cite:

```bibtex
@software{teikari2018photoreceptorfit,
  author = {Teikari, Petteri},
  title  = {{photoreceptor\_fit}: Compound Photoreceptor Sensitivity Fitting},
  year   = {2018},
  url    = {https://github.com/petteriTeikari/photoreceptor_fit}
}
```

### Key References

- McDougal, D.H. and Gamlin, P.D. (2010). The influence of intrinsically photosensitive retinal ganglion cells on the spectral sensitivity and response dynamics of the human pupillary light reflex. *Vision Research*, 50(1), 72-87.
- Spitschan, M. et al. (2014). Human visual cortex responses to rapid cone and melanopsin-directed flicker. *PNAS*, 111(52), 18639-18644.
- Woelders, T. et al. (2018). Melanopsin- and L-cone-induced pupil constriction is inhibited by S- and M-cones in humans. *PNAS*, 115(4), 792-797.

## License

MIT License. See [LICENSE](LICENSE) for details.
