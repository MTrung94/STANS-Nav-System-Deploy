# STANS Navigation System Deployment

Containerized deployment and CI/CD pipeline for the **STANS Navigation System** (React/TypeScript application) using Docker, Nginx, and GitHub Actions.

🔗 **Project URL:** https://roadmap.sh/projects/stans-navigation-deployment

## Tech Stack
- **Frontend:** React, TypeScript
- **Web Server:** Nginx (Alpine)
- **Containerization:** Docker (Multi-stage build)
- **CI/CD:** GitHub Actions & GitHub Container Registry (`ghcr.io`)

## Running Locally (Without Docker)
```bash
git clone [https://github.com/MTrung94/STANS-Nav-System-Deploy.git](https://github.com/MTrung94/STANS-Nav-System-Deploy.git)
cd STANS-Nav-System-Deploy
npm install
npm run dev
