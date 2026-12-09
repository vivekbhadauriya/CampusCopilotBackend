# CampusCopilot Backend

FastAPI backend for **CampusCopilot**, combining deterministic local FAQ/food lookup with LangChain LLM orchestration (`Mixtral-8x7B` via HuggingFaceHub) and async SQLite persistence via SQLAlchemy.

Frontend repository: [`CampusCopilot`](https://github.com/vivekbhadauriya/CampusCopilot)

## API Endpoints
- `POST /api/chat/` — Hybrid query router: checks local FAQ & campus food JSON datasets first, then falls back to multi-turn LangChain Mixtral-8x7B inference.
- `GET/POST/PATCH/DELETE /api/reminders/` — Async SQLAlchemy CRUD for academic & personal reminders.
- `GET /api/food/?q=...` — Campus food & nearby places search.
- `GET/POST /api/forms/` — Campus form templates and assistance endpoints.
- `GET /health` & `GET /model/status` — Service and LLM provider status checks.

## Local Setup

```bash
cd campuscopilot_backend
cp .env.example .env
pip install -r requirements.txt
python create_tables.py
uvicorn main:app --reload --port 8000
```
