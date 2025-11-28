---
title:  Vantor Streamlit Dashboard
emoji: 🛰️
colorFrom: blue
colorTo: indigo
sdk: streamlit
sdk_version: 1.38.0
app_file: app.py
python_version: 3.11
pinned: false
---

## Maxar Dashboard (Streamlit)

- Main file: `app.py`
- Dependencies: `requirements.txt`
- Data file: `world_admin.geojson` (bundled in repo)

### Deploy Notes
- This Space uses `python_version: 3.11` to ensure wheels for `pandas`, `geopandas`, `pyproj`, and `pyogrio`.
- No system packages required (`apt.txt` not used).
- If build fails, click “Restart” in the Space; ensure you pulled latest commit.