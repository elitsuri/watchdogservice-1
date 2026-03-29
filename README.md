# WatchdogService

> C system watchdog with process monitoring and auto-restart

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
C, FreeRTOS, SQLite, CMake

## 🏗️ Architecture
Backend service with C, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/watchdogservice
cd watchdogservice

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
