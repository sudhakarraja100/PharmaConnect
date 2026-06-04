# PharmaConnect

> Search real-time medicine stock across local pharmacies, reserve in seconds, and pick up in person.

**Live demo:** https://pharmaconnect-frontend.onrender.com/

---

## What it is

PharmaConnect is a full-stack web app that connects **patients** with **local pharmacies**. Buyers search for medicines by name, see which nearby pharmacies have them in stock (with prices and distance on a map), reserve a quantity, and pick it up in person. Pharmacy owners manage their inventory, fulfill reservations, and view demand analytics. An admin layer oversees the platform.

## Tech stack

| Layer | Technology |
|---|---|
| **Backend** | Spring Boot 4, Java 21, Spring Security (session cookies + BCrypt), Spring Data JPA |
| **Database** | MySQL 8 |
| **Frontend** | Angular 21, TypeScript, Tailwind CSS 4, Leaflet (maps) |
| **Testing** | TestNG + Cucumber (Selenium-based end-to-end tests in `petz-automation/`) |
| **Dev environment** | GitHub Codespaces (zero-install via `.devcontainer/`) |
| **Deployment** | Render (frontend), backend hosted separately |

## Repository layout

```
pharmaconnect/
├── pc/                  # Spring Boot backend (REST API on port 8082)
├── pc-frontend/         # Angular 21 SPA (dev server on port 4200)
├── database/            # SQL schema + dummy seed data
├── petz-automation/     # Cucumber/TestNG end-to-end tests
├── DEPLOYMENT.md        # Codespaces / deployment guide
└── authentication.md    # Full auth reference (backend + frontend)
```

## Features

- **Medicine search** — full-text search across pharmacy inventories with stock levels and prices
- **Map view** — nearby pharmacies plotted with Leaflet, with distance from the user
- **Reservations** — buyers reserve a quantity; pharmacies confirm and fulfill
- **Role-based access** — `BUYER` (patient), `SELLER` (pharmacy), `ADMIN`, enforced server-side in `SecurityConfig`
- **Session-cookie auth** — stateful Spring Security with `JSESSIONID`; BCrypt password hashing
- **Demand analytics** — pharmacy owners see which medicines are most requested
- **Admin dashboard** — user / pharmacy oversight

## Roles & demo accounts

All seeded demo passwords are `password`. See [database/dummy_data.sql](database/dummy_data.sql) for the full user list.

| Role | Example login |
|---|---|
| Admin | `admin@pharmaconnect.com` |
| Buyer / Seller | listed in seed data |

## Running locally

**Prerequisites:** Java 21, Node 20+, MySQL 8.

```bash
# 1. Seed the database
mysql -u root -p < database/db_setup.sql
mysql -u root -p < database/dummy_data.sql

# 2. Backend (port 8082)
cd pc && ./mvnw spring-boot:run

# 3. Frontend (port 4200) — in a new terminal
cd pc-frontend && npm install && npm start
```

Open http://localhost:4200.

## Running in GitHub Codespaces (zero install)

Click **Code → Codespaces → Create codespace on main**. The devcontainer auto-starts MySQL, the backend, seeds the DB, and runs the frontend. Port 4200 opens automatically. Full details in [DEPLOYMENT.md](DEPLOYMENT.md).

## Testing

End-to-end Selenium tests live in `petz-automation/` (TestNG + Cucumber):

```bash
cd petz-automation && mvn test
```

## Documentation

- **[DEPLOYMENT.md](DEPLOYMENT.md)** — Codespaces setup, port forwarding, troubleshooting
- **[authentication.md](authentication.md)** — complete auth flow reference with source for every file
- **[pc/HELP.md](pc/HELP.md)** — Spring Boot backend notes

## License

This project was built as a team learning exercise (Spring Explorers).
