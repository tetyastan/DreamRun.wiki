# Deployment Guide

DreamRun is provided as a template engine. Turning it into a commercial product is a deliberate, documented process. Please observe the following recommendations before deployment to a closed production environment.

## Production Configuration

1. **CORS Configuration:**
   In `backend/app.py`, update `allow_origins=["*"]` to explicitly list your production frontend domains.
2. **Session Storage:**
   By default, `SESSIONS` in `config.py` is an in-memory dictionary, meaning state resets on server restart. Replace it with Redis or a database for persistence.
3. **Rate Limiting:**
   Adjust `MINIMUM_READ_TIME` and `MINIMUM_CHOICE_DELAY` based on your network to prevent abuse.
4. **Static Assets:**
   While FastAPI's `StaticFiles` is fine for development, use a CDN or a reverse proxy like Nginx for production asset delivery.
5. **Security & HTTPS:**
   - The Web Audio API needs a secure context (HTTPS).
   - Use Docker or a dedicated unprivileged user to sandbox the backend, as `[python]` blocks execute with server-level privileges.

## Building the Frontend
```bash
cd frontend
npm run build
```
The output in `frontend/build/` should be served by a static web server (e.g., Nginx, Caddy, S3).
