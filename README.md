# Movie Recommender

A simple movie recommender web app built with Streamlit. The app loads a precomputed movie list and similarity matrix and shows 5 recommended movies (with posters) for a selected movie.

This repository contains:
- `app.py` — Streamlit application that serves the recommender UI and fetches posters from The Movie Database (TMDb).
- `notebook86c26b4f17.ipynb` — Jupyter notebook used for exploration / building the recommendation model.
- `model/` — expected directory containing serialized model artifacts used by `app.py`:
  - `movie_list.pkl` — a pickled pandas DataFrame (includes titles and movie IDs).
  - `similarity.pkl` — a pickled similarity matrix (used to find nearest movies).

Note: The repository's app references `model/movie_list.pkl` and `model/similarity.pkl`. Make sure those files are present under a `model` directory at the repository root.

## Quick features
- Select a movie from a dropdown and click "Show Recommendation"
- Displays 5 recommended movie titles and their posters (posters retrieved from TMDb)

## Requirements
- Python 3.8+
- The app uses these Python packages (install via pip):
  - streamlit
  - pandas
  - requests
  - scikit-learn (for building similarity matrix in the notebook)
  - (pickle is part of the Python standard library)

Example install:
```
python -m venv .venv
source .venv/bin/activate   # macOS / Linux
.venv\Scripts\activate      # Windows
pip install streamlit pandas requests scikit-learn
```

If you prefer, add a `requirements.txt` containing:
```
streamlit
pandas
requests
scikit-learn
```
and install with `pip install -r requirements.txt`.

## Running the app
1. Ensure the `model/` directory exists and contains `movie_list.pkl` and `similarity.pkl`.
2. Run:
```
streamlit run app.py
```
This will open the Streamlit UI in your browser. Choose a movie and click "Show Recommendation".

## Notes about API key and posters
- `app.py` fetches movie posters from TMDb using an API key embedded in the current code. For security and portability, replace the hardcoded key with an environment variable and update `app.py` accordingly. Example change:
```python
import os
TMDB_API_KEY = os.environ.get('TMDB_API_KEY', '<fallback-key>')
url = f"https://api.themoviedb.org/3/movie/{movie_id}?api_key={TMDB_API_KEY}&language=en-US"
```
Set the key in your environment:
```
export TMDB_API_KEY="your_api_key_here"   # macOS / Linux
setx TMDB_API_KEY "your_api_key_here"     # Windows (PowerShell/CMD differs)
```

## How it works (brief)
- The notebook builds a dataset of movies and computes a similarity matrix (e.g., cosine similarity on features such as genres, overviews, tags).
- `movie_list.pkl` stores movie metadata including `title` and `movie_id` (TMDb id).
- `similarity.pkl` stores a square matrix where similarity[i][j] indicates how similar movie i is to movie j.
- `app.py`:
  - Loads the pickled `movie_list` and `similarity`.
  - Provides a dropdown of movie titles.
  - When a movie is chosen, finds its index, sorts similar movies by similarity, and returns top-5 recommendations (excluding the selected movie).
  - Uses the TMDb API to fetch the poster images for the recommended movies.

Key functions in `app.py`:
- fetch_poster(movie_id): retrieves poster path from TMDb and builds a full image URL.
- recommend(movie): finds similar movies and returns their titles and poster URLs.

## Troubleshooting
- If posters don't show up, check your TMDb API key and network access.
- If the app errors loading model files, ensure the `model` dir and the `.pkl` files are present and readable.
- If the UI shows no movies, confirm `movie_list.pkl` contains a `title` column.

## Development & Notebook
- Use `notebook86c26b4f17.ipynb` to understand how the `movie_list.pkl` and `similarity.pkl` were produced or to regenerate them from raw data.
- Typical steps in the notebook:
  1. Load datasets (movies, credits, links, metadata).
  2. Create tags/feature representation (combine overview, genres, cast, crew).
  3. Vectorize text features and compute cosine similarity.
  4. Save the `movie_list.pkl` (DataFrame with titles and TMDb ids) and `similarity.pkl` (similarity matrix).

## Contributing
- Add tests or a CI workflow if you'd like automated checks.
- If you regenerate model artifacts, commit updated `model/*` files, or provide scripts/notebooks that rebuild them.

## License
Specify your license here (e.g., MIT). If none, add one if you intend to open-source.

---
If anything in this README should reflect a different file layout or additional files, update the repository accordingly and adjust instructions here.
