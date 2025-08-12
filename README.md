# Influence OS - LinkedIn Personal Branding AI Agent (Improved)
**Author:** Lakshay
**What this contains:** Improved MVP with a lightweight orchestration-style pipeline stubs, LinkedIn OAuth + posting module, image-generation hooks, scheduler, and a polished frontend skeleton.

## Quick start (demo)
1. Copy `backend/.env.example` to `backend/.env` and fill OPENAI_API_KEY and LinkedIn credentials if available.
2. From project root run: `docker-compose up --build`
3. Frontend: http://localhost:3000
4. Backend docs: http://localhost:8000/docs

Notes:
- LinkedIn posting code is implemented; to publish for real you need LinkedIn app credentials and `w_member_social` permission.
- a lightweight orchestration is referenced for orchestration; AI calls in `backend/app/ai_pipeline.py` use OpenAI directly.


Personal note: I built this as a demo — feel free to tweak prompts and add error handling.