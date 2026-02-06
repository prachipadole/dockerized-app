# dockerized-app

# 🚀 Thinkboard – Dockerized MERN Application

A full-stack MERN application with both frontend and backend fully containerized using Docker and orchestrated with Docker Compose.

---

## 🧱 Architecture
- Frontend: React + Nginx (Dockerized)
- Backend: Node.js + Express (Dockerized)
- Database: MongoDB (external)
- Orchestration: Docker Compose

---

## 🐳 Run the Full Application

```bash
docker-compose up --build

thinkboard-mern/
│── backend/
│   ├── Dockerfile
│   ├── .dockerignore
│   └── README.md
│
│── frontend/
│   ├── Dockerfile
│   ├── .dockerignore
│   └── README.md
│
│── docker-compose.yml
│── README.md   👈 MAIN SHOWCASE

docker-compose up --build
Frontend → http://localhost:3000
Backend → http://localhost:5000
