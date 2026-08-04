# Voxora AI Voice Agent — Frontend

The Voxora web application provides a browser-based interface for AI voice agents, business analytics, menu and order management, appointment scheduling, and administrator access.

It is built with Next.js, TypeScript, React, and Tailwind CSS, and connects to the Django backend in `../../Backened/Voxora-Ai-Backend`.

## Features

- Voice-agent selection for healthcare and restaurant use cases
- Live browser voice conversations over WebSocket
- Dashboard for orders, calls, appointments, and analytics
- Menu and category management
- Appointment scheduling and email notifications
- WhatsApp chat links and optional Google Analytics integration

## Requirements

- Node.js 20 or later
- npm
- A running Voxora backend (required for API and WebSocket features)

## Setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create `.env.local` in this directory. The first two variables are needed to connect to a local backend:

   ```env
   NEXT_PUBLIC_API_URL=http://localhost:8000
   NEXT_PUBLIC_WS_BASE_URL=ws://localhost:8000
   NEXT_PUBLIC_APP_URL=http://localhost:3000

   # Optional integrations
   NEXT_PUBLIC_WHATSAPP_NUMBER=
   NEXT_PUBLIC_GA_ID=
   DATABASE_URL=

   # Dashboard login
   VOXORA_ADMIN_PROFILE=
   VOXORA_ADMIN_PASSWORD=

   # SMTP email notifications
   EMAIL_HOST=
   EMAIL_PORT=587
   EMAIL_USER=
   EMAIL_PASS=
   EMAIL_FROM=
   ```

3. Start the development server:

   ```bash
   npm run dev
   ```

4. Open `http://localhost:3000`.

## Available commands

```bash
npm run dev      # Start the development server
npm run build    # Create a production build
npm run start    # Run the production build
npm run lint     # Run ESLint
```

## Main routes

| Route | Purpose |
| --- | --- |
| `/` | Landing page |
| `/agent` | Select and talk to a voice agent |
| `/dashboard` | Orders, calls, appointments, menu, and analytics |
| `/login` | Dashboard sign-in |

## Backend connection

The application calls the backend using `NEXT_PUBLIC_API_URL`. For local development, use `http://localhost:8000`. Browser voice sessions use `NEXT_PUBLIC_WS_BASE_URL`, normally `ws://localhost:8000`, and connect to endpoints such as `/ws/voice/healthcare/` and `/ws/voice/restaurant/`.

See the [backend README](../../Backened/Voxora-Ai-Backend/README.md) for backend setup and integration credentials.
