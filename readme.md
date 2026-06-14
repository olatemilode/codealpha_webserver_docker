# 🐳 Web Server using Docker — CodeAlpha DevOps Internship Task 4

A production-ready Nginx web server containerized with Docker and orchestrated with Docker Compose. This project demonstrates core DevOps concepts including containerization, container lifecycle management, health monitoring, and deployment best practices.


## Project Overview

| **Intern** | Olamide Folorunso |
| **Domain** | DevOps |
| **Task** | Task 4 — Web Server using Docker |
| **Web Server** | Nginx (Alpine) |
| **Port** | 8080 → 80 |

## Tech Stack

- **Docker** — Container runtime
- **Nginx:Alpine** — Lightweight web server image
- **Docker Compose** — Container orchestration
- **Linux/WSL** — Host environment
- **GitHub** — Version control

## Getting Started

### Prerequisites
- Docker installed and running
- Docker Compose installed

### Run the project
```bash
# Clone the repository
git clone https://github.com/olatemilode/CodeAlpha_WebServer_Docker.git
cd CodeAlpha_WebServer_Docker

# Build and start the container
docker compose up -d --build

# Visit in browser
http://localhost:8080

# Check container status
docker compose ps

# View logs
docker compose logs web
