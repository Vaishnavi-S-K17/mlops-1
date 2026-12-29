# MLOps Lab — Experiment 1

Iris flower classification using Logistic Regression.

## Requirements
- Python 3.11 (recommended by the lab manual)
- Git
- A GitHub account/repository for the version-control part

## Setup (Windows Command Prompt)

```bat
cd /d "%USERPROFILE%\Desktop"
mkdir MLOps_Lab
```

Extract/copy these project files into the `MLOps_Lab` folder, then:

```bat
cd MLOps_Lab
py -3.11 -m venv venv
venv\Scripts\activate.bat
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python train.py
```

The script prints the model accuracy and saves the trained model as `model.pkl`.

## Git versioning

Replace the name, email, and GitHub URL with your own:

```bat
git init
git config user.name "Your Name"
git config user.email "your-email@example.com"
git status
git add .
git commit -m "Version 1: Initial ML model"
git branch -M main
git log --oneline
git remote add origin https://github.com/YOUR-USERNAME/MLOps_Lab.git
git remote -v
git push -u origin main
```

## Update the model for Version 2

In `train.py`, change the model line to:

```python
model = LogisticRegression(max_iter=200, C=0.5)
```

Then run:

```bat
python train.py
git diff train.py
git add train.py model.pkl
git commit -m "Version 2: Updated model parameters"
git push
git log --oneline
```

Do not commit your virtual environment. The `.gitignore` file excludes it.
