# AI Scam Shield

Detect, explain and prevent digital scams. Paste a message, email or link and get a risk score,
the exact suspicious phrases, a plain-language explanation, and safe next steps.

## How it works
1. **Rule engine (browser, instant, private):** checks pressure tactics, threats, requests for OTPs or
   money, fake prizes and jobs, brand impersonation, and link tricks (IP hosts, shorteners, look-alike
   domains, odd endings). Produces the score and highlights.
2. **Gemini layer (backend, optional):** `POST /api/explain` asks Gemini 2.5 Flash on Vertex AI for a
   friendly summary and list of manipulation tactics. The message is passed as data, not instructions.
   If the backend is unavailable, the page still works with rules only.

## Run locally
```bash
pip install -r backend/requirements.txt
gcloud auth application-default login
export GOOGLE_CLOUD_PROJECT=your-project-id
uvicorn backend.main:app --reload --port 8080
```
Open http://localhost:8080. To try only the rule engine, open `frontend/index.html` directly.

## Deploy to Cloud Run
```bash
gcloud run deploy ai-scam-shield --source . --region us-central1 \
  --set-env-vars GOOGLE_CLOUD_PROJECT=your-project-id --allow-unauthenticated
```
Give the Cloud Run service account the **Vertex AI User** role.

## Project structure
```
frontend/index.html      UI and rule engine
backend/main.py          FastAPI + Gemini explanation endpoint
backend/requirements.txt
Dockerfile
.env.example
```

## Limits
Rule-based detection can miss new scam styles and can flag harmless text. Treat the score as guidance,
not proof. If you shared details or paid, contact your bank immediately. India: call 1930 or visit
cybercrime.gov.in.
