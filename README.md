# ICESat2_Forest_PAI

This repository is the standalone processing code that generates the **Global Forest Plant Area Index (PAI) Dataset Derived from ICESat-2 Photon-Counting LiDAR** (Hu et al., 2026). Inputs are paired ATL03/ATL08 HDF5 granules and a MODIS IGBP landcover GeoTIFF.

If you use this code or the resulting dataset, please cite it as described in [How to Cite](#how-to-cite).

## How to Cite

If you use this dataset, please cite it as follows:

> HU, R., Cai, S., Guo, D., Chen, Y., Xing, Y., Song, X., Yan, G., & Wang, Y. (2026). *Global Forest Plant Area Index (PAI) Dataset Derived from ICESat-2 Photon-Counting LiDAR* (Version 1.0) [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.24678942

**BibTeX:**

```bibtex
@misc{hu2026global,
  author       = {HU, Ronghai and Cai, Shiyu and Guo, Da and Chen, Yuan and Xing, Yuzhen and Song, Xiaoning and Yan, Guangjian and Wang, Yanfen},
  title        = {Global Forest Plant Area Index (PAI) Dataset Derived from ICESat-2 Photon-Counting LiDAR},
  year         = {2026},
  version      = {1.0},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.24678942},
  url          = {https://doi.org/10.5281/zenodo.24678942},
  note         = {Dataset}
}
```

## Build

Requires Rust 1.89+ and access to Cargo dependencies on the first build. Python 3.9+ is needed for the workflow script; no Python packages are required. Native GDAL and HDF5 installations are not required.

```console
cargo build --release --locked
```

The commands below work on Linux and Windows and use paths relative to the current working directory. Run them from the project root. Use `python3` instead of `python` if that is the Python 3 command on your system. Native executables must be built for the target operating system; the Windows ZIP cannot run on Linux.

## Offline quick start

Small real-data ATL03/ATL08 and landcover fixtures are bundled under `tests/data` (about 157 KB total). Default input paths point to these files. Run from the project root:

```console
cargo run --release --locked --bin ICESat2_Forest_PAI
python workflow.py
python tests/run_smoke.py
```

The first command writes `tests/output/PAI.h5`; the second runs batch processing on the fixtures. The smoke test uses temporary output and can be repeated without overwriting products. No download or token is needed. See `tests/README.md` for provenance and expected values. These are small cropped fixtures, not complete NASA granules or a global landcover raster.

## Compute one pair

Use original product filenames for granules from the same observation and release. Replace the placeholder input filenames below with your actual filenames. `cargo run` selects the platform-specific executable automatically.

```console
cargo run --release --locked --bin ICESat2_Forest_PAI -- --atl03 data/ATL03_original.h5 --atl08 data/ATL08_original.h5 --landcover data/landcover.tif --output output/PAI.h5
```

The output path names the single final product. Existing outputs are rejected. Temporary matched data and intermediate products are automatically removed.

## Download and batch processing

Set the `EARTHDATA_TOKEN` environment variable to your own Earthdata token using your operating system or terminal settings before downloading. No credentials are bundled.

```console
python workflow.py download --start 2020-01-01T00:00:00Z --end 2020-01-02T00:00:00Z --bbox "100,20,101,21"
python workflow.py run --start 2020-01-01T00:00:00Z --end 2020-01-02T00:00:00Z --bbox "100,20,101,21" --landcover data/landcover.tif
python workflow.py batch --directory downloads --landcover data/landcover.tif
python workflow.py download --all
```

Downloads default to the current working directory. Omitted spatial bounds mean global coverage. Omitted time bounds cover mission start through command execution time. Time-only and spatial-only filters are supported. `--all` covers all times and locations for the selected release, default 007; use `--release` to override it. Global downloads can be very large.

Spatial search selects intersecting granules without clipping photons. Use landcover with the appropriate coverage and acquisition year.

Batch processing recursively pairs matching acquisition times, orbit identifiers, and releases, selecting the latest local revision per product. Missing pairs are reported. Existing products are skipped. Failures or no available pairs produce a nonzero exit status. Final products are saved under `products/` unless `--output-directory` is specified.

## Configuration

`config/config.yaml` contains logging, download concurrency/retries/resume, matching read windows, and landcover/QA filters. `resource/download/sources.xml` defines data sources, releases, and the credential environment variable; the token is empty.

The workflow loads the bundled YAML regardless of the working directory. Use `--config` for another file. The single-pair executable also accepts `--config`; otherwise it searches `config/config.yaml` in the current working directory. The default landcover path is `tests/data/landcover.tif`. The command-line landcover path overrides configuration. G(0) remains fixed at 0.5. Download location is controlled by `--directory`.

## Validation and publication

Release packaging, NASA download, automatic pairing, and final-product generation have been tested on one real ATL03/ATL08 pair (2020-01-01). The product contains 269 rows across six beams and is consistent with the local-input run, dataset by dataset. Broader scientific validation remains pending. Add the paper citation and author information before publication. Do not commit credentials or downloaded datasets.

## License

ICESat2_Forest_PAI is free software licensed under the **GNU General Public License, version 3 or any later version** (`GPL-3.0-or-later`). See [LICENSE](LICENSE) for the complete license text and [NOTICE](NOTICE) for third-party attribution.

You may use, study, modify, and redistribute the software, including for commercial purposes, subject to the GPL terms. When distributing covered software or modified versions, retain the required notices, license the covered work under the applicable GPL terms, and provide the corresponding source as required by the license. The software is provided without warranty.

The `xt-laipath` numerical implementation includes algorithms derived from GNU GSL. Its original copyright notices and license are retained in [crates/xt-laipath/GSL-COPYRIGHTS.txt](crates/xt-laipath/GSL-COPYRIGHTS.txt), [NOTICE](crates/xt-laipath/NOTICE), and [COPYING](crates/xt-laipath/COPYING). Runtime packages include these notices under `licenses/xt-laipath/`. Other dependencies retain their respective licenses.

The software license does not change the terms applicable to NASA ATL03/ATL08 or MODIS landcover data, including the cropped fixtures in `tests/data`. Using this program for research does not, by itself, require the resulting paper to be licensed under the GPL. Scientific citation is encouraged and is not an additional condition of the software license.