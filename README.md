# STANS Navigation System Deployment

Containerized deployment and CI/CD pipeline for the **STANS Navigation System** (React/TypeScript application) using Docker, Nginx, and GitHub Actions.

🔗 **Project URL:** https://roadmap.sh/projects/stans-navigation-deployment

## Tech Stack
- **Frontend:** React, TypeScript
- **Web Server:** Nginx (Alpine)
- **Containerization:** Docker (Multi-stage build)
- **CI/CD:** GitHub Actions & GitHub Container Registry (`ghcr.io`)

## Running with Docker
```bash
docker build -t stans-navigation-system .
docker run -d -p 8080:80 --name stans-app stans-navigation-system
