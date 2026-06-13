# NetFlix Recommender

NetFlix Recommender is a Netflix-style movie recommendation and analytics app. It combines a trained recommendation engine, REST API endpoints, and a React dashboard so you can explore user history, similar titles, personalized suggestions, and dataset insights from one place.

This repository is a renamed local clone and the documentation below reflects the new project identity.

---

## What It Does

- Recommends movies for a given user using a matrix-factorization model.
- Falls back to popularity-based recommendations for new or sparse users.
- Explains recommendations using item similarity from a KNN model.
- Lets you search titles and browse similar movies through the API.
- Exposes dataset statistics that power the frontend analytics view.
- Includes notebooks for data preparation, model comparison, and explainability.

---

## High-Level Flow

```mermaid
graph TD
   A[Raw Netflix Prize files in dataset/] --> B[scripts/prepare_data.py]
   B --> C[data/processed/ratings_subset.csv]
   B --> D[data/processed/movies_subset.csv]

   C --> E[notebooks/2_model_development_and_comparison.ipynb]
   D --> E
   E --> F[backend/models/svd_model.pkl]
   E --> G[backend/models/knn_model.pkl]
   E --> H[backend/models/movies_meta.pkl]

   F --> I[backend/main.py]
   G --> I
   H --> I
   I --> J[frontend/src/App.jsx]
   J --> K[Interactive dashboard]
```

---

## Repository Layout

```
NetFlix Recommender/
├── backend/
│   ├── main.py
│   └── recommender.py
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.jsx
│   └── package.json
├── notebooks/
│   ├── 1_exploratory_data_analysis.ipynb
│   ├── 2_model_development_and_comparison.ipynb
│   └── 3_recommendation_and_explainability.ipynb
├── scripts/
│   └── prepare_data.py
└── README.md
```

---

## Requirements

- Python 3.10 or newer
- Node.js 18 or newer
- The Netflix Prize raw files placed in `dataset/`
- The raw folder should include at least `combined_data_1.txt` and `movie_titles.csv`

If you want to rerun the notebooks or regenerate model artifacts, install the Python packages used by the app and notebooks:

```bash
pip install fastapi uvicorn pandas numpy scikit-surprise jupyter nbconvert matplotlib seaborn
```

---

## Setup

### 1. Prepare the Data

Place the raw Netflix Prize files in a local `dataset/` folder, then run:

```bash
python scripts/prepare_data.py
```

This creates the filtered outputs in `data/processed/`, which are used by the backend and notebooks.

### 2. Generate or Refresh Model Artifacts

Run the notebooks in order if you need to rebuild the trained models and plots:

```bash
jupyter nbconvert --to notebook --execute --inplace notebooks/1_exploratory_data_analysis.ipynb
jupyter nbconvert --to notebook --execute --inplace notebooks/2_model_development_and_comparison.ipynb
jupyter nbconvert --to notebook --execute --inplace notebooks/3_recommendation_and_explainability.ipynb
```

The backend expects the serialized model files in `backend/models/`.

### 3. Start the Backend

```bash
cd backend
python main.py
```

The API runs at `http://127.0.0.1:8000` and the interactive docs are available at `http://127.0.0.1:8000/docs`.

### 4. Start the Frontend

```bash
cd frontend
npm install
npm run dev
```

Open the local Vite URL shown in the terminal, usually `http://localhost:5173`.

---

## API Endpoints

- `GET /` - health/status message
- `GET /api/stats` - dataset metrics and model summary
- `GET /api/users` - sample users for the UI
- `GET /api/users/{user_id}/history` - rating history for a user
- `GET /api/users/{user_id}/recommendations` - personalized movie recommendations
- `GET /api/movies/search?q=title` - title search
- `GET /api/movies/{movie_id}/similar` - similar movies for a title

---

## Notes

- The project is designed to work with precomputed data and model artifacts. If those files are missing, the backend will not start correctly.
- The recommendation engine uses SVD for ranking and KNN similarity for explanations.
- The frontend reads from the backend API and visualizes recommendation and dataset data.
