# AI Tutor

AI Tutor is a learning project with a React frontend, a small FastAPI backend, and standalone experiments with generative AI, tokenization, and transformer models.

> The frontend is currently a prototype. It is not connected to the backend, and its sign-in, registration, profile, and learning-progress screens do not use live data.

## Project structure

```text
backend/
  main.py                 FastAPI demo API
  LLMDemo.py              Standalone Gemini question-and-answer demo
  tokenization/           Tokenization experiments and sample data
  transformerdemo/        Transformer and model experiments
frontend/
  genai-frontend/         React and Vite application
requirements.txt          Python dependencies
```

## Prerequisites

- Python and pip
- Node.js 20.19+ or 22.12+, and npm

## Run the frontend

From the repository root, open a terminal and run:

```powershell
Set-Location frontend\genai-frontend
npm ci
npm run dev
```

Open the local address printed by Vite. Run these optional checks from the same directory:

```powershell
npm run lint
npm run build
```

Install frontend dependencies only in `frontend\genai-frontend`.

## Run the backend

Open a second terminal at the repository root:

```powershell
Set-Location backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r ..\requirements.txt
python main.py
```

The API listens on `http://127.0.0.1:2027`. Interactive API documentation is available at `http://127.0.0.1:2027/docs`.

### Demo API routes

| Route | Description |
| --- | --- |
| `GET /` | Welcome message |
| `GET /demo` | Demo message |
| `GET /ask` | Static sample question and answer |
| `GET /student` | Sample student record |
| `GET /students` | Sample list of student records |

These are example endpoints; `/ask` does not call a language model.

## Run the Gemini demo

`backend\LLMDemo.py` is a separate command-line example. Set `GEMINI_API_KEY` in `backend\.env`, then run it from the `backend` directory:

```powershell
python LLMDemo.py
```

Keep API keys private and do not commit them to the repository.

## Frontend pages

The frontend includes a public landing page and registration/sign-in previews, learner pages for home, topics, progress, and profile, and administrator pages for learner records, topics, progress, and profile. Learner-management changes are held in browser memory and reset on refresh.

## Development notes

- The frontend and backend currently run independently; no API integration is configured.
- The frontend install manifest and lockfile are in `frontend\genai-frontend`.
- Python packages for the project are listed in the repository-root `requirements.txt`.
- Local virtual environments, `node_modules`, and environment files are ignored by Git.
