# Youtube Galaxy Streamlit App

<img src="media/galaxy_gif_smaller.gif" >

An interactive 3D visualization of YouTube creators clustered by content similarity. Explore the "Creator Galaxy" — a semantic star map where proximity means similar content.

## Local Development

```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

Then open http://localhost:8501 in your browser.

## Deploy to Streamlit Community Cloud

1. Push this repo to GitHub
2. Go to [share.streamlit.io](https://share.streamlit.io) and click **New app**
3. Select this repo, branch `main`, and set **Main file path** to `streamlit_app.py`
4. Click **Deploy**

No extra configuration needed — Streamlit Community Cloud auto-detects `streamlit_app.py`.

## Data

Star map data is hosted as a **GitHub Release asset** (Parquet format) — no large files in the repo.

- **Current asset URL:** `https://github.com/bsaleh524/Youtube-Galaxy-Streamlit-App/releases/download/v1.0/starmap_data.parquet`
- The `PARQUET_URL` constant in `streamlit_app.py` points to this URL. Update it when releasing new data.
- `@st.cache_data` ensures the file is only downloaded once per session.
- The `data/` directory is in `.gitignore` — never commit data files to this repo.

### Releasing new data

1. Run the full pipeline in [Controversy-Early-Warning-System](https://github.com/bsaleh524/Controversy-Early-Warning-System):
   ```bash
   python src/plots/starmap_builder.py        # step 1: build CSV
   # step 2: feed CSV to Gemini Pro to add cluster names
   python src/plots/export_parquet.py         # step 3: convert to Parquet (prints release command)
   ```
2. Run the printed `gh release create vX.Y ...` command to upload to this repo's Releases.
3. Update `PARQUET_URL` in `streamlit_app.py` to point to the new tag, then push.
