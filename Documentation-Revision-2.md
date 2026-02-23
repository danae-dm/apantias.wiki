# Quick User Guide
## Setup APANTIAS
Its highly recommended to create a seperate Environment for APANTIAS to avoid dependency conflicts with other software. Use Conda or pythons .venv for this.
The APANTIAS package is published on PyPi and can be installed with the command:
```
pip install apantias
```
This command will install the latest release. If you want a previous version or a beta version, list the verions with the command:
```
pip index versions apantias
```
And install the version you want to with:
For infos regarding versions, see [Version History](https://github.com/shakamaran/apantias/wiki/Version-History)
```
pip install your-package==1.2.3
```
Pip automatically installs all packages APANTIAS needs.
## Setup on JupyterHub
Since apantias benefits from multiple CPUs and needs a decent amount of RAM, running it locally is discouraged.


To access more ressources, a JupyterHub Server can be started [here](https://jupyterhub.vbc.ac.at/hub/home). It is hosted on the CLIP Server, a VPN connection is required. Documentation for the use of jupyterhub on clip: [https://docs.vbc.ac.at/books/scientific-computing/page/jupyterhub-on-clip](https://docs.vbc.ac.at/books/scientific-computing/page/jupyterhub-on-clip)
Note that your JupyterHub server is running in a container, where your home folder on the CLIP cluster is mounted. For optimal speed it is recommended to use the scratch storage (infos: [https://docs.vbc.ac.at/books/scientific-computing/page/cbe-storage-users-guide](https://docs.vbc.ac.at/books/scientific-computing/page/cbe-storage-users-guide)). To access folders outside your home folder, a symlink must be created.

Before you proceed, make sure no other python module is loaded for you on the clip server, other than anaconda.
### Creating an environment for Jupyterhub
First, install the [uv package](https://github.com/astral-sh/uv) **on your login node**:
```
#Install uv:
curl -LsSf https://astral.sh/uv/install.sh | sh
#update shell:
source $HOME/.bashrc
#check version:
uv --version
```
If the last version shows a version number, uv has been succesfully installed. now we create an environment in the home directory. 
**This must be done from the terminal INSIDE the jupyterhub container.**
Start a Jupyterhub session and open a terminal.
```
#create a venv in any folder in your home directory, i chose a hidden folder
uv venv ~/.uv_venv/apantias --python 3.12
#activate the new environment, this has to match the chosen folder
source ~/.uv_venv/apantias/bin/activate
#install apantias
uv pip install ipykernel apantias
#register custom kernel
python -m ipykernel install --user --name "choose_a_name" --display-name "choose_a_display_name"
#restart the jupytherhub instance, now the new kernel is available
```
Note, that the current version of the Jupyterhub image doesnt support python 3.13 yet.

Update apantias: (run this INSIDE the container)
```
source ~/uv_apantias/bin/activate
uv pip install --upgrade apantias
```
Add other packages: (run this INSIDE the container)
```
source ~/uv_apantias/bin/activate
uv pip install package
```
Install packages in editable mode (for devs): (run this INSIDE the container)
```
source ~/uv_apantias/bin/activate
uv pip install -e ~/repo_path
```
## Input: 
APANTIAS starts with an .bin input file, which stores the recorded values of pixels in the following format: 
Blocks of 67 values acquired in one point in time: 64 pixel data; Line key; Frame key:
* Pixel data: unsigend integer in binary 16 bit for 64 pixels
* Line/Frame key: 3 values first and second are unisgned integers to count lines as stored regardless uncomplete frames (as soon as second number reaches max, first one increments), thired value marks frame key at end of line max-1 and at end of frame max (max = 2**16)
 
## Functions:
The full analysis run consists of two main steps: 
### 1. Preprocessing:
Converts raw `.bin` files to structured `.h5` files while applying initial preprocessing, structuring and cleaning (handeled in `bin_to_h5.py`). 
The main function used in this step is:

```python
from apantias import bin_to_h5

bin_to_h5.create_data_file_from_bins(...)
```
<details>
<summary>Details</summary>

<br>

1. **Reading** raw binary files in chunks based on available RAM.  
2. **Frame detection** using internal 65535 markers to identify valid frames.  
3. **Reshaping** into 4D arrays: `(frames, columns, nreps, rows)`.  
4. **Averaging over repetitions** (ignoring the first few if configured).  
5. **Offset subtraction** using either external dark frames or internal weighted averages.  
6. **Common-mode correction** by subtracting the row-wise median (per frame).  
7. **Statistical mapping**: mean, median, std, and slope over nreps.  
8. **Normality testing** with the Shapiro-Wilk test over slices (optional).  
9. **Virtual dataset creation** to unify results from parallel processing files.  
10. **Temporal averaging** over frames for additional summary statistics.

</details>

<details>
<summary>Output</summary>

<br>

1. **Offset maps** Raw data offset, RNDR offset   
2. **Raw Noise map** ?? analytical SDV ?? (TBD)

</details>

### 2. Standard Analysis:

Performs pixel-wise signal analysis on the preprocessed `.h5` dataset, including noise characterization, event detection, and gain estimation (handled in `standard.py`).
The main function used in this step is:

```python
from apantias import standard

analysis = standard.Default("path/to/params.json")
analysis.calculate()
```
<details>
<summary>Details</summary>

1. **Loading** the preprocessed `.h5` file from disk.
2. **Slope fitting**: A linear model is fitted to the signal over repetitions for each pixel.
3. **Bad slope masking**: Slopes are compared to a global distribution and masked if they exceed a configurable threshold.
4. **Outlier detection**: Signal values are filtered based on Gaussian fit residuals to remove abnormal values.
5. **Offset calculation**: A Gaussian is fitted to the remaining signal distribution to determine each pixel’s baseline.
6. **Offset subtraction**: The offset map is subtracted from all signal values to normalize the baseline.
7. **Common mode correction** (optional): A second-pass row-wise correction is applied.
8. **Noise and signal map generation**: Pixel-wise mean, std, and Gaussian parameters are saved.
9. **Event detection**: Pixels exceeding dynamic or fixed thresholds (based on local noise) are clustered into events.
10. **Gain estimation**: A 2-Gaussian fit is performed on event histograms to estimate signal amplification per pixel.

</details>

### Parameter File: 
The analysis is configured through a parameter file `(.json)` that defines paths, resources, and analysis options. It must be passed to the `Default()` class during standard analysis.

A minimal example looks like this:

```json
{
  "results_dir": "/absolute/path/to/output",
  "data_h5_file": "/absolute/path/to/input/file.h5",
  "darkframe_dset": "",

  "available_cpus": 16,
  "available_ram_gb": 64,

  "custom_attributes": {},

  "nframes_eval": [0, -1, 1],
  "thres_bad_slopes": 3,
  "thres_event_prim": 3,
  "thres_event_sec": 3,

  "ext_offsetmap": "",
  "ext_noisemap": ""
}
```
<details>
<summary>Notes</summary>
<br>

- **results_dir**: Output folder for all generated `.h5` files.
- **data_h5_file**: Input file generated during the preprocessing step.
- **darkframe_dset**: Optional HDF5 path to an external offset map.
- **ext_offsetmap**, **ext_noisemap**: Use for reusing prior results.
- **nframes_eval**: Specify the range of frames to process using [start, end, step]. Use -1 as the end value to include all available frames.
- **thres_\***: Sigma thresholds used for identifying bad slopes, as well as for defining primary and secondary event detection levels. 
Usually set to 3, or 5.  

</details>

### 3. Post Processing:
Performs the analysis to output a standardized set of results such as histograms and maps by processing the event list generated in 2. Standard analysis.

### 4. Event Tree:
The Event Tree is implemented using PyTables. It cannot be kept in memory and must be written to a .h5 file. The relevant functions for creating and querying the table are in the analysis module.
The Events are saved as rows. Every row represents a measurement of one Pixel. The columns are:

* signal_id: unique id for every signal thats part of an event
* event_id: unique id for an event
* no_signals: number of signals for that event
* frame
* row
* col
* value: Signal Value
* is_primary: True if added to Event because its over primary threshold
* is_secondary: True if added to Event because its over secondary threshold

PyTables allows for fast querying using query strings. The functions provided in the analysis module return all values from a specified colum as a numpy array that match the query string.



### Parameter File (TBD): 
The output results are specified by a parameter file `(.json)` that defines the historgrams and maps to be plotted. It makes use of the `Display()` class... 
A minimal example looks like this:

```json
{...
}
```

## Output: 
1. Pre Processing
* CMD 
* Offset map
* Noise map
* Pixelwise spectra for:
* * Signals 
* * Slopes
2. Standard Analysis
* Event list (compatible with root tree format):
** NSignals: Number of pixels (Int)
** Signals: Signals of pixels (Array of Float)
** Rows: Coordinates (Array of Int)
** Cols: Coordinates (Array of Int)
** Frame: Number of frame (Int)
* Gain map
3. Post Processing
* Spectra:
** 
## Running a Full Analysis

```python
from apantias import standard

# Load the parameter file
analysis = standard.Default("/path/to/params.json")

# Run the analysis
analysis.calculate()
```
# Project Structure

<pre>
apantias/
├── __init__.py              # Initialization for the package
├── bin_to_h5.py             # Handles raw .bin to .h5 conversion + preprocessing
├── standard.py              # Main analysis logic (slope filtering, event detection, gain)
├── analysis.py              # Common-mode correction, slope fitting, event clustering
├── file_io.py               # Read/write helpers for HDF5 and binary files
├── params.py                # Parameter file parsing and validation
├── display.py               # Plotting utilities (heatmaps, histograms, fit overlays)
├── fitting.py               # Gaussian and linear fitting routines
├── logger.py                # Logging configuration and formatting
└── utils.py                 # Numerical/statistical utilities and parallel helpers
<pre>