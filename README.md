# CareerPilot AI — Streamlit

Your Personal AI Career Guide. This is an independent, single-process Streamlit app. The original CareerPilotAI project and its database are not used or modified.

## Features

- AI career guidance from the existing seven-path catalog
- Degree and field selection from catalog study areas
- Beginner, intermediate, and advanced career roadmaps
- PDF and DOCX CV text extraction and analysis
- Catalog-based skill gap recommendations
- Profile-aware conversational career assistant

The app uses Groq (`openai/gpt-oss-20b`) when a key is configured. If the key is missing or the API fails, each feature labels its local catalog-based fallback. Profile and chat data are stored in `careerpilot.db` beside `app.py`.

## Local run

Python 3.10+ is recommended.

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:GROQ_API_KEY="your-key" # optional; alternatively use Streamlit secrets
streamlit run app.py
```

Alternatively add `GROQ_API_KEY=your-key` to a project-local `.env`, or copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml` and set `GROQ_API_KEY`. Both real secret files are gitignored. Streamlit secrets and the process environment take precedence over `.env`.

## Streamlit Community Cloud

1. Push this folder as its own repository (or select it as the app root).
2. Set the main file path to `app.py` and install from `requirements.txt`.
3. In the app's **Settings → Secrets**, add `GROQ_API_KEY = "your-key"`.
4. Deploy. Local SQLite is ephemeral on most hosted runtimes; this app is intended for local/student use and does not promise durable hosted storage.

No separate API server, frontend build, or deployment is required.
