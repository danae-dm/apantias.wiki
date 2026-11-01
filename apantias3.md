# APANTIAS 3

> Version 3 is a major rework. The pipeline is now built on **Dask** and **Zarr**, so intermediate and final results are stored on disk and processed in parallel instead of kept in memory. This page describes the current design as of the v3 beta series.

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

## High-level workflow

1. **Prepare an HDF5 input file** with the raw 4-D detector data.
   - The detector is planned to output HDF5 directly in the future.
   - Until then, legacy `.bin` files can be converted with `apantias.io.bin_to_h5`, but this conversion will be phased out.
2. **Run the standard analysis** (`apantias.standard.StandardAnalysis`).
   - This loads the HDF5 file, converts it to Zarr, and executes a Dask pipeline.
   - Outputs are saved as Zarr arrays and finally copied into one HDF5 archive.

For most users, step 2 is the everyday operation; step 1 only needs to be rerun when new raw `.bin` files arrive.

## Why Dask and Zarr?

- **Dask** splits the work into chunks that can run in parallel across CPU cores.
- **Zarr** stores arrays in small, compressed chunks on disk, so the analysis does not have to fit into RAM.
- The pipeline is *lazy*: it builds a task graph first and only computes results when needed. Final outputs are written once with `da.store`.
- A local Dask cluster is created automatically; workers are limited to one thread each and get a per-worker memory limit based on the configured total RAM.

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

### Branch-point memory budget

Branch points are intermediate arrays that are reused by several downstream stages. In Dask that means they would otherwise be recomputed once per consumer, so the pipeline materialises them once. By default this is done in worker memory for small arrays and on disk for large arrays.

To avoid many small persisted arrays accumulating and overrunning the workers, the `Pipeline` keeps an in-memory budget:

- Each branch point must still be smaller than 25 % of the configured RAM to be persisted in memory at all.
- The pipeline also tracks the **cumulative** size of all in-memory branch points and refuses to persist another one once the total would exceed 30 % of the configured RAM.
- When the budget is exhausted, the branch point is written to Zarr and downstream stages read it back from disk.

The 30 % figure is cluster-wide (30 % of `runtime.ram_mb`), which is a safe approximation because a persisted Dask array is split across workers. This prevents the "many small branch points" case from pushing workers into heavy spilling or restarts without disabling in-memory persistence entirely.

## Quick start

### 1. Install and import

```bash
pip install apantias
```

```python
from pathlib import Path
from apantias import settings, standard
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

The settings object is a frozen `AppSettings`; all parameters live there and the analysis class owns one copy.

### 3. Edit the YAML

The generated file has three sections. The most important fields for a first run are:

```yaml
runtime:
  cpus: 0                  # 0 = auto-detect
  ram_mb: 0                # 0 = auto-detect
  dask_temp: /scratch-cbe/users/username/dask_temp  # fast, local scratch

frame:
  target_chunk_mb: 100     # chunk size for raw uint16 data

analysis:
  h5_file: data.h5         # input HDF5 file
  zarr_data: data.zarr     # persistent raw-data Zarr store
  zarr_temp: temp.zarr     # temporary intermediate Zarr store
  h5_archive: archive.h5    # final HDF5 archive
  ext_offset: null         # optional external offset map
  frames_range:
    start: 0
    stop: -1               # -1 means "until the end"
    step: 1
  nreps_range:
    start: 0
    stop: -1
    step: 1
  slope_threshold: 3
  second_offset: true
