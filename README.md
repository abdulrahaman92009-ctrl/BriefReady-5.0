# BriefReady 3.0

BriefReady turns client requests into evidence-backed project briefs. It separates **confirmed requirements**, **unclear requirements**, **vague wording**, and **missing decisions**, then creates clarification questions and an editable brief.

## Features
- Paste requests or upload supported documents and reference images.
- Groq-powered text and image analysis.
- Clear/confirmed, unclear, vague, and missing requirement identification.
- Context-based clarification questions.
- Editable and savable project brief with TXT/PDF export.
- AI chat workspace with image attachment and browser voice dictation.
- Member registration/sign-in and account-scoped project history.
- Administrator-only aggregate analytics dashboard.
- Dark/light appearance toggle and responsive interface.

## API key and independent features
`GROQ_API_KEY` is required for AI analysis, image understanding, and AI chat. It is **not** required for the dark/light appearance toggle, account registration/sign-in, project history access, editing/saving an existing brief, or displaying admin analytics. Admin analytics still requires an authenticated administrator account and database access.

Keep API keys out of GitHub. Configure `GROQ_API_KEY` as a Render environment variable. This project does not include Gmail integration.

## Local setup
1. Install Python 3.10+.
2. Run `pip install -r requirements.txt`.
3. Configure environment variables (see `.env.example`; the app reads environment variables and does not automatically load `.env`).
4. For local HTTP testing, set `COOKIE_SECURE=false`.
5. Run `python app.py` and open `http://127.0.0.1:5000`.

To create the first administrator, set `ADMIN_EMAIL` and `ADMIN_SETUP_TOKEN`, then register with that exact email and the setup code. Other accounts receive the member role.

## Render deployment
- Build: `pip install -r requirements.txt`
- Start: `gunicorn app:app --workers 2 --threads 4 --timeout 120`
- Configure `SECRET_KEY`, `GROQ_API_KEY`, `GROQ_MODEL`, `GROQ_VISION_MODEL`, `ADMIN_EMAIL`, `ADMIN_SETUP_TOKEN`, and `COOKIE_SECURE=true`.
- For persistent SQLite storage, attach a disk at `/var/data` and set `DB_PATH=/var/data/briefready.sqlite3`.

## Documentation
See [`docs/DOCUMENTATION_AND_ROADMAP.md`](docs/DOCUMENTATION_AND_ROADMAP.md) for full product documentation, API configuration, security notes, deployment guidance, and the development roadmap.

## Important security notes
Never commit real API keys, session secrets, or admin setup codes. Use HTTPS in production. Back up the SQLite database before deployments. This is a hackathon-ready foundation, not a security certification.
