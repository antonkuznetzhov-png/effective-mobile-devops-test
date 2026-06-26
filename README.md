# Effective Mobile DevOps Test

## Description

This project contains a simple Python backend running in a Docker container and an Nginx reverse proxy running in another Docker container.

Nginx accepts HTTP requests on port 80 and forwards them to the backend on port 8080.

## Project structure

```
.
├── backend
│   ├── app.py
│   └── Dockerfile
├── nginx
│   └── nginx.conf
├── docker-compose.yml
└── README.md
```

## Run

```bash
docker compose up --build
```

## Check

Open:

```
http://localhost
```

or run:

```bash
curl http://localhost
```

Expected output:

```
Hello from Effective Mobile!
```

## Architecture

```
Client
   │
   ▼
Nginx (80)
   │
   ▼
Backend (Python 8080)
```