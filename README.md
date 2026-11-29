### Personal Data Analysis for league of legend 

## 1. Team Members & Roles

| Name | Role | Responsibilities |
| :--- | :--- | :--- |
| **Insu Kim** | Team Leader | Data Collection, Backend Integration, FastAPI |
| **Jonghyun Kim** | Member | Machine Learning Pipeline, Feedback Engine |
| **Juhyun Lee** | Member | Personal Data Analysis, Frontend Support |
| **Hyunji Lee** | Member | Chatbot Development, RAG Implementation |
| **Junhyeok Baek** | Member | Frontend Development, Evaluation Criteria Design |

## 2. Introduction
The Problem: Raw game statistics (like kills, deaths, and CS) require users to figure out how to translate those numbers into actionable improvements on their own.   
The Solution: The project compares a player's data against others in the exact same tier and position to provide personalized improvement priorities based on their specific playstyle.   
Grounded Answers: When the system answers game-related questions, it finds and attaches official documentation as evidence.   
Project Scope: The creators clarify that they are not claiming to be the first to invent these features, but rather that this was the specific analytical gap they chose to tackle for this project.

## 3. Project Duration
* **September 10, 2026 – September 29, 2026**

## 4. My part: per-position playstyle clustering

This repository holds **only the part I built**. The full service lives in the team repository: [dlguswl8369-afk/lol-playstyle-analysis](https://github.com/dlguswl8369-afk/lol-playstyle-analysis). All four files sit in `playstyle/` because the notebook imports the helper modules from its own folder.

**Result:** 3 playstyles per position. Bootstrap stability (mean ARI over 5 resamples): TOP 0.955 · JUNGLE 0.968 · MID 0.958 · BOT 0.966 · SUPPORT 0.879. Silhouette is 0.20–0.24, so clusters overlap. The service reports a style with a confidence value instead of forcing a single label.

## 5. What I did

- **Cleaning:** removed games under 15 minutes, invalid positions, and `inf`/`NaN`/KDA edge cases; analyzed each position separately.
- **Separating style from skill:** a first version clustered all metrics at once, and clusters split into "good vs bad" players. I split features into style axes and performance axes and clustered style axes only. I used robust Z-scores (median/IQR, clipped at ±3), row-wise profile centering, and a regression that removes win and performance-level components from the style axes.
- **Choosing K:** compared K-Means with Gaussian Mixture Models. For K-Means, each K from 2 to 5 was scored on silhouette, smallest-cluster share and bootstrap ARI, because silhouette alone always picked K=2. The final model uses K=3 per position, which matches the three named styles per position.
- **Diagnostics:** per-game assignment margin, ambiguous-game rate, and a check that clusters do not separate by win rate (`playstyle/cluster_diagnostics.py`).
- **Serving artifact:** exported centroids and statistics to JSON so that inference runs in plain Python/NumPy without Spark (`playstyle_analyzer.py`, `playstyle_explain_v2.py`).

## 6. Files

| Path | What it does |
| --- | --- |
| `playstyle/04_ml_training_v8.py` | Databricks notebook: load, clean, robust Z, residualize, choose K, cluster, export `style_model.json` |
| `playstyle/cluster_diagnostics.py` | Cluster separation, assignment quality and skill-leak checks |
| `playstyle/playstyle_analyzer.py` | Assigns a player's recent games to a style from the exported JSON |
| `playstyle/playstyle_explain_v2.py` | Builds the evidence sentences and confidence for each style |

The notebook reads Silver tables from Azure Data Lake Gen2. The storage path is a placeholder (`BASE` in the notebook), and no data or trained artifact is included.

## 7. Limitations

- Clusters overlap (silhouette 0.20–0.24); the labels describe tendencies, not distinct player types.
- SUPPORT is the least stable position (worst bootstrap ARI 0.76).
- K=3 is fixed for labelling, not selected by the stability rule alone.

## 8. Credits

Data collection, feedback model, RAG and most of the frontend were built by teammates; see the team repository. Code here is copied from the team repository under its MIT License (`THIRD_PARTY_LICENSE`).
