# Apantias Pipeline

This document describes the data analysis pipeline in apantias.

## Overview

The pipeline performs standard analysis on raw detector data, converting HDF5 input to Zarr for processing, then archiving results to HDF5.

## Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│ 1. Preflight Validation (external to pipeline)                      │
│    - Validate config and HDF5 input                                 │
│    - Infer frame dimensions                                         │
│    - Return enriched AppSettings                                    │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ 2. Cluster Initialization (external to pipeline)                    │
│    - Start local Dask cluster                                       │
│    - Configure workers and memory limits                            │
│    - Return Client + LocalCluster                                   │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ 3. Pipeline Execution (StandardPipeline)                            │
│    ┌─────────────────────────────────────────────────────────────┐  │
│    │ StandardPipeline(config, client)                            │  │
│    │ - Stage 0: HDF5 → Zarr (frame-chunked → pixel-chunked)     │  │
│    │ - Stages 1-N: Execute pipeline stages in dependency order  │  │
│    │ - Each stage: load → compute → write to Zarr               │  │
│    └─────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ 4. Archiving (FINAL OUTPUTS ONLY)                                   │
│    - Copy tagged Zarr outputs → HDF5 archive                        │
│    - Embed settings as YAML                                         │
└─────────────────────────────────────────────────────────────────────┘
```

## StandardPipeline

Runs the standard analysis pipeline on a provided Dask client.

```python
class StandardPipeline:
    """Runs the standard analysis pipeline on a Dask client."""
    
    def __init__(self, config: AppSettings, client: Client | None = None) -> None:
        """Initialize pipeline.
        
        Args:
            config: Validated AppSettings with analysis parameters.
            client: Optional Dask client. If not provided, a local cluster
                    is created and cleaned up internally.
        """
    
    def run(self) -> list[str]:
        """Execute all pipeline stages and return archived stage names."""
```

### Key Properties

- **`config`**: Validated `AppSettings` with all analysis parameters.
- **`client`**: Optional Dask client. If provided, the pipeline runs on this distributed cluster. If omitted, a local cluster is created automatically.
- **Preflight and cluster initialization remain external** to the pipeline. The pipeline only uses the client for computation.

## PipelineStage Dataclass

Each pipeline stage is defined by a `PipelineStage`:

```python
@dataclass
class PipelineStage:
    name: str                    # Unique identifier (auto-generates output_path)
    inputs: list[str]            # Upstream stages it depends on
    compute_fn: Callable         # How to compute the result
    description: str             # Metadata written to archive
    is_archived: bool            # Copy to HDF5 archive?
```

### Key Properties

- **`name`**: Unique identifier. Output path is automatically `temp_root / name`
- **`inputs`**: List of upstream stage names (e.g., `["signals"]`). Empty for stages that use raw data (written in Stage 0)
- **`compute_fn`**: Function that computes the result. Takes `inputs` dict for stages with inputs, no args otherwise
- **`description`**: Human-readable description written to HDF5 archive as metadata
- **`is_archived`**: If `True`, this stage's output is copied to the final HDF5 archive

## How It Works

### Stage Execution

For each stage:
1. **Load inputs**: Read from Zarr (cached from previous stages)
2. **Compute**: Build dask graph, execute, get result
3. **Write**: Save to Zarr using `da.store` (parallel chunk processing)
4. **Cache**: Store lazy handle for downstream stages

### Chunk-Based Processing

- **Pixelwise chunks**: (n_frames, 1, n_reps, 1) - one per spatial pixel
- **Framewise chunks**: (chunk_size, n_rows, n_reps, n_cols) - whole frames

Output chunking matches input chunking automatically.

## Usage

### With explicit Dask client

```python
from apantias import settings, preflight, runtime, pipelines

# 1. Load and validate config
config = settings.load_config("default.yaml")
config = preflight.PreflightValidator(config).validate()

# 2. Start cluster
client, cluster = runtime.cluster.init(
    config.runtime.dask_temp,
    cores=config.runtime.cpus,
    ram_mb=config.runtime.ram_mb,
)

try:
    # 3. Run pipeline
    pipeline = pipelines.StandardPipeline(config, client)
    archived = pipeline.run()
    print(f"Archived stages: {archived}")
finally:
    client.close()
    cluster.close()
```

### With automatic cluster management

```python
from apantias import settings, preflight, pipelines

# 1. Load and validate config
config = settings.load_config("default.yaml")
config = preflight.PreflightValidator(config).validate()

# 2. Run pipeline (creates and cleans up cluster internally)
pipeline = pipelines.StandardPipeline(config)
archived = pipeline.run()
print(f"Archived stages: {archived}")
```

## Adding a New Stage

1. **Implement the computation** (if not already available)
2. **Declare the stage** in `_declare_stages()`:
   - `name`: Unique identifier (output path auto-generated)
   - `inputs`: Upstream stages it depends on (empty if using raw data from Stage 0)
   - `compute_fn`: How to compute the result
   - `description`: Metadata for archive
   - `is_archived`: Whether to copy to HDF5

### Example

```python
# Compute function for a stage with inputs
def compute_new_stat(data: da.Array) -> da.Array:
    return data.max(axis=0)

# Stage declaration
PipelineStage(
    name="new_stat",                        # Output: temp_root / "new_stat"
    inputs=["signals"],                     # depends on signals stage
    compute_fn=lambda inputs: compute_new_stat(inputs["signals"]),
    description="New statistical measure",
    is_archived=True,
)
```

## Memory Management

- Memory usage = chunk size (fixed)
- No intermediate persistence in worker memory
- Workers can restart without data loss

## Testing

```bash
pytest tests/ -v
```
