# Tree Detection & Counting

Tree detection and counting plugin (Module 7) for the Aerial Analytics Platform. It finds individual tree crowns in RGB drone imagery, filters them by confidence, maps each tree to WGS84 coordinates, draws an annotated PNG overlay, and reports tree count and density. The plugin is a Rust binary; DeepForest inference runs through a small Python bridge.

- **Plugin ID:** `tree-detection-counting`
- **Category:** `tree_detection`
- **Runtime:** Rust binary (`bin/main`) with a Python bridge for DeepForest
- **Platform module:** Module 7
- **Inter-module contract:** [CONTRACT.md](CONTRACT.md) (read this if you work on Module 2, 3, 9, 10 or 11)

[![Rust](https://img.shields.io/badge/Rust-2021-8B0000?style=for-the-badge&logo=rust&logoColor=white)](https://rust-lang.org/)
[![DeepForest](https://img.shields.io/badge/DeepForest-RetinaNet-D2691E?style=for-the-badge&logo=pytorch&logoColor=white)](https://deepforest.readthedocs.io/)
[![PyTorch](https://img.shields.io/badge/PyTorch-bridge-8B0000?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Module 7](https://img.shields.io/badge/Module-7-D2691E?style=for-the-badge&logo=leaflet&logoColor=white)](https://github.com/Lambdasz/Aerial-Analytics-Platform)
[![Release](https://img.shields.io/github/v/release/Lambdasz/Aerial-Plugin-Tree-Detection?style=for-the-badge&color=8B0000&label=release)](https://github.com/Lambdasz/Aerial-Plugin-Tree-Detection/releases)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-D2691E?style=for-the-badge&logo=opensourceinitiative&logoColor=white)](LICENSE.md)

## Table of Contents

<!-- prettier-ignore-start -->
<!-- TOC -->
* [Tree Detection & Counting](#tree-detection--counting)
  * [Table of Contents](#table-of-contents)
  * [Overview](#overview)
  * [Project Structure](#project-structure)
  * [Setup](#setup)
  * [Running](#running)
  * [Detectors](#detectors)
  * [Tests](#tests)
  * [Design](#design)
  * [Sibling Plugins](#sibling-plugins)
  * [Copyright & License](#copyright--license)
  * [Contributors](#contributors)
<!-- TOC -->
<!-- prettier-ignore-end -->

## Overview

Rust handles payload parsing, image preprocessing, canopy filtering, deduplication, georeferencing, counting, density, the PNG overlay and the result files. Python runs in one place only, [`bridge/deepforest_bridge.py`](bridge/deepforest_bridge.py), because the DeepForest RetinaNet model exists only for PyTorch. Without the bridge packages the `stub` detector still runs.

## Project Structure

```text
.
├── plugin.yaml                  # Unified contract (metadata, runtime, parameters, inputs, outputs, examples)
├── config.yaml                  # Overlay style (colours in RGB)
├── Cargo.toml
├── src/                         # The plugin (Rust)
│   ├── main.rs                  # CLI: --healthcheck | --input <payload> --output <result>
│   ├── shell.rs                 # Impure shell: files, clock, progress, exit codes
│   ├── bridge.rs                # Runs bridge/deepforest_bridge.py (the only Python call)
│   └── …                        # Pure modules, one per concern (see src/lib.rs)
├── bridge/deepforest_bridge.py  # DeepForest inference, nothing else
├── requirements.txt             # Python packages for the bridge
├── training/                    # Fetch UAV-VisLoc, label, fine-tune DeepForest (Python, offline)
└── tests/                       # Python tests for training/
```

## Setup

Build the binary and copy it to `bin/` (gitignored), where `plugin.yaml` points:

```bash
cargo build --release
mkdir -p bin
cp target/release/main bin/
```

On Windows, copy `target\release\main.exe` to `bin\main.exe`.

For the `deepforest` detector, create the bridge virtual environment at `.venv` in this folder. The binary uses it automatically and otherwise falls back to `python` (Windows) or `python3` on `PATH`:

```bash
py -3.10 -m venv .venv
.venv/Scripts/Activate.ps1        # Windows
source .venv/bin/activate         # Linux / macOS
pip install -r requirements.txt
```

## Running

```bash
# Healthcheck (Module 2 calls this before showing the plugin as active)
./bin/main --healthcheck

# Analysis (YAML payload in -> YAML result + PNG overlay + GeoJSON out)
./bin/main --input <payload.yaml> --output <result.yaml>
```

The healthcheck reports `healthy` when `plugin.yaml` and `config.yaml` are usable, and lists under `python_bridge` which interpreter it found and whether `numpy`, `torch` and `deepforest` are installed (`deepforest_ready`).

A failing run (missing image, broken GeoJSON, DeepForest not installed, and so on) still writes `result.yaml` with `status: failure` and the reason in `error`, then exits with code 1.

## Detectors

| `detector`   | Requires                                                  | When to use                                               |
| :----------- | :-------------------------------------------------------- | :-------------------------------------------------------- |
| `deepforest` | bridge packages (`requirements.txt`); optional `.pt` file | default; pre-trained RGB tree-crown detection (RetinaNet) |
| `stub`       | -                                                         | pipeline checks without the model; reports a `warning`    |

`deepforest` rescales the photo toward the model's 10 cm/px training resolution (from `gsd_m` in the metadata, or the `gsd_cm` parameter), enhances contrast (CLAHE), and runs a four-level scale pyramid with flipped views. Model boxes are mapped back to the photo, checked against the original pixels (rejecting roofs, grass, bare soil and shadows), and deduplicated.

### Bridge Protocol

Rust writes each view as raw RGB8 into a temporary folder, sends the list as JSON on the script's stdin, and reads one JSON line of boxes per view from its stdout. The script's stderr (model logs) passes through. The script is a child of the plugin process, so the Module 2 timeout covers it. The exact format is in the docstring of `bridge/deepforest_bridge.py`.

## Tests

```bash
cargo test                                  # plugin (no Python needed)
python -m unittest discover -s tests -v     # training tools
```

The Rust tests cover all eight features, payload validation, the augmentation plan and box mapping, canopy checks, CLAHE, the overlay, the Module 9 and 10 connectors, and end-to-end CLI runs (stub success, corrupt payload, missing image). Detection is tested with a fake model function, so no Python is needed.

## Design

- **Pure core, impure shell.** Every module except `shell` and `bridge` is pure: values in, values out, no files, no clock. `shell` reads and writes files, emits progress and picks the exit code.
- **The model is a function argument.** `detect_trees` takes `predict` (views in, boxes out); the shell passes the Python bridge, tests pass a closure. No mocks, no globals.
- **Immutable values.** Domain types are plain data; functions return new values. Where a fold accumulates (deduplication) or a renderer paints, it owns the value it changes and returns it.
- **Composition.** Deduplication is two folds; the overlay is a pipeline of canvas steps (`with_aoi` → `tinted` → `with_boxes` → `with_summary`); `analyze` composes Features 2–6 and 8.
- **Time as a parameter.** `analyze` takes the timestamp from the caller, so results are reproducible in tests.
- **Errors as values.** Every failure is a `PluginError` in a `Result`; the shell turns it into a `failure` result file instead of crashing the host.

## Sibling Plugins

- [RGB Vegetation Detection](https://github.com/Lambdasz/Aerial-Plugin-RGB-Vegetation-Detection)
- [RGB Land-Cover Classification](https://github.com/Lambdasz/Aerial-Plugin-RGB-Landcover-Classification)
- [Vegetation Coverage Analytics](https://github.com/Lambdasz/Aerial-Plugin-Vegetation-Coverage-Analytics)
- [Vegetation Condition Analysis](https://github.com/Lambdasz/Aerial-Plugin-Vegetation-Condition-Analysis)
- [Plugin Template](https://github.com/Lambdasz/Aerial-Plugin-Template)

## Copyright & License

Copyright © 2026 Lambdaz.

This plugin is licensed under the GNU General Public License v3.0 or later. See [LICENSE.md](LICENSE.md).

## Contributors

<p>
  <a href="https://github.com/muhammadzaini213" title="muhammadzaini213"><img src="https://avatars.githubusercontent.com/u/163093916?s=64&v=4" width="48" height="48" alt="muhammadzaini213"></a>
</p>

Everyone who contributed to this plugin is listed in its [contributors graph](https://github.com/Lambdasz/Aerial-Plugin-Tree-Detection/graphs/contributors). Platform-wide credits are in the [organization profile](https://github.com/Lambdasz) and the [platform repository](https://github.com/Lambdasz/Aerial-Analytics-Platform/graphs/contributors).
