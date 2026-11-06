# APANTIAS 3

> Version 3 is a major rework. The pipeline is now built on **Dask** and **Zarr**, so intermediate and final results are stored on disk and processed in parallel instead of kept in memory.

APANTIAS analyses data from frame-based DEPFET pixel detectors used in the DANAE experiment at HEPHY Vienna. The detector reads out a sensor in rolling-shutter fashion: each frame contains several rows, each row contains many pixels, and for RNDR-DEPFETs each pixel is read out several times (repetitions) to reduce noise by averaging.

The program takes the raw detector output, structures it into a 4-D array, and runs a standard calibration/analysis pipeline that produces maps and statistical summaries.

## What the data looks like

After structuring, data is stored as a 4-D array with shape

```
(n_frames, n_rows, n_reps, n_cols)
```

| Axis | Meaning | Typical size |
|------|---------|--------------|
| 0 | `frame_idx` — one full detector readout | thousands |
| 1 | `row_idx` — one readout line | 64 |
| 2 | `rep_idx` — repetitions per pixel (RNDR) | 200 |
| 3 | `col_idx` — pixels in one readout line | 64 |

Raw values are 16-bit unsigned integers (ADU).

## Modular Architecture

APANTIAS 3 uses a **modular** design where components are composed explicitly:

- **Preflight validation** (`PreflightValidator`) validates configuration and input files before starting any heavy resources.
- **Cluster management** (`runtime.cluster.init()`) starts a Dask cluster explicitly; this is separate from the pipeline.
- **Pipeline execution** (`StandardPipeline`) runs the analysis stages on a provided Dask client.
- Multiple pipelines can share the same validated settings and the same Dask client.

## High-level workflow

1. **Load settings** — `settings.load_config(Path("config.yaml"))`
2. **Validate** — `preflight.PreflightValidator(config).validate()`
3. **Start cluster** — `client, cluster = runtime.cluster.init(dask_temp)`
4. **Run pipeline** — `pipelines.StandardPipeline(config, client).run()`
5. **Cleanup** — `client.close(); cluster.close()`

For most users, step 4 is the everyday operation; steps 1-3 prepare the environment.
The cluster init auto-detects available resources (CPUs, memory) from SLURM, cgroup limits, or the system.

Alternatively, cluster management can be delegated to the pipeline (step 3 skipped):  
`pipelines.StandardPipeline(config).run()` — creates and cleans up a cluster internally.

## Why Dask and Zarr?

- **Dask** splits the work into chunks that can run in parallel across CPU cores.
- **Zarr** stores arrays in small, compressed chunks on disk, so the analysis does not have to fit into RAM.
- The pipeline is *lazy*: it builds a task graph first and only computes results when needed. Final outputs are written once with `da.store`.
- A local Dask cluster is created explicitly via `runtime.cluster.init()`; workers are limited to one thread each and get a per-worker memory limit based on the configured total RAM.

The minimum recommended RAM is **2 GB per physical core**. If memory is tight, lower `frame.target_chunk_mb` in the settings.

During execution Dask may log warnings about worker memory. Small warnings are normal and usually harmless, but if individual chunks are too large the cluster can run out of memory and crash. If that happens, reduce `frame.target_chunk_mb` and rerun.

## Chunking and storage layout

APANTIAS changes the chunk layout of the data several times during a run. Each layout is chosen to make the *next* operation efficient, and the only user-visible knob is `frame.target_chunk_mb` in the settings.

### Raw input: from HDF5 to frame-chunked Zarr

`h5_to_zarr` reads the input HDF5 dataset and writes it to `data.zarr/frame_chunked` as a Zarr v3 array. The chunk size along the frame axis is computed from `frame.target_chunk_bytes` so that each chunk is at most that size:

```
bytes_per_frame = n_rows * n_reps * n_cols * 2   # uint16
chunk_size      = max(1, target_bytes // bytes_per_frame)
```

The outer shard shape is `(chunk_size, n_rows, n_reps, n_cols)`, while the inner chunk shape is `(chunk_size, 1, n_reps, n_cols)`. In other words, a shard covers a contiguous batch of frames, and within a shard the data is split into one chunk per row. This layout is efficient for the initial read from HDF5 (which is naturally frame-sequential) and for frame-wise operations later on.

### Pixel-wise operations: rechunk to single-pixel chunks

