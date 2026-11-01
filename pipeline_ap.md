# `apantias` standard analysis pipeline

This document is a comprehensive guide to the `apantias` package, with a focus on the `StandardAnalysis` data pipeline. It assumes you have the code in front of you but no inline comments, so every design choice, invariant, and extension point is written out explicitly.

---

## Quick start

A standard run converts a pre-existing HDF5 file into chunked Zarr stores and then runs a fixed multi-stage analysis that ends in a single HDF5 archive.

### 1. Install and prepare

```bash
# inside a Python 3.12 environment
uv pip install apantias
# or, for development
uv sync
```

### 2. Create a config file

```python
from apantias import settings

config = settings.load_config("default.yaml")   # writes defaults if missing
```

`default.yaml` will contain all tunable parameters. The most important fields are under `analysis`:

```yaml
analysis:
  h5_file: data.h5                 # input raw HDF5 file (must contain one 4D dataset)
  zarr_data: data.zarr             # persistent Zarr store for raw data
  zarr_temp: temp.zarr             # scratch Zarr store for intermediates
  h5_archive: archive.h5           # final HDF5 archive with all outputs
  ext_offset: null                 # optional external offset (zarr or h5/dataset/path)
  nreps_range: {start: 0, stop: -1, step: 1}
  frames_range: {start: 0, stop: -1, step: 1}
  slope_threshold: 3
  second_offset: true
```

### 3. Run the standard analysis

```python
from apantias import standard

analysis = standard.StandardAnalysis("default.yaml")
analysis.run()
```

`StandardAnalysis.run()` performs the following in order:

1. Validates the config and input HDF5 in `PreflightValidator`.
2. Starts a Dask `LocalCluster` with one worker per CPU and a per-worker memory limit.
3. Converts the selected HDF5 frames/repetitions into a frame-chunked Zarr store.
4. Rechunks that store so each chunk holds one spatial pixel.
5. Declares and materializes each analysis stage.
6. Writes all leaf outputs to Zarr in one batched `da.store`.
7. Copies every archived Zarr output into the final HDF5 archive, plus the run settings as a `settings` dataset.

When `run()` returns, both the Dask client and cluster are closed, even if an exception was raised.

---

## How Dask works in the project

The project uses **Dask.distributed** for parallelism, not the single-machine threaded scheduler. The cluster is managed explicitly by `StandardAnalysis`.

### Cluster creation (`apantias.cluster`)

`cluster.init(local_dir, cores, ram_mb)` creates a `LocalCluster`:

- `n_workers=cores` (defaults to detected CPUs).
- `threads_per_worker=1` so each worker is a single process; each worker owns its own memory.
- `memory_limit` is set to `ram_mb * 0.9 / cores`, capped to at least 256 MB. This prevents Dask from seeing the whole node memory on SLURM.
- `env` pins several threading-related environment variables to `1` (`MKL_NUM_THREADS`, `OMP_NUM_THREADS`, etc.), ensuring nested BLAS calls do not create extra threads per worker.
- `local_directory` is the Dask worker spill directory; it should be fast scratch storage.
- The dashboard binds to port `43359` and is proxied through JupyterHub if `JUPYTERHUB_SERVICE_PREFIX` is set.

The function returns `(Client, LocalCluster)`. `StandardAnalysis` stores both and closes both in `run()`.

### Task graph building

All heavy operations are expressed as **lazy Dask arrays** (`da.Array`). The standard pipeline never calls `.compute()` on a large array; instead it uses:

- `Client.persist(arr)` to keep a branch-point array in distributed worker memory.
- `arr.to_zarr(path, overwrite=True)` to materialize to disk.
- `da.store(outputs, targets, lock=False)` to write many final outputs at once.
- `da.from_zarr(path)` to read a materialized array back into the graph.

### Why declaration and materialization are interleaved

`StandardAnalysis._build_pipeline` declares stages one by one. If a stage is consumed by a later stage, it is **materialized immediately** before the next stage is declared.

