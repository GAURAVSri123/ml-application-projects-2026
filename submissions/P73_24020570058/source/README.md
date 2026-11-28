# Source files and reproducibility

## Environment
Use Python 3.10 or 3.11. Create and activate a virtual environment, then install dependencies:

```powershell
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Open `India_Tourism_Corrected_Experiments_Executed.ipynb` in Jupyter/VS Code and run all cells from top to bottom. The two input CSV files are stored beside the notebook because the notebook reads them from its working directory. Pre-generated result tables are in `outputs/`; paper figures are in `figures/`. Running all cells writes fresh result CSVs into the working directory.

## Data source and reuse
Source: Ministry of Tourism, Government of India, *India Tourism Data Compendium 2025*, available at https://www.data.tourism.gov.in/ (accessed 26 November 2026). The Compendium states © 2025 Ministry of Tourism, Government of India. The portal provides free public access, but no open reuse licence for the exact tables used here was identified in the publication/portal material checked. Free access is not the same as permission to republish. Obtain/confirm permission or applicable reuse terms before redistributing source-derived tables or extracts.

## Evaluation note
The notebook uses a chronological 2019–2023 development period and 2024 holdout. SARIMA selection is performed on training data only. Rolling-origin diagnostics cover one 12-month window (2023); SARIMA fitting emitted small-sample and occasional convergence warnings, which are disclosed in the paper.
