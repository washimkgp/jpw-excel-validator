
# JPW Excel Validator (Streamlit)

One-click UI to validate JPW weekly 5-sheet Excel files against SOP and download a highlighted report.

## App files
- `app.py` — Streamlit UI
- `jpw_excel_validator.py` — core validator
- `requirements.txt` — Python dependencies
- `sample_config.yml` — optional mapping of sheet/column names
- `.streamlit/config.toml` — Streamlit UI/theme config

## Local run
```bash
pip install -r requirements.txt
streamlit run app.py
```

## Streamlit Cloud deploy
1. Push this folder to a GitHub repository.
2. In Streamlit Cloud (https://share.streamlit.io), create a new app:
   - **Repository**: your repo
   - **Branch**: `main` (or default)
   - **Main file path**: `app.py`
   - **Python version**: use the default (3.10/3.11) or set in "Advanced settings"
3. Click **Deploy**. The app will build and start.
4. Optional: add `.streamlit/secrets.toml` for any future credentials (not required here).

## How to use
- Upload your 5-sheet JPW Excel file and (optionally) a YAML config matching your column names.
- Click **Validate Now** to get a downloadable validated Excel file with highlights and an "Error Summary".
```