This is not an implementation detail — it is required for correctness. Dask graphs capture arrays **by value** when a downstream array is built. If you declare `signals` on top of a lazy `offset_corr`, the `signals` graph embeds the full `offset_corr` graph. If you later persist `offset_corr`, the `signals` graph still references the old lazy object. Interleaving `declare` + `materialize` guarantees downstream graphs reference the persisted (memory or Zarr) handle.

The old code had a separate `Pipeline.materialize_branches` step that ran after all declarations; that pattern was removed because it could not rewire already-built graphs.

### Branch points vs. leaf outputs

- **Branch points** (`tags=[BRANCH]` in `Pipeline.declare`) are consumed by later stages. They go through `_persist_or_store` and are replaced in the registry with the materialized handle.
- **Leaf outputs** are archived (`is_archived=True`) but not consumed. They stay lazy until `_save_final_outputs` opens Zarr targets and calls `da.store` on all of them together.

### Memory budgeting

`Pipeline` tracks a `memory_budget_bytes`. The budget is set to 30% of configured RAM in `StandardAnalysis._memory_budget_bytes`. Each in-memory persist calls `record_memory_use(arr.nbytes)`, and `can_persist_in_memory` checks the running total. If an array fits the per-array threshold (25% of RAM) but the budget is exhausted, it is written to Zarr instead.

This prevents the cluster from attempting to persist many large arrays in memory simultaneously.

---

## How data is handled (Zarr, HDF5) and persisted in worker memory

### Data layout

The canonical array shape is:

```text
(n_frames, n_rows, n_reps, n_cols)
```

indexed as `(frame_idx, row_idx, rep_idx, col_idx)`.

- `n_frames`: number of detector frames.
- `n_rows`: readout lines per frame (axis 1).
- `n_reps`: repetitions per readout (RNDR readout).
- `n_cols`: pixels per readout line (axis 3).

Raw data is stored as `uint16`. Analysis outputs are typically `float64`.

### HDF5 input

`StandardAnalysis` expects one input file (`analysis.h5_file`) containing exactly **one 4D dataset**. This is verified by `PreflightValidator.check_single_dataset_and_shape`. The file is read in batches by `io.hdf5._read_h5_batch`, which also applies the user-selected `frames_range` and `nreps_range`.

External offsets may be supplied as:

- A Zarr store path (detected by containing `.zarr`).
- An HDF5 dataset path of the form `/path/to/offsets.h5/group/dataset` (parsed by `io.hdf5.split_h5_dataset_path`).

Allowed offset shapes are `(n_rows, n_cols)` or `(n_rows, n_reps, n_cols)` where `n_reps` is the **selected** number of repetitions.

### Zarr stores

The analysis uses two root stores:

- `zarr_data` (`AnalysisSettings.zarr_data`): stores the raw inputs.
  - `data.zarr/frame_chunked` — frame-chunked raw data.
  - `data.zarr/pixel_chunked` — pixel-chunked raw data.
- `zarr_temp` (`AnalysisSettings.zarr_temp`): stores intermediates and final products.
  - `temp.zarr/<stage_name>` for every declared stage.

These roots are managed by `AnalysisPaths`. Output paths inside `zarr_temp` are owned by the `Pipeline` registry.

### Persistence modes for branch points

`StandardAnalysis._persist_or_store` decides how to keep a branch point available:

1. **In-memory persist**: used when the array is smaller than 25% of configured RAM **and** the pipeline-wide budget still has room. The array is `client.persist(arr)` and **also** written to its Zarr path (because the final HDF5 archive reads from Zarr, not from worker memory).
2. **Zarr materialization**: used when the array is too large or the budget is exhausted. The array is written to Zarr with `arr.to_zarr(path, overwrite=True)` and read back with `da.from_zarr(path)`.

