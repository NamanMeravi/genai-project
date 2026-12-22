# AI Interview Prep Platform

A full-stack web app that compares your resume with a job description and builds an interview preparation plan using the Google Gemini API.

## Features

- **Interview report:** upload a resume PDF and paste a job description to get:
  - a match score from 0 to 100
  - technical and behavioral questions, each with the interviewer's intention and how to answer
  - skill gaps, rated low, medium or high
  - a day-wise preparation plan
- **Tailored resume:** download a resume PDF rewritten for the job
- **Report history:** open your past reports
- **User accounts:** sign up, log in and log out, with each user seeing only their own reports

## Tech stack

| Part | Technologies |
|---|---|
| Frontend | React, React Router, Tailwind CSS, Axios, Vite |
| Backend | Node.js, Express, Mongoose, Zod, Multer, pdf-parse, Puppeteer |
| AI | Google Gemini API |
| Database | MongoDB |
| Authentication | JWT in HTTP-only cookies, bcrypt, token blacklist on logout |
| Deployment | Docker, Docker Compose, Nginx, AWS EC2 |

## Architecture

```mermaid
flowchart LR
    Browser -->|port 80| Nginx
    subgraph Server[Docker host]
        subgraph Frontend[Frontend container]
            Nginx -->|pages| Files[React build]
        end
        subgraph Backend[Backend container]
            Express -->|HTML to PDF| Chromium
        end
        Nginx -->|/api/| Express
    end
    Express --> MongoDB[(MongoDB)]
    Express --> Gemini[Gemini API]
```

Nginx serves the React build and works as a reverse proxy for the API. The backend's port is not exposed outside Docker.

**How a report is made**

1. The browser uploads the resume PDF and job description.
2. Express checks the login and extracts the text from the PDF.
3. Gemini returns the report as JSON, following a schema.
4. Zod validates the report, and it is saved in MongoDB.
5. React displays the result.

## Getting started

### What you need

- [Docker](https://docs.docker.com/get-docker/) with Docker Compose
- A MongoDB connection string, for example from [MongoDB Atlas](https://www.mongodb.com/atlas)
- A [Gemini API key](https://aistudio.google.com/apikey)

### 1. Clone the repository

```bash
git clone https://github.com/NamanMeravi/genai-project.git
cd genai-project
```

### 2. Create `backend/.env`

```env
PORT=5000
DB=your_mongodb_connection_string
JWT_KEY=a_long_random_string
FRONTEND_URL=http://localhost
GOOGLE_GENAI_API_KEY=your_gemini_api_key
```

| Variable | Purpose |
|---|---|
| `PORT` | Backend port. Keep it at `5000`, because Nginx forwards to that port |
| `DB` | MongoDB connection string |
| `JWT_KEY` | Secret used to sign login tokens. `openssl rand -hex 32` generates one |
| `FRONTEND_URL` | Address the frontend is opened from, used for CORS |
| `GOOGLE_GENAI_API_KEY` | Gemini API key |

Never commit this file. It is already ignored by Git.

### 3. Start the app

```bash
docker compose up -d --build
```

Open <http://localhost>.

```bash
docker compose logs -f backend   # view backend logs
docker compose down              # stop the app
```

## Running without Docker

Use Node.js 24, the version the Docker images use. Create `backend/.env` as above, but set `FRONTEND_URL=http://localhost:5173`.

**Backend**, at `http://localhost:5000`:

```bash
cd backend
npm install
npm run dev
```

**Frontend**, in a second terminal, at `http://localhost:5173`:

```bash
cd frontend
npm install
npm run dev
```

The frontend calls `http://localhost:5000` by default. Set `VITE_API_URL` to use a different address.

## API

| Method | Endpoint | Login needed | Description |
|---|---|---|---|
| POST | `/api/auth/signup` | No | Create an account |
| POST | `/api/auth/login` | No | Log in |
| GET | `/api/auth/logout` | No | Log out and blacklist the token |
| GET | `/api/auth/me` | Yes | Get the current user |
| POST | `/api/interview/reports` | Yes | Generate a report |
| GET | `/api/interview/reports` | Yes | List your 50 most recent reports |
| GET | `/api/interview/reports/:interviewId` | Yes | Get one report |
| GET | `/api/interview/reports/:interviewReportId/resume.pdf` | Yes | Download a tailored resume |

`POST /api/interview/reports` takes multipart form data:

| Field | Required | Limit |
|---|---|---|
| `resume` | Yes | One PDF with readable text, up to 3 MB |
| `jobDescription` | Yes | 10,000 characters |
| `selfDescription` | No | 5,000 characters |

## Project structure

```
├── backend/
│   ├── src/
│   │   ├── config/         # Database connection
│   │   ├── controllers/    # Request handlers
│   │   ├── middlewares/    # Login check and file upload
│   │   ├── models/         # Mongoose models
│   │   ├── routes/         # API routes
│   │   └── services/       # Gemini and PDF generation
│   ├── Dockerfile
│   └── server.js
├── frontend/
│   ├── src/features/
│   │   ├── auth/           # Login, signup and protected routes
│   │   └── interview/      # Report pages and API calls
│   ├── Dockerfile
│   └── nginx.conf          # Serves React and forwards /api/
└── docker-compose.yml
```

## Deploying to AWS EC2

1. Launch an Ubuntu instance with at least 2 GB of RAM and 20 GB of storage.
2. In the security group, allow port 22 from your IP only, and port 80 from anywhere.
3. Allow the server's IP address in MongoDB Atlas under **Network Access**.
4. Install [Docker Engine](https://docs.docker.com/engine/install/ubuntu/) on the server.
5. Clone the repository and create `backend/.env`, with `FRONTEND_URL` set to the server's address.
6. Run `docker compose up -d --build`.

To update the server later:

```bash
git pull
docker compose up -d --build
```

This setup uses plain HTTP. Add a domain and HTTPS before real users sign in.
