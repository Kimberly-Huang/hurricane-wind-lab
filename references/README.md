# Sources and attribution

Wenwei Xu, Karthik Balaguru, Andrew August, Nicholas Lalo, Nathan Hodas, Mark DeMaria and David Judi (2021). [Deep Learning Experiments for Tropical Cyclone Intensity Forecasts](https://doi.org/10.1175/WAF-D-20-0104.1). *Weather and Forecasting*, 36, 1453–1470.

I based the experiment on [the authors’ source code at commit 73800596](https://github.com/DOE-ICoM/tropicalcyclone_MLP/tree/73800596fc824c6d3f150fc41af0bdb7b9c3a7dc). I kept two unmodified reference files and their [BSD license](upstream_LICENSE).

- [upstream_models.py](upstream_models.py) supplies the original Keras architecture for comparison with [my PyTorch implementation](../code/train_models.py).
- [upstream_utils.py](upstream_utils.py) supplies the ordered list of 121 predictors. The data preparation script reads the literal list without importing or running the upstream code.

The [dataset record](zenodo_record.json) preserves the file names, download URLs, checksums and CC BY 4.0 license for the [Zenodo archive](https://doi.org/10.5281/zenodo.4784610). I used the mixed training design described in the paper. The [protocol](../protocol.md) documents the differences from the published experiment.

The [storm name table](storm_names.json) maps 2019–2020 Atlantic identifiers to names from [NOAA HURDAT2](https://www.nhc.noaa.gov/data/). The browser uses these names only for display.
