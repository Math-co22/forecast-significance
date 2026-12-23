# Code for "Forecast Significance Is Not Decision Value: Statistically Controlled Decision-Focused Learning for Mean–Variance Portfolios"

## Files

| File | What it is |
|---|---|
| `replication_notebook.ipynb` | All code. Running all cells reproduces every number, table and figure of the paper. The saved outputs are those of the run reported in the paper. |
| `data_manifest.csv` | Name, size, SHA-256 checksum and download date of each data file used. |
| `README.md` | This file. |

## Data

All data are public and are downloaded by the notebook; no data files are included.

- Kenneth R. French Data Library: 30, 49 and 25 (size/book-to-market) portfolios, Fama–French five factors, momentum factor, one-month Treasury bill rate.
  https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html
- FRED (Federal Reserve Bank of St. Louis): GS10, TB3MS, BAA, AAA, CPIAUCSL, UNRATE, INDPRO.
  https://fred.stlouisfed.org

The files used for the paper were downloaded on 22 December 2026. Both sources revise past values and add new months, so a later download can change results slightly. Compare the checksums in `data_manifest.csv` to see whether a file has changed.

## How to run

1. Install Python 3.10 or newer.
2. Install the packages (the first cell of the notebook does this):
   `pip install numpy pandas scipy scikit-learn matplotlib requests openpyxl`
3. Put `replication_notebook.ipynb` in an empty folder, open it in Jupyter and run all cells.
4. If FRED asks for an API key, create a free one at https://fred.stlouisfed.org (account → API keys). The key is entered in a hidden prompt, used in memory only and never saved.

Runtime: about 2 hours 20 minutes on a laptop. Stages are resumable: if a run stops, run all cells again and finished stages are skipped. All random numbers come from fixed seeds.

## Software used for the paper

Python 3.13.5, NumPy 2.1.3, pandas 2.2.3, SciPy 1.15.3, scikit-learn 1.6.1, Matplotlib 3.10.0, requests 2.32.3, openpyxl 3.1.5, on Windows 11.

## Output

Tables and figures are written to `paper_outputs/`, numbered as in the paper. Intermediate results are written to `results/`.
