<p align="center"><a href="https://pearls-aqi.vercel.app"><img src="assets/readme/hero.svg" width="100%" alt="Pearls AQI: three-day air quality forecasts for Islamabad"/></a></p>

<p align="center">
  <a href="https://pearls-aqi.vercel.app/dashboard"><img src="assets/readme/b-demo.svg" width="23%" alt="Live dashboard"/></a>
  <a href="https://aqi-predictor-api-cuec.onrender.com/docs"><img src="assets/readme/b-api.svg" width="23%" alt="API docs"/></a>
  <a href="documentation/Pearls_AQI_Predictor_Final_Internship_Report.pdf"><img src="assets/readme/b-report.svg" width="23%" alt="Final report"/></a>
</p>

<p align="center"><a href="https://pearls-aqi.vercel.app"><img src="assets/readme/stats.svg" width="100%" alt="72 hour horizon, 4 model types, hourly ingestion, daily retraining"/></a></p>

<br/>

<h3><a href="#readme"><img src="assets/readme/s-overview.svg" width="100%" alt="Overview"/></a></h3>

Pearls AQI forecasts Islamabad's air quality one, two and three days ahead. I built it as my 10Pearls data science internship project, and as a working product rather than a notebook: it collects its own data, retrains itself, picks the best model per horizon and serves the forecast to a live dashboard.

<p align="center">
  <img src="assets/readme/frontend-landing.png" width="49%" alt="Landing page"/>
  <img src="assets/readme/frontend-dashboard.png" width="49%" alt="Forecast dashboard"/>
</p>

<p align="center">
  <img src="assets/readme/frontend-methodology.png" width="49%" alt="Methodology page"/>
  <img src="assets/readme/eda-daily-aqi-trend.png" width="49%" alt="Daily AQI trend"/>
</p>


<br/>

<h3><a href="#readme"><img src="assets/readme/s-flow.svg" width="100%" alt="MLOps pipeline"/></a></h3>

<p align="center"><a href="#readme"><img src="assets/readme/flow.svg" width="100%" alt="Open-Meteo to features to MongoDB to training to FastAPI to Next.js"/></a></p>

<br/>

<h3><a href="#readme"><img src="assets/readme/s-results.svg" width="100%" alt="Results"/></a></h3>

Every training run compares Ridge, Random Forest, Gradient Boosting and an MLP, then promotes a champion for each horizon. This is the June 2026 snapshot:

| Horizon | Champion | RMSE | MAE | R2 |
|---|---|---:|---:|---:|
| Day +1 | Ridge | 12.19 | 8.88 | 0.507 |
| Day +2 | Random Forest | 22.24 | 16.54 | -0.673 |
| Day +3 | Random Forest | 24.10 | 17.45 | -0.973 |

Day +1 is useful. A negative R2 means days +2 and +3 still do worse than predicting the average, so treat them as experimental. More history in the feature store is the next step.

<br/>

<h3><a href="#readme"><img src="assets/readme/s-auto.svg" width="100%" alt="Automation"/></a></h3>

| Workflow | Schedule | Job |
|---|---|---|
| [`feature-pipeline.yml`](.github/workflows/feature-pipeline.yml) | Hourly, with a backup trigger | Fetch, engineer and store features without duplicates |
| [`training-pipeline.yml`](.github/workflows/training-pipeline.yml) | Daily, with catch-up runs | Train, evaluate, register and predict |
| [`manual-recovery.yml`](.github/workflows/manual-recovery.yml) | On demand | Recover from a skipped run |

<br/>

<h3><a href="#readme"><img src="assets/readme/s-stack.svg" width="100%" alt="Tech stack"/></a></h3>

<p align="center"><a href="#readme"><img src="assets/readme/stack.svg" width="100%" alt="Python, scikit-learn, Pandas, MongoDB, FastAPI, GitHub Actions, Next.js 14, Vercel"/></a></p>

<br/>

<h3><a href="#readme"><img src="assets/readme/s-start.svg" width="100%" alt="Quick start"/></a></h3>

**Backend**

```bash
cd backend
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env        # then set MONGODB_URI
uvicorn app.api:app --reload --port 8000
```

**Frontend**

```bash
cd frontend
npm install
cp .env.local.example .env.local
npm run dev
```

`NEXT_PUBLIC_API_BASE_URL` points at the deployed API by default. Change it to `http://localhost:8000` to use your own backend.

| Endpoint | Returns |
|---|---|
| `GET /predict` | The three-day forecast |
| `GET /metrics/latest` | Latest model metrics |
| `GET /models/latest` | Current champions |
| `GET /quality/latest` | Latest data quality audit |
| `GET /pipeline/health` | Pipeline status |

<br/>

<h3><a href="#readme"><img src="assets/readme/s-evidence.svg" width="100%" alt="Evidence"/></a></h3>

<details>
<summary><b>MongoDB Atlas</b></summary>
<br/>

<p align="center">
  <img src="assets/readme/atlas-collections.png" width="49%" alt="Atlas collections"/>
  <img src="assets/readme/atlas-features-v1.png" width="49%" alt="Atlas features v1"/>
</p>

<p align="center">
  <img src="assets/readme/atlas-model-registry.png" width="49%" alt="Atlas model registry"/>
  <img src="assets/readme/atlas-model-metrics.png" width="49%" alt="Atlas model metrics"/>
</p>

<p align="center">
  <img src="assets/readme/atlas-predictions.png" width="49%" alt="Atlas predictions"/>
  <img src="assets/readme/atlas-quality-audits.png" width="49%" alt="Atlas quality audits"/>
</p>

<p align="center">
  <img src="assets/readme/atlas-pipeline-runs.png" width="98%" alt="Atlas pipeline runs"/>
</p>


</details>

<details>
<summary><b>GitHub Actions</b></summary>
<br/>

<p align="center">
  <img src="assets/readme/github-actions-green.png" width="49%" alt="Passing runs"/>
  <img src="assets/readme/github-feature-pipeline-runs.png" width="49%" alt="Feature pipeline runs"/>
</p>

<p align="center">
  <img src="assets/readme/github-training-pipeline-runs.png" width="98%" alt="Training pipeline runs"/>
</p>


</details>

<details>
<summary><b>Deployments and API</b></summary>
<br/>

<p align="center">
  <img src="assets/readme/render-service.png" width="49%" alt="Render service"/>
  <img src="assets/readme/render-events.png" width="49%" alt="Render events"/>
</p>

<p align="center">
  <img src="assets/readme/vercel-deployment.png" width="49%" alt="Vercel deployment"/>
  <img src="assets/readme/vercel-logs.png" width="49%" alt="Vercel logs"/>
</p>

<p align="center">
  <img src="assets/readme/backend-fastapi-docs.png" width="49%" alt="FastAPI docs"/>
  <img src="assets/readme/backend-api-evidence.png" width="49%" alt="API evidence"/>
</p>

<p align="center">
  <img src="assets/readme/local-artifact-evidence.png" width="49%" alt="Local artifacts"/>
  <img src="assets/readme/candidate-portal-submission.png" width="49%" alt="Portal submission"/>
</p>


</details>


<br/>

<p align="center"><a href="https://github.com/codewithsalty"><img src="assets/readme/footer.svg" width="100%" alt="Built by Salman Khan"/></a></p>

<p align="center">
  <a href="https://github.com/codewithsalty">GitHub</a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/s4lmankhan">LinkedIn</a> &nbsp;·&nbsp; <a href="https://salman-khan.dev">Portfolio</a> &nbsp;·&nbsp; <a href="mailto:codewithsalty@gmail.com">Email</a>
</p>