`rechunk_to_pixels` reorganises the frame-chunked array into `data.zarr/pixel_chunked` with chunk shape `(n_frames, 1, n_reps, 1)`. Each chunk now contains the full time series for exactly one spatial pixel: all frames, one row, all repetitions, one column.

This layout is essential for pixel-wise statistics (median, per-pixel ranges, etc.) because a worker can compute the result for one pixel by reading a single chunk. It also makes parallel writes conflict-free: every task writes to a disjoint chunk.

### Pipeline intermediates and final outputs

The Dask pipeline declares every output in a `Pipeline` and stores branch-point arrays (such as `offset_corr`, `common_modes`, and `signals`) in `temp.zarr`. These arrays keep the chunk layout that Dask produces naturally, which is usually inherited from the pixel-chunked input or from the operations that produced them.

Final outputs are written to their own Zarr arrays in `temp.zarr` with `da.store` just before archiving.

### Final HDF5 archive

The archive step copies every output from Zarr into a single HDF5 file (`archive.h5`). The chunk layout here is decided automatically by the writer from the same `frame.target_chunk_bytes` threshold:

- If the total size of an output array is below the threshold, it is written as **one contiguous chunk** using `gzip`.
- Otherwise it is **chunked along the first axis** so that each chunk stays below the threshold, using `lzf`.

This removes the old "small vs. large" distinction from the pipeline declaration: the writer simply looks at how big each array is and picks an efficient layout. Tiny summary maps get single-chunk gzip compression; large 4-D corrected-data arrays get frame-oriented lzf chunks that can be streamed from the source Zarr store.

## Quick start

### 1. Install and import

```bash
pip install apantias
```

```python
from pathlib import Path
from apantias import settings, preflight, pipelines, runtime
```

### 2. Create a settings file

The first time you call `load_config` without a file, APANTIAS writes a `default.yaml` with sensible defaults and uses it:

```python
config = settings.load_config(Path("default.yaml"))
```

You can also pass a path directly:

```python
config = settings.load_config(Path("my_config.yaml"))
```

The settings object is a frozen `AppSettings`; all parameters live there and the pipeline owns one copy.

### 3. Edit the YAML

The generated file has three sections. The most important fields for a first run are:

```yaml
runtime:
  dask_temp: /scratch-cbe/users/username/dask_temp  # fast, local scratch
  dask_dashboard: false   # start Dask dashboard (adds startup overhead)
  dask_nanny: true        # use nanny process per worker for auto-restart
  min_worker_memory_mb: 4096  # minimum RAM per worker; workers auto-detected

frame:
  target_chunk_mb: 100     # chunk size for raw uint16 data

analysis:
  h5_file: data.h5         # input HDF5 file
  zarr_temp: temp.zarr     # temporary intermediate Zarr store
  keep_zarr_temp: false    # keep temp.zarr after archiving (useful for debugging)
  h5_archive: archive.h5   # final HDF5 archive
  ext_offset: null         # optional external offset map (zarr or HDF5 path)
  frames_range:
    start: 0
    stop: -1               # -1 means "until the end"
    step: 1
  nreps_range:
    start: 0
    stop: -1
    step: 1
```

- `stop: -1` is resolved to the actual dataset size before the analysis starts.
- `ext_offset` can point to an HDF5 dataset (`offsets.h5/internal/path`) or a Zarr array. If omitted, the analysis computes the offset from the data itself.

### 4. Run the standard analysis

```python
from apantias import preflight, pipelines, runtime

# 1. Load and validate configuration
config = settings.load_config(Path("default.yaml"))
config = preflight.PreflightValidator(config).validate()

# 2. Start Dask cluster (explicit, external to pipeline)
#    Auto-detects CPUs and memory; use min_worker_memory_mb to set a floor.
client, cluster = runtime.cluster.init(config.runtime.dask_temp)

try:
    # 3. Run pipeline (uses the provided client)
    pipeline = pipelines.StandardPipeline(config, client)
    archived = pipeline.run()
    print(f"Archived stages: {archived}")
finally:
    # 4. Cleanup
    client.close()
    cluster.close()
```

Multiple pipelines can share the same validated `config` and the same `client`:

```python
# Run multiple analyses with the same setup
pipeline1 = pipelines.StandardPipeline(config, client)
pipeline1.run()

pipeline2 = pipelines.StandardPipeline(config, client)
pipeline2.run()
```

### 5. Inspect results

