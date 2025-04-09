# Quick Useres Guide
The full analysis run consists of two main steps: 
### 1. Preprocessing:
Converts raw `.bin` files to structured `.h5` files while applying initial preprocessing, structuring and cleaning (handeled in `bin_to_h5.py`).  
<details> <summary>Details: Preprocessing Steps</summary>
1. Reading raw binary files in chunks based on available RAM.
2. Frame detection using internal 65535 markers to identify valid frames.
3. Reshaping into 4D arrays: (frames, columns, nreps, rows).
4. Averaging over repetitions (ignoring the first few if configured).
5. Offset subtraction using either external dark frames or internal weighted averages.
6. Common-mode correction by subtracting the row-wise median (per frame).
7. Statistical mapping: mean, median, std, and slope over nreps.
8. Normality testing with the Shapiro-Wilk test over slices (optional).
9. Virtual dataset creation to unify results from parallel processing files.
10. Temporal averaging over frames for additional summary statistics.

</details>


# Project Structure

## 