After `_save_final_outputs`, every leaf stage is also back-filled with a `da.from_zarr(path)` handle, so the registry contains only materialized arrays.

### Final HDF5 archive

`io.hdf5.write_analysis_outputs_to_h5` copies each archived Zarr output into `h5_archive`:

- The dataset name equals the stage name.
- Each dataset gets a `description` attribute.
- The full run configuration is embedded as a `settings` dataset containing YAML text.
- Chunking/compression is chosen from `frame.target_chunk_bytes`:
  - Arrays that fit below the threshold are stored as a single chunk with `gzip`.
  - Larger arrays are chunked along the frame axis and stored with `lzf`.

### What stays in worker memory

Only branch-point arrays that pass the size and budget checks are persisted in worker memory. Everything else is streamed from Zarr during computation. Because the analysis graph is built lazily and final outputs are written with `da.store`, worker memory usage is bounded by the largest active chunk plus any persisted branch points.

---

## How the data is chunked

Chunking is the central performance knob. The project uses three different chunk layouts for different access patterns.

### 1. Frame-chunked raw data

Created by `io.zarr.h5_to_zarr`.

```text
outer chunk:  (chunk_size, n_rows, n_reps, n_cols)
inner chunk:  (chunk_size, 1, n_reps, n_cols)   # inside a Zarr v3 sharding codec
```

`chunk_size` is computed by `io._helpers._frame_chunk_size`:

```python
bytes_per_frame = n_rows * n_reps * n_cols * 2          # uint16
chunk_size = max(1, target_chunk_bytes // bytes_per_frame)
if chunk_size >= 10:
    chunk_size = (chunk_size // 10) * 10                 # round down to multiple of 10
```

This layout is optimal for stages that read whole frames (e.g. `offset_corr`, `common_modes`, `signals`). The sharding codec packs many frames into one outer shard while keeping single-column inner chunks for random pixel access.

### 2. Pixel-chunked raw data

Created by `transform.rechunk.rechunk_to_pixels`.

```text
chunk: (n_frames, 1, n_reps, 1)
```

Each chunk contains the full time series for one spatial pixel: all frames and all repetitions of a single `(row, col)` coordinate. This layout is required for `compute.stats.compute_median` (median over frames and reps) and for `compute.reductions.apply_pixelwise`.

The rechunking is done with `dask.delayed` tasks. Each task reads a band of `row_batch` rows from the frame-chunked source and writes each pixel's chunk to the target. Because each write targets exactly one pixel chunk, tasks are conflict-free and can run in parallel.

### 3. Analysis output chunks

- `median`, `msd`, `pixelwise`: shape `(n_cols, n_rows)`; rechunked to a single chunk.
- `offset_corr`, `signals`: same shape as raw data; inherit the frame-chunked layout.
- `common_modes`: shape `(n_frames, n_cols, n_reps)`; inherits frame layout.
- `slopes`, `signals_mean`: shape `(n_frames, n_cols, n_rows)`; inherits frame layout.

The chunk shape of each output is whatever the Dask graph produces. When `_save_final_outputs` writes leaf outputs, it opens Zarr arrays with `chunks=out.chunksize` to match the computed chunking exactly.

### 4. Archive chunks

`io.hdf5._archive_chunk_shape` chooses archive chunks independently of Zarr chunks:

```python
bytes_per_frame = dtype.itemsize * prod(shape[1:])
frame_chunk = max(1, threshold_bytes // bytes_per_frame)
```

If the whole array fits below the threshold, the archive stores it contiguously; otherwise it stores frame-sized chunks. This keeps HDF5 read access efficient for whole-frame operations.

### Tuning chunk size

The user-facing knob is `frame.target_chunk_mb` (default 100 MB). Lower it if workers run out of memory; raise it if you want fewer tasks. The README recommends at least 2 GB RAM per physical core and a 100 MB raw-data chunk size as a reliable default.

---

## Package and module reference

### `apantias` (package root)

