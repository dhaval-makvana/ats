# 🧠 ATS Monorepo

An enterprise-grade Applicant Tracking System (ATS) built using a scalable architecture with modern tooling.

## 🏗️ Monorepo Structure

This project uses **Turborepo** to manage multiple apps and packages:

apps/
web/ → Next.js frontend
api/ → NestJS microservice (acts as a backend facade)
packages/
(optional shared packages in future)

markdown
Copy
Edit

## 🧰 Tech Stack

- **Monorepo Tooling:** Turborepo
- **Package Manager:** pnpm
- **Frontend:** Next.js 15
- **Backend:** NestJS 10
- **Auth & DB (Temporary):** Firebase
- **Build Tools:** TypeScript, Turbo tasks
- **Linting & Formatting:** ESLint, Prettier
- **Dev Tools:** .env files, custom aliasing

## ⚙️ Features

- Modular architecture with apps and packages
- Frontend-backend separation with API communication
- Environment variable support
- Ready for Firebase integration
- Easily swappable backend (replace Firebase later)
- Port-specific development setup (Next.js on 3000, NestJS on 3001)
- Git-ready structure with `.gitignore` and README

## 🌱 Environment Variables

Each app has its own environment config using `.env.local`.

### `apps/web/.env.example`

```env
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_API_BASE_URL=http://localhost:3001
apps/api/.env.example
env
Copy
Edit
FIREBASE_PROJECT_ID=
FIREBASE_CLIENT_EMAIL=
FIREBASE_PRIVATE_KEY=
PORT=3001
📦 Scripts & Commands
Root (Monorepo)
bash
Copy
Edit
pnpm install        # Installs dependencies
pnpm dev            # Starts both apps (web + api)
pnpm build          # Builds both apps
Web (Next.js)
bash
Copy
Edit
cd apps/web

pnpm dev            # Runs Next.js frontend on port 3000
pnpm build          # Builds Next.js app
API (NestJS)
bash
Copy
Edit
cd apps/api

pnpm dev            # Runs NestJS backend on port 3001
pnpm build          # Compiles to dist/
🧪 Linting & Formatting
bash
Copy
Edit
pnpm lint           # Lint all packages and apps
pnpm format         # Format code using Prettier
🧱 Architecture Philosophy
We follow a scalable, maintainable, and decoupled architecture for enterprise use cases:

Apps are isolated and manage their own configurations

Future support for shared UI/components/services

Backend microservices can evolve independently

Firebase is used temporarily and can be swapped

🚧 To-Do Next
Set up Firebase admin SDK in backend

Connect Firestore or another DB (if replacing Firebase)

Add Auth guard/middleware in API

Add proper logging and error handling

Create reusable shared packages (e.g. UI components, types)
```
