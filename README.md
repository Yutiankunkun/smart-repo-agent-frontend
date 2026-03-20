# Smart Repo Agent Frontend

A practice project — React + Tailwind CSS frontend for student management and AI meeting assistant.

> **Note:** This frontend was built with vibe coding.

## Tech Stack

- React 18+
- Tailwind CSS
- React Router
- Axios

## Development

```bash
npm install
npm run dev
```

Runs at http://localhost:5173 by default.

## API base URL

By default the app calls `http://localhost:8000`. For production builds behind Nginx (Docker / EC2), the API is served under the same origin at `/api`; the Docker image sets `VITE_API_BASE_URL=/api` at build time.

To override locally, create `.env` (or `.env.local):

```env
VITE_API_BASE_URL=http://localhost:8000
```

Use a relative path when the API is on the same host under `/api`:

```env
VITE_API_BASE_URL=/api
```

## Build

```bash
npm run build
```

## Docker & EC2 (full stack)

The parent repository runs the UI and API with **Docker Compose** and **Nginx** on port **8080**. From the repo root:

```bash
docker compose up -d --build
```

Then open `http://<your-host>:8080`. No separate CORS setup is required for the browser when using this layout.

## Features

- **Student Management**: CRUD for students, teacher filter
- **Teacher Management**: CRUD for teachers (separate tab)
- **AI Chat**: Conversation with AI meeting assistant, with collapsible tool execution display