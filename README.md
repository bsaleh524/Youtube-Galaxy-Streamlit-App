# Youtube Galaxy Streamlit App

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

The star map data lives at `data/processed/plotly/starmap_data_big_tsne_trimmed_120_labeled.csv`.

To regenerate this file (requires the ML pipeline), see the [Controversy-Early-Warning-System](https://github.com/SpookyPharaoh/Controversy-Early-Warning-System) repo and run `src/plots/starmap_builder.py`.
