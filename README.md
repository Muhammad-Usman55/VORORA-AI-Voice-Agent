# Voxora AI Voice Agent

Voxora AI is a full-stack platform for businesses that need AI-assisted voice conversations, appointment scheduling, restaurant operations, and performance analytics. It provides a Next.js dashboard for users and administrators, backed by a Django service that exposes REST APIs and real-time WebSocket voice sessions.

The project currently includes two voice-agent domains:

- **Healthcare** — guides callers through appointment-related conversations.
- **Restaurant** — supports restaurant conversations and menu-aware interactions.

## Table of contents

- [Architecture](#architecture)
- [Repository structure](#repository-structure)
- [Technology stack](#technology-stack)
- [Prerequisites](#prerequisites)
- [Local installation](#local-installation)
- [Environment configuration](#environment-configuration)
- [Running the application](#running-the-application)
- [Application features](#application-features)
- [API and WebSocket reference](#api-and-websocket-reference)
- [Authentication](#authentication)
- [Database and administration](#database-and-administration)
- [External integrations](#external-integrations)
- [Deployment notes](#deployment-notes)
- [Component documentation](#component-documentation)

## Architecture

```text
┌───────────────────────────────────────────────────────────┐
│                    Next.js frontend                        │
│                                                           │
│  Landing page · Voice agent · Dashboard · Login           │
│  Orders · Menu · Appointments · Analytics                 │
└───────────────────────┬───────────────────────────────────┘
                        │
            REST API    │    WebSocket voice stream
                        │
┌───────────────────────▼───────────────────────────────────┐
│                 Django + Django REST Framework             │
│                                                           │
│  Authentication · Menu · Orders · Calls · Appointments    │
│  Analytics · Voice agents · WhatsApp webhooks             │
└──────────────┬──────────────────────────────┬──────────────┘
               │                              │
       ┌───────▼────────┐          ┌──────────▼───────────┐
       │ SQLite database│          │ External providers    │
       │ Users and data │          │ AI, speech, WhatsApp  │
       └────────────────┘          └──────────────────────┘
```

The frontend sends authenticated HTTP requests to the Django API. Browser voice sessions connect to Django Channels using WebSockets. Django then coordinates agent logic and optional external AI, speech, telephony, and messaging providers.

## Repository structure

```text
FYP/
├── README.md
├── frontened/
│   └── Voxora-AI-Voice-Agent/
│       ├── app/                    # Next.js routes and API routes
│       ├── components/             # Agent, dashboard, and auth UI
│       ├── db/                     # Drizzle schemas and database client
│       ├── lib/                    # API and email utilities
│       ├── public/                 # Images, icons, and browser audio worklet
│       └── README.md
└── Backened/
    └── Voxora-Ai-Backend/
        ├── authentication/         # Custom user model and JWT endpoints
        ├── menu/                   # Menus, categories, orders, and calls
        ├── appointment/            # Appointments and schedules
        ├── Analytics/              # Dashboard statistics and cost tracking
        ├── voice/                  # Voice agents, WebSockets, and SIP support
        ├── whatsapp/               # Green API and Meta WhatsApp webhooks
        ├── kfc_api/                # Django project settings and routing
        ├── manage.py
        └── README.md
```

> The directory names are intentionally shown as they exist in the repository: `frontened` and `Backened`.

## Technology stack

| Area | Technologies |
| --- | --- |
| Web application | Next.js 16, React 19, TypeScript, Tailwind CSS |
| Frontend data and UI | Drizzle ORM, PostgreSQL client, Recharts, Zod |
| Backend API | Django 5, Django REST Framework, Simple JWT |
| Real-time communication | Django Channels, Daphne, WebSockets |
| Storage | SQLite for the Django application; optional PostgreSQL client in the frontend project |
| AI and speech integrations | Gemini, Groq, ElevenLabs, Deepgram |
| Messaging and telephony | Meta WhatsApp Business Cloud API, Green API, Twilio-related dependencies |
| Deployment | Railway-ready Procfile and Nixpacks configuration |

## Prerequisites

Install these before starting:

- Node.js 20 or later
- npm
- Python 3.12 (the project runtime configuration specifies Python 3.12.3)
- pip
- A virtual-environment tool, such as the built-in `venv`

Optional provider accounts and credentials are needed only for the associated functionality, such as live AI voice, email, or WhatsApp messages.

## Local installation

### 1. Clone or open the repository

```powershell
cd D:\FYP
```

### 2. Set up the backend

```powershell
cd Backened\Voxora-Ai-Backend
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python manage.py migrate
```

If you need access to Django administration, create an administrator account:

```powershell
python manage.py createsuperuser
```

### 3. Set up the frontend

Open a second terminal and run:

```powershell
cd D:\FYP\frontened\Voxora-AI-Voice-Agent
npm install
```

## Environment configuration

Never commit `.env` or `.env.local` files. Store real credentials in your local environment or deployment provider configuration.

### Backend: `Backened/Voxora-Ai-Backend/.env`

Start with the variables below. Blank values disable the relevant integration until configured.

```env
# Django
DEBUG=True
API_BASE_URL=http://localhost:8000

# AI and voice providers
ELEVENLABS_API_KEY=
ELEVENLABS_AGENT_ID=
ELEVENLABS_VOICE_ID=
GEMINI_API_KEY=
GROQ_API_KEY=
DEEPGRAM_API_KEY=

# Green API WhatsApp integration
GREENAPI_INSTANCE_ID=
GREENAPI_API_TOKEN=

# Meta WhatsApp Business Cloud API
META_ACCESS_TOKEN=
META_PHONE_NUMBER_ID=
META_VERIFY_TOKEN=

# Optional ElevenLabs webhook handling
ELEVEN_LABS_WEBHOOK_SECRET=
ELEVEN_LABS_API_KEY=
```

### Frontend: `frontened/Voxora-AI-Voice-Agent/.env.local`

```env
# Required for local frontend-backend communication
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_WS_BASE_URL=ws://localhost:8000
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Optional dashboard login
VOXORA_ADMIN_PROFILE=
VOXORA_ADMIN_PASSWORD=

# Optional email notifications
EMAIL_HOST=
EMAIL_PORT=587
EMAIL_USER=
EMAIL_PASS=
EMAIL_FROM=

# Optional frontend features
NEXT_PUBLIC_WHATSAPP_NUMBER=
NEXT_PUBLIC_GA_ID=
DATABASE_URL=
```

Variables beginning with `NEXT_PUBLIC_` are exposed to the browser. Do not place private API keys or passwords in variables with this prefix.

## Running the application

### Start the backend

For HTTP API development:

```powershell
cd D:\FYP\Backened\Voxora-Ai-Backend
.\.venv\Scripts\Activate.ps1
python manage.py runserver
```

For browser voice-agent testing, use the ASGI server because it handles WebSocket connections:

```powershell
cd D:\FYP\Backened\Voxora-Ai-Backend
.\.venv\Scripts\Activate.ps1
daphne -b 127.0.0.1 -p 8000 kfc_api.asgi:application
```

### Start the frontend

```powershell
cd D:\FYP\frontened\Voxora-AI-Voice-Agent
npm run dev
```

Then open `http://localhost:3000`.

## Application features

### Voice agents

The `/agent` page loads available agents from `GET /voice/agents/`. Users select an agent, voice, and language before creating a WebSocket session. The current browser-agent routes support healthcare and restaurant agent IDs.

### Dashboard

The `/dashboard` page brings together operational information, including:

- Order listing and order status information
- Menu items and category management
- Appointment and availability schedule management
- Call history and call-status information
- Revenue, sales-distribution, order, and AI cost analytics

### Appointments

The appointment service provides available time slots, appointment creation, cancellation, schedule setup, and appointment lists. The frontend also has email utilities for appointment notifications when SMTP variables are configured.

### Messaging and webhooks

The backend exposes webhook endpoints for Green API and Meta WhatsApp. Configure public HTTPS URLs and the appropriate tokens in production before registering webhook URLs with external providers.

## API and WebSocket reference

Unless stated otherwise, protected REST endpoints expect a JWT bearer token:

```http
Authorization: Bearer <access_token>
```

### Authentication

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/auth/register/` | Create a user account |
| `POST` | `/api/auth/login/` | Obtain access and refresh JWTs |
| `POST` | `/api/auth/refresh/` | Refresh an access token |

### Restaurant operations and analytics

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET`, `POST`, `DELETE` | `/menu/` | List, create, or delete menu items |
| `GET`, `POST`, `DELETE` | `/menu/categories/` | Manage menu categories |
| `GET` | `/orders/` | List orders |
| `GET` | `/calls/` | List calls |
| `GET` | `/calls/status/<conversation_id>/` | Retrieve call status |
| `GET` | `/order_stats/` | Retrieve order statistics |
| `GET` | `/Revenue_Performance/` | Retrieve revenue performance data |
| `GET` | `/Sales_Distribution/` | Retrieve sales distribution data |
| `GET` | `/gemini-costs/` | Retrieve Gemini cost statistics |
| `GET` | `/gemini-history/` | Retrieve Gemini call history |

### Appointments

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET`, `POST`, `PATCH` | `/appointment/schedule/` | Retrieve or manage appointment schedules |
| `DELETE` | `/appointment/schedule/<id>/` | Delete a schedule |
| `GET` | `/appointment/slots/` | List available appointment slots |
| `POST` | `/appointment/create/` | Create an appointment |
| `POST` | `/appointment/cancel/<id>/` | Cancel an appointment |
| `GET` | `/appointment/all/` | List appointments |

### Voice and WhatsApp

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/voice/agents/` | List browser voice-agent configurations |
| `POST` | `/voice/incoming/` | Process an incoming voice call |
| `GET` | `/voice/status/` | Check voice-call status |
| `GET`, `POST` | `/whatsapp/webhook/` | Green API webhook |
| `GET`, `POST` | `/whatsapp/meta/webhook/` | Meta WhatsApp webhook |
| `GET`, `POST` | `/whatsapp/meta/calls/webhook/` | Meta WhatsApp calling webhook |

### WebSocket routes

```text
ws://localhost:8000/ws/voice/healthcare/?voice=Aoede&language=ur-PK
ws://localhost:8000/ws/voice/restaurant/?voice=Puck&language=ur-PK
```

Use `wss://` rather than `ws://` when the application is deployed over HTTPS.

## Authentication

The Django REST API uses JSON Web Tokens via Simple JWT. After login, send the access token with the `Authorization` header for protected endpoints. The frontend API helper stores the token in browser local storage and attaches it to requests.

The Next.js application also includes an environment-driven administrator login route. Set `VOXORA_ADMIN_PROFILE` and `VOXORA_ADMIN_PASSWORD` to enable that login flow.

## Database and administration

The backend uses SQLite locally, storing application data in `db.sqlite3`. Migrations for the authentication, menu, appointments, and analytics apps are included in their respective application directories.

Common commands:

```powershell
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py collectstatic
```

The Django administration interface is available at `http://localhost:8000/admin/` after creating a superuser.

## External integrations

| Provider | Role | Relevant configuration |
| --- | --- | --- |
| ElevenLabs | Voice generation, agents, and webhooks | `ELEVENLABS_*`, `ELEVEN_LABS_*` |
| Gemini | AI agent logic and usage analytics | `GEMINI_API_KEY` |
| Groq | AI inference support | `GROQ_API_KEY` |
| Deepgram | Speech-related services | `DEEPGRAM_API_KEY` |
| Meta WhatsApp | Messaging and calling webhooks | `META_*` |
| Green API | WhatsApp bot integration | `GREENAPI_*` |
| SMTP | Frontend appointment emails | `EMAIL_*` |

Each integration must be configured with valid credentials and a reachable public endpoint where a webhook is involved.

## Deployment notes

The backend includes `Procfile`, `nixpacks.toml`, `runtime.txt`, and a Railway deployment script. The Procfile runs Daphne, which supports both HTTP and WebSockets.

Before deploying:

1. Set `DEBUG=False`.
2. Replace the development Django secret key with a securely managed production secret.
3. Configure the production hostname in Django allowed hosts and trusted origins.
4. Provide all credentials through the hosting environment rather than committed files.
5. Use HTTPS for the frontend and `wss://` for voice WebSocket connections.
6. Register the deployed HTTPS webhook URLs with WhatsApp and other providers.
7. Configure persistent database storage appropriate for production; do not rely on ephemeral local SQLite storage.

## Component documentation

- [Frontend README](frontened/Voxora-AI-Voice-Agent/README.md) — Next.js setup, commands, routes, and frontend environment variables.
- [Backend README](Backened/Voxora-Ai-Backend/README.md) — Django setup, endpoints, WebSocket routes, and deployment details.