`src/apantias/__init__.py`

- Sets up a stdout `StreamHandler` for logging in interactive environments.
- Reads `__version__` from installed package metadata.
- Exposes `cluster`, `inspect`, `settings`, `standard` as submodules.
- Prints a load message only in the main process (avoids spam in Dask worker processes).

### `apantias.settings`

`src/apantias/settings.py`

Central, typed configuration. Everything is a frozen Pydantic model.

Classes:

- `RangeSpec`: start/stop/step range with `resolve_stop(size)`, `indices(size)`, `count(size)`. `stop=-1` means "until end".
- `RuntimeSettings`: `cpus`, `ram_mb`, `dask_temp`.
- `FrameSettings`: `n_frames`, `n_rows`, `n_cols`, `n_reps` (inferred from HDF5, excluded from YAML), plus `target_chunk_mb`. Provides property aliases `rows`, `cols`, `nreps`, `target_chunk_bytes`.
- `AnalysisSettings`: all paths, ranges, thresholds, and flags.
- `AppSettings`: container holding `runtime`, `frame`, `analysis`.

Functions:

- `_dump_config`: writes a YAML file with inline comments taken from Pydantic field descriptions.
- `_validate_complete`: ensures every non-excluded field is present in the loaded YAML.
- `_resolve_auto`: fills `cpus=0` / `ram_mb=0` from `get_resources.get_resources()`.
- `load_config(path)`: writes defaults if the file is missing, otherwise validates and loads.
- `resolve_config(source)`: convenience dispatcher accepting `Path`, `str`, `AppSettings`, or `None`.
- `print_config`: pretty-prints the loaded config.

How to add a setting:

1. Add a field with a default and description to the appropriate settings class.
2. If the field is inferred at runtime, mark it `exclude=True`.
3. If the field belongs to a new logical group, create a new `BaseModel`, add it to `AppSettings`, and update `_dump_config` / `_validate_complete` (they iterate over `AppSettings.model_fields` automatically).

### `apantias.get_resources`

`src/apantias/get_resources.py`

Detects CPUs and memory available to the current process, respecting SLURM and cgroups.

- `_parse_slurm_mem`: parses `SLURM_MEM_PER_NODE` / `SLURM_MEM_PER_CPU` strings with optional `G`/`M`/`K` suffix.
- `_get_cgroup_memory_limit`: reads `/sys/fs/cgroup/memory.max` or the legacy `memory.limit_in_bytes`.
- `get_resources()`: returns `(cpus, memory_mb)`. Priority:
  1. `SLURM_CPUS_PER_TASK` / `SLURM_CPUS_ON_NODE`.
  2. `os.sched_getaffinity(0)`.
  3. `psutil.cpu_count(logical=False)` / `os.cpu_count()`.
  4. Memory: `SLURM_MEM_PER_NODE`, then `SLURM_MEM_PER_CPU * cpus`, then cgroup limit, then `psutil.virtual_memory().total`.

### `apantias.cluster`

`src/apantias/cluster.py`

- `get_node_name()`: returns `SLURMD_NODENAME` or socket hostname; used for dashboard tunnel instructions.
- `init(local_dir, cores, ram_mb)`: creates a `LocalCluster` and `Client`. Sets per-worker memory limit, single-threaded workers, and thread-limiting env vars. Logs dashboard access instructions.

### `apantias.preflight_check`

`src/apantias/preflight_check.py`

Validates configuration and input files before Dask or Zarr resources are allocated. Fails fast with an aggregated list of errors.

Classes:

- `PreflightError`: exception raised on validation failure.
- `PreflightContext`: shared state (`config`, `errors`, `dataset_name`, `dataset_shape`, `dataset_dtype`, `ext_offset_shape`).
- `PreflightValidator`: runs registered checks and returns an enriched `AppSettings`.

Checks:

