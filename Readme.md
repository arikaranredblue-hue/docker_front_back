# 🚀 Full Stack Docker CI/CD Project

## 📌 Project Overview
This project is a simple full-stack web application using:

- Frontend: NGINX (HTML, CSS)
- Backend: Python Flask API
- Communication: Docker Bridge Network
- Deployment: CI/CD pipeline (Docker build + push)

---

## 🏗️ Architecture

User → NGINX Frontend → /api → Python Backend

Frontend Container  → NGINX serving static files
Backend Container   → Flask API service
Network             → Docker Bridge Network

---

## 🐳 Docker Images

Frontend Image:
- nginx-based image
- serves static HTML/CSS

Backend Image:
- python:slim base image
- Flask API running on port 5000

---

## 🔗 Networking

Both containers are connected using a custom Docker bridge network:

- frontend ↔ backend communication via container name
- backend accessed using: http://backend:5000

---

## ⚙️ CI/CD Pipeline Flow

1. Code pushed to GitHub
2. GitHub Actions builds Docker images
3. Images are pushed to Docker Hub
4. Deployment pulls images and runs containers

---

## 📦 Docker Commands

Build backend:
docker build -t backend-image .

Run backend:
docker run -d --name backend --network mynet backend-image

Run frontend:
docker run -d --name frontend -p 8080:80 --network mynet frontend-image

---

## 🌐 API Endpoint

GET /api
Response:
{"message": "Hello from Backend"}

---

## 🔥 Key Concepts Used

- Docker Images & Containers
- Bridge Network
- NGINX Reverse Proxy
- Flask REST API
- CI/CD Pipeline
- Docker Hub Image Push

---

## 🚀 Author
DevOps Learner Project