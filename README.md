# Doc Review AI

An internal tool for AI-assisted document review, built on top of the Anthropic Claude API.

## Features

1. **Upload a document for AI review** — the AI reviews it using a selected skill's instructions and any relevant knowledge it has learned.
2. **Upload a document for the AI to learn** — chunked, embedded locally, and used as retrieval context (RAG) for reviews and chat.
3. **Ask AI** — chat interface that answers questions grounded in what it has learned, using a selected skill.
4. **Skills** — admins define named "skills" (system prompts) that shape how the AI reviews or answers, e.g. "Contract Risk Reviewer".
5. **Login & user management** — JWT-based auth; the first registered user automatically becomes ADMIN. Admins can promote/demote/remove users.

## Architecture

- **Backend**: NestJS (Node/TypeScript) + Prisma + PostgreSQL
- **Embeddings**: local, offline, via `@xenova/transformers` (`all-MiniLM-L6-v2`) — no external API cost, works without internet after first model download
- **AI responses**: Anthropic Claude API (`@anthropic-ai/sdk`)
- **Frontend**: React + Vite + Tailwind CSS
- **File storage**: local disk volume (`/app/uploads`), swappable for S3-compatible storage later
- **Auth**: JWT, roles `ADMIN` / `USER`

## Running locally with Docker Compose

1. Copy the env file and fill in your Anthropic API key:
   ```bash
   cp .env.example .env
   # edit .env and set ANTHROPIC_API_KEY, JWT_SECRET
   ```

2. Build and start everything:
   ```bash
   docker compose up --build
   ```

3. Open the app:
   - Frontend: http://localhost:8080
   - Backend API: http://localhost:3000/api

4. Register the first account in the UI — it automatically becomes an **ADMIN**.
5. As admin, go to **Skills** and add at least one skill (e.g. "General Reviewer") with instructions.
6. Upload a document under **Documents → Upload knowledge document** to give the AI something to learn from.
7. Upload a document under **Documents → Upload document to review** to get an AI review.
8. Use **Ask AI** to chat, grounded in what's been uploaded.

Notes:
- First run downloads the local embedding model (~90MB) inside the backend container — this can take a minute the first time.
- Prisma migrations run automatically when the backend container starts (`prisma migrate deploy`). Since this is a fresh schema, run the initial migration once:
  ```bash
  docker compose exec backend npx prisma migrate dev --name init
  ```
  (Do this once after the first `docker compose up`, then subsequent restarts use `migrate deploy` automatically.)

## Running without Docker (pure local dev)

Backend:
```bash
cd backend
npm install
cp .env.example .env   # point DATABASE_URL at a local Postgres instance
npx prisma migrate dev --name init
npm run start:dev
```

Frontend:
```bash
cd frontend
npm install
cp .env.example .env   # VITE_API_URL=http://localhost:3000/api
npm run dev
```

## Deploying to Kubernetes

Manifests are in `k8s/`. They assume you build and push (or load) two images:
- `doc-review-ai-backend:latest`
- `doc-review-ai-frontend:latest`

Steps:

```bash
# Build images
docker build -t doc-review-ai-backend:latest ./backend
docker build -t doc-review-ai-frontend:latest ./frontend \
  --build-arg VITE_API_URL=/api

# If using a local cluster like kind/minikube, load images into it, e.g.:
kind load docker-image doc-review-ai-backend:latest
kind load docker-image doc-review-ai-frontend:latest
# or: minikube image load doc-review-ai-backend:latest

# Create namespace + secrets
kubectl apply -f k8s/00-namespace.yaml
cp k8s/01-secrets.example.yaml k8s/01-secrets.yaml
# edit k8s/01-secrets.yaml with real values, then:
kubectl apply -f k8s/01-secrets.yaml

# Deploy everything else
kubectl apply -f k8s/02-postgres.yaml
kubectl apply -f k8s/03-uploads-pvc.yaml
kubectl apply -f k8s/04-backend.yaml
kubectl apply -f k8s/05-frontend.yaml
kubectl apply -f k8s/06-ingress.yaml   # requires an ingress controller
```

Run the initial Prisma migration once against the cluster's Postgres (e.g. via `kubectl exec` into a backend pod):
```bash
kubectl -n doc-review-ai exec -it deploy/backend -- npx prisma migrate deploy
```

Add `docreview.local` (or whatever host you set in `06-ingress.yaml`) to your `/etc/hosts` pointing at your ingress controller's IP, then visit it in a browser.

## Adding AI skills

Skills are just named system prompts stored in the database, managed entirely from the **Skills** page by admins — no code changes or redeploys needed to add a new reviewing capability. Later, if you want deeper "skills" (e.g. calling external tools, structured output formats, multi-step workflows), the `chat` and `documents` services are the place to extend — happy to help design that once the core app is running for you.

## Security notes for a local-server deployment

- Change `JWT_SECRET` and the Postgres password before exposing this beyond your machine.
- The uploads volume and Postgres volume both persist data — back them up if this becomes anything more than a scratch environment.
- Consider putting the Kubernetes ingress behind your organization's existing auth/VPN if it will be reachable beyond localhost.
