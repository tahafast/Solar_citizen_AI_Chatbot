# Groq FastAPI Chatbot

A modular Python backend using FastAPI that implements a chatbot powered by Groq's lightning-fast LLM API, with a minimal web UI.

## Features
- Modular FastAPI app structure (routers, services, schemas, core config/logger)
- Groq integration via `groq` client (uses `llama3-8b-8192` by default)
- Minimal HTML/JS UI served by FastAPI (no frontend build step)
- Environment-based configuration using `pydantic-settings`
- Ready for local dev or Docker

## Requirements
- Python 3.10+
- A Groq API key (free tier available)
- Optional: Docker and Docker Compose

## Quickstart

1) Clone this repository (or copy the folder) and enter it

```bash
cd groq-fastapi-chatbot
```

2) Create and populate `.env`

```bash
cp .env.example .env
# Edit .env and set GROQ_API_KEY=your_key_here
```

3) Create a virtual environment and install dependencies

```bash
python -m venv .venv
# Windows PowerShell
. .venv/Scripts/Activate.ps1
# macOS/Linux
# source .venv/bin/activate

pip install -r requirements.txt
```

4) Run the server

```bash
uvicorn app.main:app --reload
```

Open `http://127.0.0.1:8000` in your browser.

## Project Structure

```
app/
  api/
    routes/
      chat.py
  core/
    config.py
    logger.py
  schemas/
    chat.py
  services/
    gemini_service.py  # Now contains Groq service
  web/
    static/
      app.js
      styles.css
    templates/
      index.html
  main.py
.env.example
requirements.txt
```

## Environment Variables
- `GROQ_API_KEY`: Your Groq API key from https://console.groq.com/keys
- `GROQ_MODEL_NAME` (optional): Defaults to `llama3-8b-8192`. Other options: `llama3-70b-8192`, `mixtral-8x7b-32768`
- `APP_NAME` (optional): App title.
- `APP_DEBUG` (optional): `true` or `false`, default `true`.

## Docker (optional)

```bash
docker build -t groq-fastapi-chatbot .
docker run -p 8000:8000 --env-file .env groq-fastapi-chatbot
```

## Creating a GitHub Repository

Option A: Using GitHub CLI (`gh`)

```bash
git init
git add .
git commit -m "feat: initial scaffold for Groq FastAPI chatbot"
gh repo create groq-fastapi-chatbot --public --source . --remote origin --push
```

Option B: Manually
- Create a new repo on GitHub named `groq-fastapi-chatbot`
- Then run:

```bash
git init
git remote add origin https://github.com/<your-username>/groq-fastapi-chatbot.git
git add .
git commit -m "feat: initial scaffold for Groq FastAPI chatbot"
git branch -M main
git push -u origin main
```

## Getting Your Groq API Key

1. Visit https://console.groq.com/keys
2. Sign up/Login with your Google or GitHub account
3. Click "Create API Key"
4. Copy the key and add it to your `.env` file

## Available Models

- `llama3-8b-8192` (default) - Fast and efficient
- `llama3-70b-8192` - More capable, slower
- `mixtral-8x7b-32768` - Good balance of speed and capability

## Notes
- Groq offers extremely fast inference speeds (often 100+ tokens/second)
- Free tier includes generous rate limits
- For production, set `APP_DEBUG=false` and run behind a proper ASGI server. 