- `check_h5_file_exists`: file must exist.
- `check_single_dataset_and_shape`: HDF5 must contain exactly one 4D dataset; records shape and dtype.
- `check_ranges_consistency`: `frames_range` and `nreps_range` must be in bounds and select at least one element.
- `check_external_offset`: if `ext_offset` is set, verify it exists and has a compatible shape.

After all checks pass, `_populate_frame_settings` copies the config and fills `frame.n_frames`, `frame.n_rows`, `frame.n_cols`, `frame.n_reps`, plus resolves `stop=-1` in the two ranges. `_print_summary` logs the discovered layout.

How to add a check:

1. Add a method `def check_<name>(self) -> None`.
2. Inspect `self.ctx.config` or `self.ctx.dataset_shape`.
3. On failure call `self.ctx.add_error("reason")`.
4. Append the method to the `checks` list in `validate()`.

### `apantias.standard`

`src/apantias/standard.py`

The main analysis orchestrator.

Class `StandardAnalysis`:

- `__init__(path)`: accepts `Path`, `str`, `AppSettings`, or `None`. Runs preflight, then starts the Dask cluster.
- `run()`: wraps `_run_analysis` and guarantees `client.close()` / `cluster.close()` in a `finally` block.
- `_run_analysis()`: the four-stage pipeline described in Quick Start.
- `_load_inputs()`: returns `(data_f, data_p)`:
  - `data_f`: frame-chunked raw data, rechunked along axis 1 to full `n_cols`.
  - `data_p`: pixel-chunked raw data as-is.
- `_load_offset()`: returns a zero array of shape `(n_cols, n_rows)` if no external offset, otherwise `da.from_zarr(ext_offset)`.
- `_build_pipeline(data_f, data_p)`: declares stages in dependency order and materializes branch points immediately.
- `_persist_or_store(arr, path, pipeline)`: decides memory vs. Zarr materialization.
- `_memory_budget_bytes()`: 30% of configured RAM.
- `_in_memory_threshold()`: 25% of configured RAM.
- `_save_final_outputs(pipeline)`: writes leaf outputs with `da.store`, then back-fills the registry with disk-backed handles.

Pipeline stages (in declaration order):

1. `median` (BRANCH): per-pixel median across frames and reps. Input: `data_p`.
2. `offset_corr` (BRANCH): raw frames minus external offset and median. Input: `data_f`, `offset`, `median`.
3. `common_modes` (BRANCH): row-wise median per frame/col/rep. Input: `offset_corr`.
4. `signals` (BRANCH): `offset_corr - common_modes`. Input: `offset_corr`, `common_modes`.
5. `slopes` (leaf): linear slope of signal vs. rep index. Input: `signals`.
6. `msd` (leaf): mean squared deviation of `signals`. Input: `signals`.
7. `signals_mean` (leaf): mean of `signals` along rep axis. Input: `signals`.
8. `pixelwise` (leaf): per-pixel `max - min` over raw time series. Input: `data_p`.

Note: `slope_threshold` and `second_offset` are loaded from settings and stored on the instance, but the current pipeline does not apply any slope filtering or histogram-based second offset. They are placeholders for future stages.

### `apantias.io` subpackage

`src/apantias/io/__init__.py` re-exports public helpers: `bin_to_h5`, `AnalysisPaths`, `h5_to_zarr`, `get_chunk_info`, `print_store_info`.

#### `apantias.io._helpers`

`src/apantias/io/_helpers.py`

Private helpers shared by I/O modules and tested directly.

- `_resolve_range_indices(spec, size)`: turns a `RangeSpec` into a concrete `list[int]`.
- `_frame_chunk_size(nreps, rows, cols, target_chunk_bytes)`: number of frames per chunk.
- `_read_frame_batch(...)`: extracts one batch of frames from a binary file and reshapes to `(n_frames, n_rows, n_reps, n_cols)`.
- `_parse_bin_frames(...)`: locates valid frame boundaries using the `65535` sentinel in the key word after the pixel words.

