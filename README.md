# AI Business Command Center — Personal Edition

An Android-first Expo / React Native starter app with a FastAPI backend scaffold.
Initial workspace: Texline International.

## What is included
- Mobile dashboard with navigation to Overview, Agents, Content, Approvals, Calendar, Analytics, Shopify and Settings.
- Local demo data so the app can be explored immediately.
- Approval-first publishing workflow: content cannot be marked publish-ready until the owner approves it.
- FastAPI backend scaffold with health, content, approval and agent endpoints.
- PostgreSQL schema for brands, connected accounts, agents, content, approvals, publishing jobs and audit events.
- Docker Compose for API + PostgreSQL.
- Environment variable template and integration notes.

## Important
This is a runnable starter application, not a deployed production service. Social publishing, Shopify access, AI generation and analytics require developer credentials, OAuth setup, platform permissions and testing. Demo data is clearly labelled. No platform is connected by default, and no real post is published.

## Requirements
- Node.js LTS and npm
- Expo Go on Android for quick preview, or Android Studio for a development build
- Python 3.11+ (if running API without Docker), or Docker Desktop

## Run the mobile app
```bash
cd mobile
npm install
npx expo start
```
Scan the QR code using Expo Go. For a physical phone connecting to a local API, set `EXPO_PUBLIC_API_URL` to your computer's LAN IP, e.g. `http://192.168.1.10:8000`.

## Run the backend with Docker
From the project root:
```bash
cp .env.example .env
docker compose up --build
```
API docs: http://localhost:8000/docs
Health: http://localhost:8000/health

## Run backend without Docker
```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## Next production steps
1. Set up secure authentication and owner identity.
2. Configure HTTPS and encrypted secret storage.
3. Implement OAuth apps and platform-specific permissions.
4. Add actual AI provider adapters and budget enforcement.
5. Add background workers and durable scheduling.
6. Test approval state transitions and idempotent publishing.
7. Connect Shopify with minimum necessary scopes.
8. Add backups, monitoring, privacy controls and store review compliance.