```

- `stop: -1` is resolved to the actual dataset size before the analysis starts.
- `ext_offset` can point to an HDF5 dataset (`offsets.h5/internal/path`) or a Zarr array. If omitted, the analysis computes the offset from the data itself.

### 4. Run the standard analysis

```python
analysis = standard.StandardAnalysis(config)
analysis.run()
```

`run()` performs the following steps:

1. **Preflight checks** — validates the HDF5 file, infers frame dimensions, and checks ranges before starting Dask.
2. **Starts a local Dask cluster** — configured from `runtime.cpus` and `runtime.ram_mb`.
3. **Converts the input to Zarr** and rechunks it.
4. **Executes the analysis pipeline** — offset correction, common-mode correction, slopes, etc.
5. **Writes final outputs** to Zarr.
6. **Archives** the outputs and the settings into the HDF5 archive.
7. **Shuts down the cluster** and cleans temporary Zarr stores.

`StandardAnalysis` also accepts a YAML path or no argument:

```python
standard.StandardAnalysis("default.yaml")
standard.StandardAnalysis()            # uses default.yaml in the working directory
```

### 5. Inspect results

Use standard tools (`h5py`, `zarr`, `dask.array`) to read the archive or Zarr outputs. The final archive contains one HDF5 dataset per output plus a `settings` dataset with the YAML used for the run.

## Module overview

### `settings`

Central typed configuration. Defines `AppSettings` with nested sections:

- `RuntimeSettings` — CPUs, RAM, Dask scratch directory.
- `FrameSettings` — detector layout (`n_frames`, `n_rows`, `n_reps`, `n_cols`) and chunk size. Layout values are inferred from the HDF5 file at runtime.
- `AnalysisSettings` — input/output paths, ranges, thresholds, and optional external offset.

`RangeSpec(start, stop, step)` selects subsets of frames or repetitions. `load_config` validates the YAML, resolves auto-detected resources, and prints a summary.

### `standard`

Entry point for the standard analysis. `StandardAnalysis` wires the pipeline together: it validates settings, starts the Dask cluster, runs `h5_to_zarr`, builds the lazy Dask graph, saves final outputs, archives them, and cleans up. The detailed pipeline logic is documented separately.

### `cluster`

Creates and configures the local Dask cluster:

- One worker per CPU, one thread per worker.
- Sets per-worker memory limits from the configured RAM.
- Forces NumPy/BLAS to single-threaded mode to avoid oversubscription.
- Prints an SSH tunnel command for the Dask dashboard.

The printed SSH command is optional. It creates a tunnel so you can open the Dask dashboard in a local browser, which is useful for spotting bottlenecks or memory issues during a run.

### `preflight_check`

Validates everything before any heavy computation starts:

- Checks that the input HDF5 file exists and contains exactly one 4-D dataset.
- Infers the shape `(n_frames, n_rows, n_reps, n_cols)` from the dataset.
- Validates `frames_range` and `nreps_range` against the dataset dimensions.
- Checks the optional external offset map for correct shape and existence.
- Prints a summary and returns an enriched `AppSettings` with resolved dimensions.

If validation fails, all detected problems are reported at once.

### `archive`

Collects the final Zarr outputs and the settings into a single HDF5 archive file (`h5_archive`):

- Reads already-computed outputs from disk — nothing is recomputed.
- Stores each output as an HDF5 dataset.
- Stores the full settings as a YAML string in the `settings` dataset.
- Overwrites previous datasets on reruns.

`cleanup_temp` removes the temporary Zarr store.

### `get_resources`

Detects available CPUs and memory when `cpus: 0` or `ram_mb: 0` is set in the YAML.

On Linux HPC clusters it checks, in order:

1. SLURM environment variables (`SLURM_CPUS_PER_TASK`, `SLURM_CPUS_ON_NODE`, `SLURM_MEM_PER_NODE`, `SLURM_MEM_PER_CPU`).
2. Container cgroup memory limits.
3. System fallbacks (`psutil`, `os.cpu_count`).

On a plain Linux workstation it falls back to the physical core count and total RAM. It has not been tested on Windows.

### `io` — input/output helpers

- **`io.bin`** — `bin_to_h5`: parses raw `.bin` detector files and writes structured, compressed HDF5. Detects frame boundaries via sentinel values and reshapes the data into `(n_frames, n_rows, n_reps, n_cols)`. This module is transitional; once the sensor outputs HDF5 directly it will no longer be needed.
- **`io.hdf5`** — helpers for reading HDF5 datasets, auto-detecting single datasets, and splitting `file.h5/internal/path` references.
- **`io.zarr`** — `h5_to_zarr`: copies an HDF5 dataset into a chunked, compressed Zarr v3 store, optionally applying `frames_range` and `nreps_range`. Also provides store inspection helpers.
- **`io.paths`** — `AnalysisPaths`: defines all on-disk locations used by the standard analysis (raw data, intermediates, outputs).
- **`io._helpers`** — private helpers for chunk-size calculation, range resolution, and binary frame parsing.

### `compute` — statistical operations on Dask arrays

- **`compute.stats`** — pure Dask functions: median, offset correction, common-mode correction, slope fitting, mean squared deviation, mean signals. They take `da.Array` objects and return `da.Array` objects without writing to disk.
- **`compute.materialize`** — `Materializer`: decides whether an intermediate array should be persisted in distributed memory or spilled to Zarr, based on a fraction of the configured RAM.
- **`compute.reductions`** — `apply_pixelwise`: applies a user function to each pixel's time series independently, producing a 2-D map.

### `transform`

- **`transform.rechunk`** — `rechunk_to_pixels`: reorganizes the frame-chunked Zarr array so that each chunk contains all frames and all repetitions for a single spatial pixel (`chunk_shape = (n_frames, 1, n_reps, 1)`). This makes pixel-wise reductions efficient and conflict-free during parallel writes.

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

`data.zarr` keeps the converted raw data; `temp.zarr` holds intermediates and final outputs. `temp.zarr` is removed after archiving unless something fails before cleanup.

## Notes

- All tunable parameters belong in the settings object. Do not edit the pipeline code to change paths, ranges, or thresholds.
- If a run crashes, check the preflight summary first. It prints the inferred shape and selected ranges before Dask starts.
- For JupyterHub use, point `dask_temp` to fast scratch storage and keep the input/output files there as well.
- APANTIAS has not been tested on Windows. Linux is the supported platform; HPC clusters running SLURM are explicitly handled.