Use standard tools (`h5py`, `zarr`, `dask.array`) to read the archive or Zarr outputs. The final archive contains one HDF5 dataset per output plus a `settings` dataset with the YAML used for the run.

## Public modules

### `apantias.settings`

Central typed configuration. Defines `AppSettings` with nested sections:

- `RuntimeSettings` — Dask temp directory, dashboard toggle, nanny toggle, minimum per-worker memory floor. Workers and core count are auto-detected at runtime.
- `FrameSettings` — detector layout (`n_frames`, `n_rows`, `n_reps`, `n_cols`) and chunk size. Layout values are inferred from the HDF5 file at runtime (not stored in YAML).
- `AnalysisSettings` — input/output paths, temp Zarr keep flag, external offset, frame/nreps ranges, and experimental fields (`slope_threshold`, `second_offset`, `raw_sign_flip`).

`RangeSpec(start, stop, step)` selects subsets of frames or repetitions. `load_config` validates the YAML and prints a summary.

### `apantias.preflight`

Validation utilities that run before any heavy computation starts:

- `PreflightValidator` — validates configuration and input HDF5 file, infers frame dimensions, and reports all issues at once.
- `PreflightContext` — shared state across validation checks (errors, dataset shape, etc.).
- `PreflightError` — raised when validation fails.
- Returns an enriched `AppSettings` with resolved dimensions.
- Does **not** start Dask or allocate any heavy resources.

### `apantias.runtime`

Runtime environment helpers:

- `runtime.cluster.init(local_dir)` — starts a local Dask cluster. Resources (CPUs, memory) are auto-detected from SLURM environment, cgroup limits, or the system. Parameters: `min_worker_memory_mb` (floor per worker, default 4096), `dashboard` (default True), `use_nanny` (default True).
- `runtime.get_resources()` — auto-detects available CPUs and memory (respects SLURM `SLURM_CPUS_PER_TASK`, `SLURM_MEM_PER_NODE`, `SLURM_MEM_PER_CPU`, and cgroup limits).

### `apantias.pipelines`

Pipeline execution:

- `StandardPipeline(config, client)` — runs the standard analysis pipeline on a Dask client.
  - `client` is optional; if not provided, a local cluster is created and cleaned up internally.
  - Each pipeline stage declares inputs, computation, and output path.
  - Stages are executed in dependency order and written to Zarr.

### `apantias.storage`

I/O and storage management:

- `storage.zarr` — HDF5-to-Zarr conversion, sharded encoding, store inspection.
- `storage.hdf5` — final archive writer, offset map loaders.
- `storage.paths` — on-disk layout definitions.

### `apantias.processing`

Statistical operations on Dask arrays:

- `processing.stats` — `compute_median`, `compute_offset_corr`, `compute_common_modes`, `compute_slopes`, `compute_msd`, `compute_signals_mean`, `subtract`.
- `processing.reductions` — `apply_pixelwise` for custom per-pixel reductions.
- `processing.rechunk` — `rechunk_to_pixels` for pixel-wise layout.

### `apantias.inspect`

Debugging and inspection helpers:

- `inspect.h5` — `print_h5_contents`, `print_archive_summary`, `print_dataset_info`, `print_dataset_stats`, `read_dataset_slice`.

### `apantias.fitting`

Curve fitting utilities:

- `fitting` — `fit_three_gaussian_mixture`, `fit_to_pixel_params`, `get_fitted_parameters`, `evaluate_pdf`, `log_likelihood`.

## Data flow summary

```
.bin  --bin_to_h5-->  .h5  --h5_to_zarr-->  data.zarr/frame_chunked
                          |
                          v
                  data.zarr/pixel_chunked
                          |
                          v
            Dask pipeline (median, offset, common-mode,
                         signals, slopes, msd, ...)
                          |
                          v
                  temp.zarr/* (final outputs)
                          |
                          v
                    archive.h5
```

`data.zarr` keeps the converted raw data; `temp.zarr` holds intermediates and final outputs. `temp.zarr` is removed after archiving unless configured to keep it.

## Notes

- All tunable parameters belong in the settings object. Do not edit the pipeline code to change paths, ranges, or thresholds.
- If a run crashes, check the preflight summary first. It prints the inferred shape and selected ranges before Dask starts.
- For JupyterHub use, point `dask_temp` to fast scratch storage and keep the input/output files there as well.
- APANTIAS has not been tested on Windows. Linux is the supported platform; HPC clusters running SLURM are explicitly handled.
