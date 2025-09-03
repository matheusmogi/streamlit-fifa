# streamlit-fifa

A Streamlit dashboard for exploring cleaned FIFA dataset(s) across multiple seasons (2017–2023).

## Overview

This project provides an interactive data exploration and visualization app built with Streamlit. It aggregates cleaned FIFA datasets and exposes dashboards for quick player and team analysis, season comparisons, and custom filtering.

## Key features

- Interactive home dashboard with summary metrics and visualizations.
- Player exploration page: search, filter and compare players by attributes (age, position, rating, club, nationality, etc.).
- Team analysis page: squad overviews, aggregate team metrics, and comparisons across seasons.
- Cross-season datasets included (FIFA17 → FIFA23) cleaned and ready for analysis.
- Lightweight, single-file Streamlit pages for easy extension and customization.

## Highlights

- Fast, interactive filtering using Streamlit widgets.
- CSV datasets included in `app/datasets` for offline analysis and reproducible results.
- Simple structure that is easy to extend with new visualizations or data sources.
- Ready to run locally or packaged with Docker for deployment.

## Included datasets

All cleaned CSV files are stored under `app/datasets`:

- `CLEAN_FIFA17_official_data.csv`
- `CLEAN_FIFA18_official_data.csv`
- `CLEAN_FIFA19_official_data.csv`
- `CLEAN_FIFA20_official_data.csv`
- `CLEAN_FIFA21_official_data.csv`
- `CLEAN_FIFA22_official_data.csv`
- `CLEAN_FIFA23_official_data.csv`

## Project structure (top-level)

```
- Dockerfile
- README.md
- app/
  - 1_🏡_home.py         (main dashboard/home page)
  - requirements.txt    (Python dependencies)
  - datasets/           (cleaned CSV files)
  - pages/
    - 2_🏃‍♀️‍➡️_players.py (players page)
    - 3_⚽_teams.py       (teams page)
```

## How to run

### Locally (recommended for development):

1. Create a virtual environment and activate it.
2. Install dependencies:

   ```bash
   pip install -r app/requirements.txt
   ```

3. Run Streamlit:

   ```bash
   streamlit run "app/1_🏡_home.py"
   ```

### With Docker:

1. Build the image:

   ```bash
   docker build -t streamlit-fifa .
   ```

2. Run the container (map port 8501):

   ```bash
   docker run -p 8501:8501 streamlit-fifa
   ```

## Notes

- Filenames include emojis — if your shell or environment has trouble with those names, rename the files or run Streamlit using an editor that supports the characters.
- The app assumes the CSV files in `app/datasets` are present and formatted consistently. Replace or extend datasets as needed.

## Contributing

Contributions, issue reports, and enhancements are welcome. Please open a PR or issue and include a short description of changes.

## License

Add an appropriate open-source license file (e.g., MIT) if you plan to distribute this project.
