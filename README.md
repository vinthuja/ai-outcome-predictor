# AI Learning Outcome Predictor (Streamlit)

## Folder layout
```
app/
  app.py                 the web app (Home, Student, Teacher, About pages)
  core.py                prediction, SHAP explanation, suggestions (no UI code)
  requirements.txt
  .streamlit/config.toml theme (University maroon)
  system_models/         <- copy from Google Drive: research/system_models/
      rc_model.joblib
      pi_model.joblib
      config.json
      teacher_template.xlsx
```

## 1. Make the models
Run `Build_System_Models.ipynb` in Colab. It writes `research/system_models/`.
Copy that whole folder into `app/`.

## 2. Fix the versions
At the end of the notebook (Step 12) the exact library versions are printed.
Put them in `requirements.txt` (keep `streamlit` and `openpyxl`). The app must use the
same scikit-learn and xgboost versions as Colab, or the saved models may not load.

## 3a. Test quickly in Colab
```python
!pip install -q streamlit
%cd /content/drive/MyDrive/research/app
!streamlit run app.py &>/content/log.txt &
!npx --yes localtunnel --port 8501
```
Open the link it prints. If it asks for a password, run `!curl ipv4.icanhazip.com` and use that IP.

## 3b. Run on your laptop
```
pip install -r requirements.txt
streamlit run app.py
```

## 4. Put it online (free)
1. Create a GitHub repository and upload everything in `app/` (including `system_models/`).
2. Go to share.streamlit.io, sign in with GitHub, choose the repository and `app.py`, press Deploy.
3. Send the link to your supervisor.

## Updating the models later (more data)
Collect more students in the same 23-column format, rerun the research pipeline and
`Build_System_Models.ipynb`, and replace `system_models/`. The app reads the features,
inputs and thresholds from `config.json`, so `app.py` does not need to change.

## Things to check
- Medium band thresholds are set in the notebook (`LOW_CUT`, `HIGH_CUT`).
