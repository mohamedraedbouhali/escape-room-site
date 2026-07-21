# 🔐 The Room — Escape Game

![The Room — Escape Game](./the-room.png)

<!-- Drop your photo in the repo root named "the-room.png" (or update the path above) and it will show here, under the title. -->

Full-stack website for **The Room** escape game (Tunis): a React public site with online
booking, and a React admin dashboard backed by **Express + PostgreSQL**, packaged for
**Docker Compose**.

<p align="left">
  <img alt="Frontend" src="https://img.shields.io/badge/frontend-React-61DAFB?logo=react&logoColor=white">
  <img alt="Backend" src="https://img.shields.io/badge/backend-Express-000000?logo=express&logoColor=white">
  <img alt="Database" src="https://img.shields.io/badge/database-PostgreSQL-4169E1?logo=postgresql&logoColor=white">
  <img alt="Container" src="https://img.shields.io/badge/deploy-Docker%20Compose-2496ED?logo=docker&logoColor=white">
  <img alt="Auth" src="https://img.shields.io/badge/auth-JWT-000000?logo=jsonwebtokens&logoColor=white">
</p>

> This is the **repository root**. The actual application — frontend, backend, and its own
> detailed documentation — lives in [`escape - Copie/`](escape%20-%20Copie/README.md).

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Repository Layout](#-repository-layout)
- [Prerequisites](#-prerequisites)
- [Quick Start (full stack)](#-quick-start-full-stack)
- [Services & Ports](#-services--ports)
- [Environment Variables](#-environment-variables)
- [Two Compose Setups](#-two-compose-setups)
- [Common Commands](#-common-commands)
- [Debugging in VS Code](#-debugging-in-vs-code)
- [Default Admin Access](#-default-admin-access)
- [Troubleshooting](#-troubleshooting)
- [Further Documentation](#-further-documentation)

---

## 🎯 Overview

The Room is an escape-game venue in Tunis. This project delivers its complete web
presence in one repository:

- A **public-facing site** where visitors browse rooms and book a session online.
- An **admin dashboard** for staff to manage rooms, bookings, availability, and content.
- A **REST API** (Express) persisting everything to **PostgreSQL**.

Everything runs together with a single `docker compose up`, and each part can also be
run in isolation for development or debugging.

---

## ✨ Features

**Public site (`front/` — user)**
- Browse escape rooms with descriptions, difficulty, capacity, and duration.
- Online booking flow with date/time slot selection.
- Booking rules enforced (availability, capacity, opening hours).
- Responsive layout for mobile and desktop.

**Admin dashboard (`front/` — admin)**
- Secure login (JWT-based authentication).
- Manage rooms (create / edit / disable).
- View, confirm, and manage bookings.
- Control availability and scheduling.

**Backend (`backend/`)**
- REST API built with Express.
- PostgreSQL data layer.
- JWT authentication and protected admin routes.
- Email notifications (booking confirmations).

> Adjust or extend this list to match the exact feature set in
> [`escape - Copie/README.md`](escape%20-%20Copie/README.md).

---

## 🧰 Tech Stack

| Layer            | Technology                                  |
| ---------------- | ------------------------------------------- |
| Public site      | React                                       |
| Admin dashboard  | React                                       |
| Shared code      | `shared/` (used by both front parts)        |
| API              | Node.js + Express                           |
| Database         | PostgreSQL                                  |
| Auth             | JWT                                         |
| Web server       | Nginx (admin/user containers)               |
| Orchestration    | Docker Compose                              |
| Debug tooling    | VS Code + Docker extension, Node `--inspect`|

---

## 📁 Repository Layout

```
├── escape - Copie/            # The application itself (see its README.md for full docs)
│   ├── front/                 #   React source (public site + admin dashboard)
│   ├── backend/               #   Express API + PostgreSQL
│   ├── admin/, user/          #   Docker build assets for the admin/user Nginx containers
│   ├── shared/                #   Code shared by both front parts
│   ├── docker-compose.yml     #   Full stack: db + api + user + admin
│   ├── .env.example           #   Template for required environment variables
│   ├── START_WEBSITE.txt      #   Default admin logins + non-Docker setup instructions
│   └── README.md              #   Full documentation (architecture, features, tests, deploy)
├── compose.yaml               # Minimal Docker Compose file (VS Code "Run/Debug Containers")
├── compose.debug.yaml         # Same, with Node inspector enabled (--inspect=0.0.0.0:9229)
└── .vscode/                   # Launch/task config wiring the debug compose file to VS Code
```

---

## ✅ Prerequisites

Make sure the following are installed before you start:

| Tool                     | Recommended version | Notes                                    |
| ------------------------ | ------------------- | ---------------------------------------- |
| Docker                   | 24+                 | Required for the full-stack quick start  |
| Docker Compose           | v2 (`docker compose`) | Bundled with recent Docker Desktop     |
| Node.js                  | 18+ LTS             | Only for non-Docker / local dev          |
| npm                      | 9+                  | Ships with Node.js                       |
| Git                      | any recent          | To clone the repository                  |

> For the containerized quick start you only need **Docker** and **Docker Compose** —
> Node/npm are needed only if you run the frontend or backend directly.

---

## 🚀 Quick Start (full stack)

```bash
cd "escape - Copie"

# 1. Create your environment file from the template and fill in real values
cp .env.example .env
#    → edit .env: database credentials, JWT_SECRET, email settings

# 2. Build and launch the full stack
docker compose up --build
```

Once the containers are healthy:

| Service         | URL                     |
| --------------- | ----------------------- |
| Public site     | http://localhost:8080   |
| Admin dashboard | http://localhost:8082   |
| API             | http://localhost:8081   |

To stop and remove the containers:

```bash
docker compose down
```

To also wipe the database volume (⚠️ destroys all data):

```bash
docker compose down -v
```

---

## 🌐 Services & Ports

| Container         | Purpose                        | Host port |
| ----------------- | ------------------------------ | --------- |
| `db`              | PostgreSQL database            | internal  |
| `api`             | Express REST API               | 8081      |
| `user`            | Public site (Nginx)            | 8080      |
| `admin`           | Admin dashboard (Nginx)        | 8082      |
| `theroombackend`* | Backend-only debug image       | 3000      |

\* Built by the root `compose.yaml` / `compose.debug.yaml`, **not** by the full stack.
See [Two Compose Setups](#-two-compose-setups).

---

## 🔑 Environment Variables

Copy `escape - Copie/.env.example` to `escape - Copie/.env` and fill in real values.
Typical variables include:

| Variable          | Description                                    | Example                     |
| ----------------- | ---------------------------------------------- | --------------------------- |
| `POSTGRES_USER`   | Database username                              | `theroom`                   |
| `POSTGRES_PASSWORD` | Database password                            | `change-me`                 |
| `POSTGRES_DB`     | Database name                                  | `theroom`                   |
| `DATABASE_URL`    | Full connection string used by the API         | `postgres://…`              |
| `JWT_SECRET`      | Secret used to sign admin auth tokens          | `a-long-random-string`      |
| `EMAIL_HOST`      | SMTP host for booking emails                   | `smtp.example.com`          |
| `EMAIL_USER`      | SMTP username                                  | `bookings@theroom.tn`       |
| `EMAIL_PASSWORD`  | SMTP password / app password                   | `change-me`                 |

> ⚠️ **Never commit your real `.env`.** Keep secrets out of version control and rotate
> `JWT_SECRET` and any leaked credentials. Confirm the authoritative variable list in
> `escape - Copie/.env.example`.

---

## 🧩 Two Compose Setups

This repo intentionally has **two** Compose configurations for different jobs:

| File                          | Location          | What it runs                                  | Use it for                                      |
| ----------------------------- | ----------------- | --------------------------------------------- | ----------------------------------------------- |
| `docker-compose.yml`          | `escape - Copie/` | **Full stack**: db + api + user + admin       | Running the real application                     |
| `compose.yaml`                | repo root         | **Backend only** (`theroombackend`, port 3000) | Quick container run from VS Code                 |
| `compose.debug.yaml`          | repo root         | Backend only, with Node inspector enabled      | Attaching a debugger (`--inspect=0.0.0.0:9229`)  |

**Rule of thumb:** for anything user-facing, use `docker-compose.yml` inside
`escape - Copie/`. The root compose files exist purely for fast, isolated backend
debugging via VS Code's Docker extension.

---

## 🛠 Common Commands

Run these from inside `escape - Copie/` unless noted otherwise.

```bash
# Start the full stack (rebuild images)
docker compose up --build

# Start in the background (detached)
docker compose up -d --build

# Follow logs for all services
docker compose logs -f

# Follow logs for a single service
docker compose logs -f api

# Restart one service
docker compose restart api

# Open a shell inside a running container
docker compose exec api sh

# Stop everything
docker compose down
```

Backend-only debug run (from the **repo root**):

```bash
docker compose -f compose.debug.yaml up --build
# Node inspector is exposed on 0.0.0.0:9229
```

---

## 🐞 Debugging in VS Code

The `.vscode/` folder wires `compose.debug.yaml` into VS Code's launch/task config so you
can build and attach to the backend container with the Node inspector.

1. Install the **Docker** extension in VS Code.
2. Use the provided **Run/Debug Containers** task, or run
   `docker compose -f compose.debug.yaml up --build` from the root.
3. Attach the debugger to `localhost:9229`.

---

## 👤 Default Admin Access

Default admin logins and full **non-Docker** setup instructions live in
[`escape - Copie/START_WEBSITE.txt`](escape%20-%20Copie/START_WEBSITE.txt).

> 🔒 Change the default admin credentials before deploying to any public environment.

---

## 🔧 Troubleshooting

| Symptom                                   | Likely cause / fix                                                        |
| ----------------------------------------- | ------------------------------------------------------------------------- |
| `port is already allocated`               | Another process uses 8080/8081/8082 — stop it or change the host port.    |
| API can't connect to the database         | Check `DATABASE_URL` / `POSTGRES_*` in `.env`; ensure the `db` container is healthy. |
| Admin login fails immediately             | Verify `JWT_SECRET` is set and consistent; confirm credentials in `START_WEBSITE.txt`. |
| Booking emails never arrive               | Check `EMAIL_*` SMTP settings; some providers require an app password.    |
| Changes not showing after edits           | Rebuild images: `docker compose up --build` (or `down` then `up`).        |
| Fresh database needed                     | `docker compose down -v` to drop the volume, then `up --build`.           |

---

## 📚 Further Documentation

For everything else — **architecture, tech stack, features, booking rules, tests, and
deployment** — see the full documentation:

➡️ **[`escape - Copie/README.md`](escape%20-%20Copie/README.md)**

---

<p align="center"><sub>The Room — Escape Game · Tunis 🇹🇳</sub></p>
