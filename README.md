# cachepulse-3

> CachePulse 3: High-performance cache manager with metrics, auto-scaling, and failover

## ✨ Features
- JWT authentication with access + refresh tokens
- Role-based access control (admin/user)
- Full CRUD with pagination, search, and filtering
- Premium responsive UI with dark/light mode
- Real-time validation and error handling
- Docker Compose for one-command startup
- Comprehensive README with API documentation
- Database migrations with Alembic/Flyway

## 🧰 Tech Stack
Go, gRPC, PostgreSQL, Docker

## 🏗️ Architecture
Three-tier architecture: Go, gRPC backend, native frontend, PostgreSQL database. Containerized with Docker.

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/cachepulse-3
cd cachepulse-3

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
