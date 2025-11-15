weather-mlops-demo/
├─ api/ # FastAPI real-time prediction service
│ ├─ app/
│ │ ├─ main.py # FastAPI entrypoint (incl. /predict)
│ │ ├─ routers/ # Route modules, e.g. health, predict
│ │ ├─ models/ # Pydantic schemas (request/response)
│ │ ├─ core/ # config, logging, settings
│ │ └─ services/ # logic to load model, run inference
│ ├─ tests/ # unit/integration tests for the API
│ ├─ requirements.txt
│ └─ Dockerfile
│
├─ trainer/ # Offline training pipeline (XGBoost/LSTM)
│ ├─ pipelines/
│ │ ├─ train_xgboost.py # main training script for XGBoost
│ │ └─ train_lstm.py # (optional) time-series model
│ ├─ data_prep/
│ │ ├─ fetch_noaa.py # download/refresh weather data
│ │ └─ build_features.py # feature engineering, splitting
│ ├─ config/
│ │ └─ training_config.yaml
│ ├─ tests/
│ ├─ requirements.txt
│ └─ Dockerfile # trainer runs as a containerized job
│
├─ models/ # Versioned model artifacts & metadata
│ ├─ latest/
│ │ ├─ model.pkl
│ │ ├─ feature_metadata.json
│ │ └─ metrics.json
│ └─ archive/
│ └─ ... # older models by timestamp/hash
│
├─ data/ # Local-only data (for demo)
│ ├─ raw/
│ └─ processed/
│ # (generally gitignored except maybe small sample CSVs)
│
├─ monitoring/ # Monitoring + Grafana config
│ ├─ grafana/
│ │ ├─ dashboards/
│ │ │ └─ weather-ml.json # dashboard definition
│ │ └─ provisioning/
│ └─ README.md
│
├─ infra/
│ ├─ docker/
│ │ └─ docker-compose.yml # one-command local demo
│ ├─ aws/
│ │ ├─ terraform/ # optional: ECS/ECR/RDS modules
│ │ └─ README.md # how to deploy same containers to AWS
│ └─ k8s/ # (optional) manifests if you want k8s later
│
├─ notebooks/
│ ├─ 01_exploration.ipynb # data EDA, sanity checks
│ └─ 02_feature_ideas.ipynb
│
├─ scripts/
│ ├─ run_local_api.sh
│ ├─ run_local_trainer.sh
│ └─ seed_example_data.py
│
├─ .github/
│ └─ workflows/
│ ├─ ci-api.yml # lint/test/build API image
│ ├─ ci-trainer.yml # lint/test trainer code
│ └─ cd-images.yml # (optional) push images to ECR/Docker Hub
│
├─ .env.example # shared env vars template
├─ .gitignore
├─ README.md
└─ Makefile # convenience targets: make test, make up, etc.
