# Vehicle Damage Detection

This repository contains notebooks and code for a vehicle damage detection project using PyTorch. The project was developed as part of the Codebasics DL course and includes multiple model experiments (custom CNNs and transfer learning with EfficientNet and ResNet).

## Project structure

- `damage_prediction.ipynb` - Main training and evaluation notebook. Contains data loading, model definitions (CNN, CNN with regularization, EfficientNet, ResNet), training loop, evaluation, and saving the model.
- `hyperparameter_tunning.ipynb` - Notebook used for hyperparameter tuning (external to the main notebook).
- `dataset/` - Image dataset organized in subfolders by class:
  - `F_Breakage/`
  - `F_Crushed/`
  - `F_Normal/`
  - `R_Breakage/`
  - `R_Crushed/`
  - `R_Normal/`

## Requirements

See `requirements.txt` for the Python dependencies required to run the notebooks.

## Setup (Windows PowerShell)

1. Create and activate a virtual environment (optional but recommended):

```powershell
python -m venv .venv; .\.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
pip install -r requirements.txt
```

3. Run Jupyter Notebook or Jupyter Lab and open `damage_prediction.ipynb`:

```powershell
jupyter notebook
```

## How to train

Open `damage_prediction.ipynb` and run the cells. The training loop is implemented in the `train_model` function. Update hyperparameters (epochs, learning rate) in the notebook cells before running.

## Saving and loading models

The notebook saves the model weights with:

```python
torch.save(model.state_dict(), 'saved_model.pth')
```

To load:

```python
model = CarClassifierResNet(num_classes=num_classes)
model.load_state_dict(torch.load('saved_model.pth'))
model.to(device)
model.eval()
```

## Push to GitHub

1. Initialize git, add files, and make the first commit:

```powershell
git init
git add .
git commit -m "Initial commit - vehicle damage detection notebooks and data layout"
```

2. Create a GitHub repo (via website) and push:

```powershell
git remote add origin https://github.com/<your-username>/<repo-name>.git
git branch -M main
git push -u origin main
```

Replace `<your-username>` and `<repo-name>` with your GitHub username and desired repository name.

## Notes

- The dataset folder is included in the workspace. If your dataset is large, consider removing it from the repo and using Git LFS or hosting it elsewhere.
- Update the LICENSE author name in `LICENSE`.
