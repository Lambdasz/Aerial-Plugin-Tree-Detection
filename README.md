# Tree Detection and Counting

An Aerial Analytics Platform plugin that finds tree crowns in RGB drone imagery, filters them by
confidence, maps each tree to WGS84 coordinates, and reports the count and density. The DeepForest
RetinaNet runs inside the Rust binary through ONNX Runtime; Python is needed only to train or export
a model.

- **Plugin ID:** `tree-detection-counting`
- **Version:** 1.3.0
- **Runtime:** Rust binary (`bin/main`), ONNX Runtime

## Install

1. Download `tree-detection-counting-1.3.0-<os>-<arch>.zip` from the
   [release page](https://github.com/Lambdasz/Aerial-Plugin-Tree-Detection/releases/tag/v1.3.0).
2. In the app, open **Plugin Manager**, choose **Install plugin**, and pick the ZIP.
3. Confirm the model download. The app stores `models/deepforest-tree.onnx` under its own data
   folder and passes it to every run as `AAP_PLUGIN_ASSETS_DIR`.

The model is not shipped with the plugin. Without it, or without the `onnx` build feature, the
health check reports *unhealthy*.

## What it does

Parameters: `detector` (`onnx` or `stub`), `confidence_threshold`, `iou_threshold`, `density_unit`,
`model_path` and `gsd_cm`.

Outputs include a PNG overlay with one box per tree, a GeoJSON feature per crown, the tree count,
the density and the mean confidence. A run that cannot use the model still writes `result.yaml`
with `status: failure` and the reason, then exits 1.

Training and model export live in [`training/`](training/README.md).

## Command line

```bash
./bin/main --healthcheck
./bin/main --input payload.yaml --output result.yaml
```

## Build from source

This repository holds the plugin source used for the release. Build it from an
[Aerial Analytics Platform](https://github.com/Lambdasz/Aerial-Analytics-Platform) checkout: the
crate uses the shared `crates/aap-geo` path dependency and the `plugins:build` script, so a clone of
this repository alone cannot build.

```bash
git clone https://github.com/Lambdasz/Aerial-Analytics-Platform.git
cd Aerial-Analytics-Platform
npm run plugins:build
```

## License

GNU General Public License v3.0 or later. See [LICENSE.md](LICENSE.md).
