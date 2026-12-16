# CareerPilot AI — Streamlit

Your Personal AI Career Guide. This is an independent, single-process Streamlit app. The original CareerPilotAI project and its database are not used or modified.

## Features

- AI career guidance from the existing seven-path catalog
- Degree and field selection from catalog study areas
- Beginner, intermediate, and advanced career roadmaps
- PDF and DOCX CV text extraction and analysis
- Catalog-based skill gap recommendations
- Profile-aware conversational career assistant

The app uses Groq (`openai/gpt-oss-20b`) when a key is configured. AI outputs are parsed and rendered as readable sections and cards; malformed output gets a friendly message or catalog fallback. All six features use only the currently authenticated user's Supabase profile. Profiles are stored in PostgreSQL behind Row Level Security (RLS). Chat history is temporary to the signed-in Streamlit session.

## Local run

Python 3.10+ is recommended.

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:GROQ_API_KEY="your-key" # optional; alternatively use Streamlit secrets
streamlit run app.py
```

Alternatively copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml` and set all three values. For local development, place the values from `.env.example` in `.env`. Both actual secret files are gitignored. Streamlit secrets and process environment take precedence over `.env`. Use only the Supabase publishable/anon key; the service-role key must never be configured in this app.

## Supabase Auth and private profiles

1. Create a Supabase project and enable email/password authentication. Set your email confirmation preference in Supabase Auth.
2. Run [`supabase/schema.sql`](supabase/schema.sql) in the Supabase SQL Editor. It creates `public.profiles`, references `auth.users(id)`, enables and forces RLS, and installs per-owner SELECT, INSERT, UPDATE, and DELETE policies.
3. Configure `SUPABASE_URL` and `SUPABASE_ANON_KEY` (the project's publishable/anon key), plus `GROQ_API_KEY`, in local `.env` or Streamlit Cloud **Settings → Secrets**.
4. Start the app. Users create individual email/password accounts, confirm email if required, log in, edit their own profile, and log out. Profile reads and writes are sent with the user's Supabase Auth session; PostgreSQL RLS checks `auth.uid() = user_id` on every row operation.

If Supabase configuration is missing or invalid, the app stops with a setup message. It does not fall back to the legacy shared SQLite profile. Existing `careerpilot.db` is left untouched and is not read by the app.

## Streamlit Community Cloud

1. Push this folder as its own repository (or select it as the app root).
2. Set the main file path to `app.py` and install from `requirements.txt`.
3. In the app's **Settings → Secrets**, add `GROQ_API_KEY`, `SUPABASE_URL`, and `SUPABASE_ANON_KEY`.
4. Deploy. Persistent profiles are stored in Supabase PostgreSQL.

No separate API server, frontend build, or deployment is required.
