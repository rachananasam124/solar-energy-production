# Solar Energy Production

This project explores solar energy production data and trains regression models
to predict energy production (`kWh`). The analysis and model-training workflow is
in `Solar_Energy_Production-checkpoint.ipynb`.

## Repository contents

- `Solar_Energy_Production-checkpoint.ipynb` - analysis, preprocessing, and model training
- `requirements.txt` - Python packages used by the notebook
- `model/.gitkeep` - keeps the model output directory in the repository

## Data and privacy

The CSV files are excluded from Git by default. The project data contains
`address` and `uid` columns; review permissions and anonymize data before
publishing or committing it, especially to a public repository.

To run the notebook, place the authorized dataset and test sample at these
paths relative to the project folder:

- `Solar_Energy_Production.csv/Solar_Energy_Production.csv`
- `testdata1.csv`

After confirming the data is safe and permitted to share, remove its matching
entries from `.gitignore` if you want Git to include it.

## Model files

Trained `.pkl` model files are excluded because they are generated artifacts
and the Extra Trees model is about 933 MB, exceeding GitHub's regular file
limit. The notebook trains a model when its saved model file is absent and
saves it under `model/`.

## Setup and run

From the project folder, create and activate a virtual environment, then install
the requirements:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Start Jupyter and open the notebook:

```powershell
jupyter notebook
```

Run the notebook cells in order after adding the required data files.
