# Brainrot Fusion Webapp - Render Ready

## Local test
```bash
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000
```
Open: http://127.0.0.1:8000

## Render deploy
Upload these files to GitHub, then create a Render Web Service from the repo.

Manual settings if needed:
- Build Command: `pip install -r requirements.txt`
- Start Command: `uvicorn main:app --host 0.0.0.0 --port $PORT`

Optional Environment Variables:
- `IMAGE_PROVIDER=openai`
- `OPENAI_API_KEY=...`
- `OPENAI_IMAGE_MODEL=gpt-image-1`

Without OpenAI key, it uses Pollinations server-side.