Binary format details:

- Each line of the binary file is `cols + key_ints` uint16 words.
- The sentinel `65535` sits at word index `cols` (the first key word) and marks the first line of a frame.
- A valid frame has exactly `rows * nreps` data lines between two consecutive sentinels.
- The terminating sentinel line is also the last data line of the final frame; its pixel words carry real data.

#### `apantias.io.bin`

`src/apantias/io/bin.py`

- `bin_to_h5(bin_path, nreps, h5_path, dataset_name, frame, offset=8, key_ints=3)`: converts a raw binary file to a compressed HDF5 dataset.
  - Uses `hdf5plugin.Blosc(cname="lz4", clevel=5, shuffle=1)`.
  - Creates one delayed task per chunk and executes them with `compute(..., scheduler="threads")`.
  - Writes metadata attributes: `nreps`, `offset`, `n_frames`, `n_rows`, `n_cols`, `raw_row_size`.

#### `apantias.io.hdf5`

`src/apantias/io/hdf5.py`

- `_archive_chunk_shape(shape, dtype, threshold_bytes)`: chooses archive chunking.
- `_read_h5_batch(...)`: reads a batch of frames from HDF5 and applies frame/rep index filtering.
- `split_h5_dataset_path(ext_offset)`: splits `"file.h5/internal/path"` into `(file_path, dataset_path)`.
- `load_h5_dataset(file_path, dataset_name=None)`: eagerly reads a small HDF5 dataset into memory as a `da.Array` with `chunks=-1`. This avoids putting unpicklable `h5py` objects into the Dask graph.
- `_find_h5_dataset(f)`: auto-detects the single dataset in an HDF5 file.
- `_model_dump_recursive(obj)`: converts nested Pydantic models to plain Python for YAML embedding.
- `write_analysis_outputs_to_h5(pipeline, h5_path, *, config)`: writes archived Zarr outputs into the final HDF5 archive, embeds settings as YAML.

#### `apantias.io.zarr`

`src/apantias/io/zarr.py`

- `_blosc_codecs()`: returns `[BytesCodec(little), BloscCodec(lz4, clevel=5, bitshuffle)]`.
- `_sharded_frame_codecs(inner_chunk_shape)`: returns a `ShardingCodec` wrapping the Blosc codecs.
- `_parse_zarr_path(zarr_path)`: splits `"store.zarr/group/dataset"` into `(store, group, dataset)`.
- `get_chunk_info(zarr_path)`: returns `(outer_chunk_shape, inner_chunk_shape_or_None)` for a Zarr v3 array.
- `print_store_info(zarr_path)`: prints a tree with shapes, dtypes, and chunk layouts.
- `h5_to_zarr(h5_path, zarr_path, frame, analysis, dataset_name=None)`: converts the selected HDF5 data to a frame-chunked Zarr v3 array with sharding.

#### `apantias.io.paths`

`src/apantias/io/paths.py`

- `AnalysisPaths`: frozen dataclass holding the two raw input stores and the two Zarr roots.
  - `raw_framewise = zarr_data / "frame_chunked"`
  - `raw_pixelwise = zarr_data / "pixel_chunked"`
  - `data_root = zarr_data`
  - `temp_root = zarr_temp`
- `from_settings(analysis)`: builds an instance from `AnalysisSettings`.

Output paths are **not** in this class; they are owned by `Pipeline`.

#### `apantias.io.outputs`

`src/apantias/io/outputs.py`

The central registry of pipeline products.

Constants:

- `BRANCH = {"is_branch_point": True}`
- `DATA = {"location": "data"}`

Classes:

- `Stage`: name, description, dask array, path, `is_branch_point`, `is_archived`.
- `Pipeline`:
  - `declare(name, array, description, *, location, is_branch_point, is_archived, tags)`: registers a stage. Returns the array unchanged.
  - `__getitem__`, `__contains__`, `stage(name)`, `path(name)`, `names()`, `stages()`.
  - `branch_points()`, `final_outputs()`, `archived()`: selectors used by materialization and archiving.
  - `can_persist_in_memory(nbytes)`, `record_memory_use(nbytes)`: memory budget tracking.
  - `summary()`: printable pipeline overview.

