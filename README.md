# The Room — Escape Game

Full-stack website for The Room escape game (Tunis): a React public site with online
booking, and a React admin dashboard backed by Express + PostgreSQL.

This is the repository root. The actual application — frontend, backend, and its own
detailed documentation — lives in [`escape - Copie/`](escape%20-%20Copie/README.md).

## Repository Layout

```
├── escape - Copie/          # The application itself (see its README.md for full docs)
│   ├── front/                #   React source (public site + admin dashboard)
│   ├── backend/               #   Express API + PostgreSQL
│   ├── admin/, user/          #   Docker build assets for the admin/user Nginx containers
│   ├── shared/                #   Code shared by both front parts
│   ├── docker-compose.yml     #   Full stack: db + api + user + admin
│   └── README.md              #   Full documentation (architecture, features, tests, deploy)
├── compose.yaml               # Minimal Docker Compose file (VS Code "Run/Debug Containers")
├── compose.debug.yaml         # Same, with Node inspector enabled (--inspect=0.0.0.0:9229)
└── .vscode/                   # Launch/task config wiring the debug compose file to VS Code
```

`compose.yaml` / `compose.debug.yaml` only build and run the backend in isolation
(`theroombackend` image, port 3000) for quick container debugging from VS Code's Docker
extension. For the real, full stack (database, API, public site, admin dashboard), use
`docker-compose.yml` inside `escape - Copie/` — see below.

## Quick Start (full stack)

```bash
cd "escape - Copie"
docker compose up --build
```

- Public site: `http://localhost:8080`
- Admin dashboard: `http://localhost:8082`
- API: `http://localhost:8081`

Copy `escape - Copie/.env.example` to `escape - Copie/.env` first and fill in real values
(database credentials, `JWT_SECRET`, email). Default admin logins and non-Docker setup
instructions are in `escape - Copie/START_WEBSITE.txt`.

For everything else — architecture, tech stack, features, booking rules, tests, and
deployment — see **[`escape - Copie/README.md`](escape%20-%20Copie/README.md)**.
