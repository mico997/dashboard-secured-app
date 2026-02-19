# React + Node Secure Dashboard

## Overview

This is a **full-stack, Dockerized** application demonstrating:

- Frontend: React (Vite) with protected routes
- Backend: Node.js + Express API
- JWT authentication with **access + refresh tokens**
- Role-based authorization (RBAC)
- Dockerized frontend and backend with Docker Compose
- Scalable architecture suitable for production

This project is built as a **2-day mini project** for interview preparation and portfolio purposes.

---

## Features

**Frontend**

- React functional components & hooks
- Context API for auth state
- Protected routes for authenticated users
- Role-based UI rendering (Admin vs User)
- Auto-refresh access token using refresh tokens
- Responsive dashboard layout

**Backend**

- Node.js + Express
- REST API with JWT authentication
- Refresh tokens for session continuation
- Role-based authorization middleware
- Sample endpoints: `/posts` (all users), `/admin` (admin-only)

**DevOps**

- Dockerized frontend & backend
- Docker Compose orchestration
- Ready for CI/CD pipelines

---

## Project Structure
