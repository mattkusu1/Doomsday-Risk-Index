# Doomsday Risk Index

Can world news predict where scientists set the Doomsday Clock?

This project builds a daily risk index from 47 years of world news (the GDELT Event Database, 1979–2026) and tests how closely it tracks the Bulletin of the Atomic Scientists' Doomsday Clock. It started as a DS 210 research project by Ethan Rai and Matthew Kusunoki and was extended into version 2.

**Live site:** `index.html` (served with GitHub Pages)

## Results (version 2)

Each model predicts the same 18 Clock announcements (2002–2026), using only the years before each one.

| Model | Average miss | Typical (median) miss |
|---|---|---|
| **Version 2** (predict the move + 2013 fix + cooperation signal) | **30.7 s** | **10.7 s** |
| "Same as last year" | 31.9 s | 7.0 s |
| Drift only, no news | 34.3 s | 9.8 s |
| Version 1 (original class project) | 39.7 s | 28.3 s |
| GPR index only | 157.2 s | 165.8 s |

**Forecast for January 2027:** about 78 seconds to midnight (95% range 71–94 s), using news through December 21, 2026.

## What changed in version 2
1. **Predict the move, not the level.** Start from the last setting and predict the change.
2. **Fix the 2013 data jump.** GDELT began saving article links in April 2013, so keyword-based categories (climate, tech) jump that year. Each era is standardized against its own normal period, and extreme spikes are capped at ±4 SD.
3. **Add good news.** A "calm" signal from cooperation between nuclear-armed states lets the model see events like the end of the Cold War.

## Honest limitations
- Only 26 Clock settings to learn from; the edge over "same as last year" is small.
- Large moves (2007, 2015) still surprise the model: the experts move before the news shows the danger.
- With the 2013 jump fixed, version 1's "climate mattered only after 2007" result is still there but much weaker.

## Files
- `notebooks/GDELT_Data_Pull_v2.ipynb`: pulls the daily data from Google BigQuery (run in Colab)
- `notebooks/Doomsday_Risk_Index_v2.ipynb`: the model, comparison and forecast
- `data/gdelt_daily_v2.csv`: daily GDELT aggregates, 1979–2026
- `data/The_DoomsDay.csv`: Clock settings (Kaggle)
- `data/data_gpr_export.xls`: Geopolitical Risk index (Caldara and Iacoviello)
- `data/dri_v2_results.json`: results used by the website
- `audio/`: background music (see below)

## Sound
The sound button plays music that blends by Clock setting: the peaceful track at 15 minutes or more, the middle track around 7 minutes, and the dangerous track at 2 minutes or less, with a soft clock tick that speeds up near midnight. All three tracks are CC0 (public domain) from OpenGameArt. They were loudness-matched and converted to MP3; the dangerous track's loudest hits were softened.
- `audio/peaceful.mp3`: "Calm Track" by pmiller, https://opengameart.org/content/calm-track
- `audio/middle.mp3`: "Contemplation" by Joth, https://opengameart.org/node/85636
- `audio/danger.mp3`: "Post Apocalyptic Wastelands" by Juhani Junkala, https://opengameart.org/content/horror-atmosphere

## Publish with GitHub Pages
1. Create a new public repository on GitHub, e.g. `doomsday-risk-index`.
2. Upload everything in this folder (keep the folder structure).
3. In the repository: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
4. After a minute the site is live at `https://<your-username>.github.io/doomsday-risk-index/`.

## Sources
- Bulletin of the Atomic Scientists, "The Doomsday Clock through time," https://thebulletin.org/doomsday-clock/timeline/
- K. Leetaru and P. A. Schrodt, "GDELT: Global data on events, location, and tone, 1979–2012," ISA Annual Convention, 2013.
- D. Caldara and M. Iacoviello, "Measuring geopolitical risk," American Economic Review, 2022.
- J. S. Goldstein, "A conflict-cooperation scale for WEIS events data," Journal of Conflict Resolution, 1992.
