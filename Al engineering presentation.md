# Doc Chat

Simple PDF upload → vector index → chat app.

## Quickstart (local)

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## Docker

```bash
docker build -t doc-chat .
docker run -p 8000:8000 -e OPENAI_API_KEY=your_key doc-chat
```
