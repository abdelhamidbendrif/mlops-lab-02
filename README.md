# MLOps Lab 01 — Churn API

Mini-projet pédagogique : préparation de données synthétiques, entraînement, évaluation, registre local de modèles, API FastAPI, détection de dérive et rollback.

## Installation (PowerShell)

Python 3.12 a été utilisé pour ce lab.

```powershell
python -m venv venv_mlops
.\venv_mlops\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

## Pipeline

```powershell
python src/generate_data.py
python src/prepare_data.py
python src/train.py --version v1
python src/evaluate.py
python src/register.py --gate-f1 0.70
python -m uvicorn src.api:app --reload
```

Ouvrir http://127.0.0.1:8000/docs et envoyer une requête POST /predict :

```json
{
  "tenure_months": 30,
  "num_complaints": 1,
  "avg_session_minutes": 35,
  "plan_type": "basic",
  "region": "EU",
  "request_id": "demo"
}
```

Dans un second terminal :

```powershell
.\venv_mlops\Scripts\python.exe src/monitor_drift.py
```

Le monitoring compare les moyennes des dernières requêtes aux statistiques d'entraînement. Une alerte est affichée si `abs(mean_prod - mean_train) / std_train >= 2.5`. Les logs locaux ne sont pas suivis par Git.

## Versionnement et rollback

```powershell
python src/train.py --version v2
python src/evaluate.py
python src/register.py --gate-f1 0.70
python src/rollback.py
```

Le gate exige un F1 au moins égal au seuil et strictement supérieur à la baseline. Le rollback restaure une version acceptée et ses métadonnées/statistiques sans réentraînement.

## Structure

- `src/` : scripts du projet.
- `data/` : données synthétiques et splits train/validation/test.
- `models/` : pipelines scikit-learn sauvegardés.
- `registry/` : historique, candidat et modèle actif.
- `reports/` : métriques de test.
- `logs/` : créé lors des prédictions.

## Limites connues

Le seuil sélectionné sur validation est enregistré dans la registry, mais l'API actuelle utilise un seuil fixe de 0.5. Il faut synchroniser ces seuils avant un déploiement réel. Le monitoring de moyennes est une démonstration simple, pas une preuve de dégradation de performance. Charger uniquement des fichiers joblib de confiance.