How to add a new output:

1. In `StandardAnalysis._build_pipeline`, call `p.declare("new_name", expr, "description", tags=...)` at the correct dependency point.
2. If downstream stages consume it, pass `tags=[BRANCH]` and call `materialize("new_name")` immediately after.
3. If it should not appear in the archive, pass `is_archived=False`.
4. If it should live in `zarr_data` instead of `zarr_temp`, pass `tags=[DATA]`.

### `apantias.transform` subpackage

`src/apantias/transform/__init__.py` re-exports `rechunk_to_pixels`.

#### `apantias.transform.rechunk`

`src/apantias/transform/rechunk.py`

- `_rechunk_row_batch(...)`: delayed worker that reads a band of rows from the frame-chunked source and writes single-pixel chunks to the target.
- `rechunk_to_pixels(source_path, target_path, row_batch=1)`: creates a target Zarr array with chunks `(n_frames, 1, n_reps, 1)` and fills it with delayed tasks. Each task processes `row_batch` rows; default `1` minimizes memory per task.

### `apantias.compute` subpackage

`src/apantias/compute/__init__.py` re-exports stats, reductions, and `Materializer`.

#### `apantias.compute.axis`

`src/apantias/compute/axis.py`

Axis constants to avoid magic numbers:

```python
FRAME = 0
COL = 1
REP = 2
ROW = 3
```

#### `apantias.compute.stats`

`src/apantias/compute/stats.py`

Pure functions returning `da.Array`.

- `compute_median(data_p)`: `da.median(data_p, axis=(FRAME, REP))`, rechunked to one chunk.
- `compute_offset_corr(data_f, offset, median)`: `data_f - offset - median` with broadcasting into `(1, n_cols, 1, n_rows)`.
- `compute_common_modes(data)`: `da.median(data, axis=ROW)`.
- `subtract(data, common_modes)`: `data - common_modes[..., None]`.
- `compute_slopes(data)`: ordinary least-squares slope along the rep axis.
  - `x = arange(nreps)`, `x_dev = x - mean(x)`, `denominator = sum(x_dev**2)`.
  - Slope = `sum(data * x_dev) / denominator` along `REP`.
- `compute_msd(data)`: mean of `data**2` over `(FRAME, REP)`.
- `compute_signals_mean(signals)`: mean along `REP`.

All functions are shape-agnostic except for the documented axis reductions. They do not write to disk; callers decide persistence.

#### `apantias.compute.reductions`

`src/apantias/compute/reductions.py`

- `apply_pixelwise(data, func)`: applies a user function to each pixel's `(n_frames, n_reps)` time series and returns a `(n_cols, n_rows)` array.
  - Uses `da.map_blocks` with `drop_axis=[0, 2]`.
  - Expects input chunks `(n_frames, 1, n_reps, 1)`.
  - Handles Dask's empty-array metadata probe by returning an empty `(1, 1)` block.

How to use: pass any callable that accepts a 1D/2D ndarray and returns a scalar.

#### `apantias.compute.materialize`

`src/apantias/compute/materialize.py`

- `Materializer(client, ram_mb)`: helper class for branch-point materialization.
  - `persist_or_store(arr, path)`: persists in memory if `arr.nbytes < 0.25 * ram_mb`, otherwise writes to Zarr and reads back.

Note: `StandardAnalysis` does **not** use this class directly; it has its own `_persist_or_store` with pipeline-wide budgeting. `Materializer` is kept as a simpler standalone helper.

### `apantias.inspect` subpackage

`src/apantias/inspect/__init__.py` re-exports HDF5 printing helpers.

#### `apantias.inspect.h5`

