# AI Cybersecurity Platform for SMBs (Demo)

This repository is a demo / starter implementation of an advanced AI-driven cybersecurity platform tailored for small and medium businesses in India. It includes:

- Flask backend (`backend/`) exposing REST endpoints
- TensorFlow-based anomaly detection skeleton and malware analysis stubs
- Elasticsearch integration for logs
- PostgreSQL for user and config data (SQLAlchemy)
- Email/SMS alert placeholders (SMTP and Twilio-like placeholders)
- Docker Compose to run backend + Postgres + Elasticsearch (demo)

> **Important:** This repo is a demonstration scaffold. It contains placeholder API keys and simplified models. For production, secure credentials, use real trained models, enforce hardening, and run code reviews.

## Quick start (development)

1. Ensure Docker and Docker Compose are installed.
2. From repo root:

```bash
# build and run
docker-compose up --build
```

3. Backend API available at http://localhost:5000

## Structure

- `backend/` - Flask app, detectors, models, and utilities
- `docker-compose.yml` - postgres + elasticsearch + backend
- `requirements.txt` - python dependencies

## Notes on tool restrictions
- TensorFlow used for anomaly detection & malware analysis skeletons.
- OpenAI / GPT-4 integration points are included as placeholders for report/policy generation.
- No external threat intelligence integrations are included.

## License
MIT
