# Forecast data

I used four tables from [Xu et al. (2021), Zenodo version 1](https://doi.org/10.5281/zenodo.4784610), licensed under CC BY 4.0. The [source manifest](source_manifest.json) lists the exact files, URLs, byte counts and checksums.

After installing the [Python dependencies](../requirements.txt), run these commands from the repository root with `curl` available.

```bash
python code/download_data.py
python code/prepare_data.py
```

The downloader verifies the archive checksums and saves approximately 309 MB in `data/raw/`. Preparation reads the 121 predictors in the authors’ original order, checks for duplicate forecasts and produces `data/processed/splits.npz` and the split metadata tables. The raw downloads and generated arrays are excluded from Git.

Training combines global reanalysis and Atlantic operational records. Validation uses Atlantic operational forecasts from 2017–2018. The independent test set contains 1,348 unique forecast times in 2019–2020. See the [split counts](../results/split_summary.csv), [data audit](../results/data_audit.json) and [experiment protocol](../protocol.md).

For a quick check of the fitted networks, follow the [inference instructions](../README.md#inspect-the-trained-models) in a fresh checkout. The model bundle includes the processed data.