`src/apantias/inspect/h5.py`

Read-only utilities for inspecting HDF5 files and analysis archives.

- `_format_bytes(nbytes)`: human-readable byte count.
- `_walk_datasets(group, depth, lines)`: recursive tree formatter.
- `print_h5_contents(h5_path)`: prints all groups and datasets.
- `print_archive_summary(h5_path)`: prints a flat table of top-level datasets.
- `print_dataset_info(h5_path, dataset_name)`: prints shape, dtype, chunks, compression, attrs.
- `print_dataset_stats(h5_path, dataset_name, *, sample_max_elements=1_000_000)`: prints min, max, mean, std, finite count. Samples large datasets along axis 0 and/or randomly.

### `tests/`

The test suite uses `pytest` and is configured in `pyproject.toml` with `pythonpath = ["src"]`.

- `conftest.py`: registers the `slow` marker.
- `test_compute_stats.py`: unit tests for all `compute.stats` functions and `apply_pixelwise`.
- `test_get_resources.py`: SLURM/cgroup resource parsing.
- `test_inspect.py`: HDF5 printing helpers.
- `test_io.py`: binary parsing, Zarr path parsing, chunk info, HDF5 loading.
- `test_outputs.py`: `Pipeline` registry behavior.
- `test_preflight_check.py`: external offset validation.
- `test_settings.py`: `RangeSpec`, default config creation.
- `test_standard_analysis_integration.py`: end-to-end run of `StandardAnalysis` on synthetic data, verifies every Zarr output, archive contents, and embedded settings.
- `test_standard_save.py`: internal helpers of `StandardAnalysis`.
- `test_transform_rechunk.py`: `rechunk_to_pixels` correctness.

Run tests with:

```bash
uv run pytest -m "not slow" -q
```

---

## Common modification scenarios

### Add a new analysis output

1. Add a pure function in `apantias.compute.stats` (or `reductions`) that returns a `da.Array`.
2. In `StandardAnalysis._build_pipeline`, declare the new stage after its inputs are available.
3. If another stage consumes it, tag it `[BRANCH]` and call `materialize("name")` immediately.
4. If it should skip the archive, pass `is_archived=False`.
5. Add its expected shape to `tests/test_standard_analysis_integration.py`.

### Add a new settings parameter

1. Add the field to the appropriate settings class in `apantias.settings` with a default and description.
2. Use it in `StandardAnalysis` or the relevant module.
3. Update `tests/test_settings.py` if default behavior changed.

### Change chunking behavior

- Input chunk size: adjust `frame.target_chunk_mb` in the YAML, or modify `io._helpers._frame_chunk_size`.
- Pixel chunk shape: modify `transform.rechunk.rechunk_to_pixels`.
- Archive chunking: modify `io.hdf5._archive_chunk_shape`.

Always verify with the integration test and memory-monitor a real run, because chunking changes affect both task count and peak memory.

### Change resource detection

- SLURM/cgroup logic lives in `apantias.get_resources`.
- Per-worker memory limit and cluster options live in `apantias.cluster`.

---

## Invariants worth keeping in mind

1. **Axis order is assumed, not verified at runtime.** `PreflightValidator` checks dimensionality but cannot distinguish `(n_frames, n_rows, n_reps, n_cols)` from a transposed layout when dimensions are symmetric. The input must follow the documented order.
2. **Dask graphs capture arrays by value.** Materialize a branch point before declaring downstream stages.
3. **External offset shape must match selected reps.** A 3D offset uses the post-`nreps_range` count, not the raw HDF5 count.
4. **HDF5 archive reads from Zarr.** Even branch points persisted in memory are also written to Zarr so the archive step can read them back.
5. **Raw data is `uint16`; analysis outputs are `float64`.** Do not silently cast outputs back to integer types.
6. **Worker memory limit is 90% of allocated RAM divided by cores.** Leave headroom for scheduler overhead.
