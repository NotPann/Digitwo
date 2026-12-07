<div align="center">
  <img src="docs/screenshots/logo.png" alt="Digi+wo Math Hub logo" width="120" />

  # Digi+wo Math Hub

  <p>An Indonesian-language gamified math learning platform for elementary students in Grades 1–6. Students practice math through five interactive mini-games while every question is generated and graded server-side, and parents automatically receive emailed progress reports. A built-in admin panel lets teachers manage users, monitor analytics, and edit the learning catalog.</p>
</div>

---

## Table of Contents

1. [Screenshots](#-screenshots)
2. [Features](#-features)
3. [Tech Stack](#-tech-stack)
4. [Project Structure](#-project-structure)
5. [Getting Started](#-getting-started)
6. [Environment Variables](#-environment-variables)
7. [API Endpoints](#-api-endpoints)
8. [Security Notes](#-security-notes)
9. [License](#-license)

---

## Screenshots

<div align="center">
  <img src="docs/screenshots/landing.jpg" alt="Landing / Home" width="900" />
</div>

| Learning Materials | Practice Game |
|--------------------|---------------|
| ![Materials](docs/screenshots/materials.jpg) | ![Game](docs/screenshots/game.jpg) |

| Admin Dashboard | Content Management |
|-----------------|--------------------|
| ![Dashboard](docs/screenshots/dashboard.jpg) | ![Content](docs/screenshots/content.jpg) |

---

## Features

- **Six grade levels (Kelas 1–6)** — each with age-appropriate topics, from place value and addition up to algebra, circles, and statistics.
- **Five game modes** — Quiz Quest (`quiz`), Drag & Drop (`drag`), Fill-in Challenge (`fill`), Card Pairing (`match`), and Dino Runner (`dino`).
- **Server-side question engine** — questions are generated and answers validated on the backend (`game-logic.js`), so correct answers are never exposed to the browser.
- **Progress tracking** — scores, star ratings (0–3), and full per-student session history.
- **Automatic parent reports** — an HTML progress summary is emailed to the parent's address after each session via Gmail SMTP.
- **Indonesian UI** — Indonesian labels throughout, plus background music and sound effects.
- **Token-based authentication** — bcrypt-hashed passwords and opaque 7-day Bearer tokens; students are auto-registered on first login.
- **Admin dashboard** — top-students leaderboard, hardest-topic analysis, and daily activity charts.
- **User management** — list, delete, reset passwords, and promote/demote accounts (with last-admin protection).
- **Content catalog editor** — create and edit grades, topics, and game types (identity keys locked on edit; deletes blocked when referenced).
- **Downloadable learning materials** — per-grade PDF worksheets served from `frontend/materials/`.

---

## Tech Stack

| Area | Technology |
|------|------------|
| Runtime | Node.js 18+ |
| Web framework | [Express 5](https://expressjs.com/) (`express ^5.2.1`) |
| Database | MySQL 8.0+ via `mysql2/promise` connection pool (`^3.22.3`) |
| Authentication | `bcrypt ^6.0.0` password hashing + opaque Bearer tokens |
| Email | `nodemailer ^8.0.7` (Gmail SMTP) |
| Configuration | `dotenv ^17.4.2` |
| Cross-origin | `cors ^2.8.6` |
| Migrations / seeding | Custom `backend/migrate.js` (runs automatically on startup) |
| Frontend | Vanilla JavaScript SPA, HTML5, CSS3 — **no build step** |

---

## Project Structure

```text
.
├── backend/                # Node.js + Express API
│   ├── server.js           # App entry: auth, users, sessions, email, admin, analytics
│   ├── db.js               # MySQL connection pool
│   ├── migrate.js          # Auto-creates DB/tables, seeds data, bootstraps admin
│   ├── game-logic.js       # Server-side question generation & answer validation
│   ├── email.js            # Nodemailer progress-report sender
│   ├── database.sql        # Reference SQL schema
│   └── routes/             # Feature routers (game session API)
├── frontend/               # Static single-page app served by Express
│   ├── index.html          # Entry point (strict <script> load order)
│   ├── assets/             # Logo, fonts, audio
│   ├── css/                # Stylesheets
│   ├── js/                 # App logic (api, store, ui, session, admin, games, i18n)
│   └── materials/          # Downloadable learning PDFs
├── .env.example            # Sample environment configuration
└── package.json            # Scripts & dependencies
```

---

## Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) 18 or newer
- [MySQL](https://www.mysql.com/) 8.0+ running and reachable (XAMPP, a standalone MySQL service, or any MySQL host)

### 1. Clone the repository
```bash
git clone <your-repo-url>
cd AOL-SOFTWARE-ENGINEERING-main
```

### 2. Configure environment variables
```bash
cp .env.example .env
```
Then edit `.env` with your MySQL credentials and admin password (see [Environment Variables](#-environment-variables)).

### 3. Install dependencies
```bash
npm install
```

### 4. Start MySQL
The server runs database migrations on startup, so **MySQL must be running first**. With XAMPP, start the MySQL module from the control panel; otherwise start your MySQL service. Confirm it is listening on the host/port in your `.env` (default `localhost:3306`).

### 5. Set up the database
No manual SQL step is required. On startup, `backend/migrate.js` automatically:
- creates the database (default `Digitwo_db`) if it doesn't exist,
- creates all tables,
- seeds grades, topics, and game types,
- and bootstraps the admin account from `ADMIN_USERNAME` / `ADMIN_PASSWORD`.

### 6. Run the server
```bash
npm start
```
The console confirms the admin account, database, and API are ready.

> If you see `connect ECONNREFUSED 127.0.0.1:3306`, MySQL is not running or the `DB_*` values in `.env` are wrong — revisit step 4.

### 7. Open in the browser
Navigate to **http://localhost:3000**. Log in with any new username/password to create a student account, or with your admin credentials to open the admin panel.

---

## Environment Variables

| Variable | Required / Optional | Purpose |
|----------|---------------------|---------|
| `DB_HOST` | Required | MySQL host (e.g. `localhost`) |
| `DB_PORT` | Required | MySQL port (default `3306`) |
| `DB_USER` | Required | MySQL username |
| `DB_PASSWORD` | Required | MySQL password |
| `DB_NAME` | Required | Database name; created automatically (default `Digitwo_db`) |
| `PORT` | Optional | Port the server listens on (default `3000`) |
| `ADMIN_USERNAME` | Required | Username for the auto-created admin account |
| `ADMIN_PASSWORD` | Required | Password for the admin account — **change before deploying** |
| `SMTP_USER` | Optional | Gmail address used to send parent reports |
| `SMTP_PASS` | Optional | Gmail App Password (not your normal login password) |

> Email features are skipped gracefully if the `SMTP_*` variables are not set.

> **Note on automatic email (development).** During development the app sends parent reports through a **personal Gmail account** authenticated with a Gmail **App Password**. App Passwords are fragile in this setup and may stop working at any time — for example after the account password changes, when 2-Step Verification is toggled, if Google flags a sign-in as suspicious, or once the App Password is revoked. If report emails suddenly fail, generate a fresh App Password at <https://myaccount.google.com/apppasswords>, update `SMTP_PASS` in `.env`, and restart the server. For a stable deployment, use a dedicated sender account or a transactional email provider instead of a personal Gmail account.

---

## API Endpoints

Base URL: `http://localhost:3000/api`

### Authentication
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/auth/register` | Create a student account |
| `POST` | `/auth/login` | Log in; returns `{ token, role }` |
| `POST` | `/auth/logout` | Invalidate the current token |

### Game (server-side question flow)
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/game/sessions` | Start a session and generate questions |
| `POST` | `/game/sessions/:id/answer` | Submit and validate one answer |
| `GET`  | `/game/sessions/:id` | Retrieve session info |

### Users, Sessions & Reports
| Method | Path | Description |
|--------|------|-------------|
| `GET`   | `/users/:username` | User profile + aggregate stats |
| `PATCH` | `/users/:username/parent-email` | Update parent email |
| `GET`   | `/sessions/:username` | Session history |
| `GET`   | `/sessions/:username/:sessionId/responses` | Per-question answers for a session |
| `POST`  | `/email/send-report` | Email a progress report |
| `POST`  | `/email-logs` | Record an email-send log entry |

### Reference Data
| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/grades` | List grades |
| `GET` | `/topics` | List topics (optional `?gradeId=`) |
| `GET` | `/game-types` | List game types |

### Admin — require `Authorization: Bearer <token>` with admin role
| Method | Path | Description |
|--------|------|-------------|
| `GET`    | `/analytics/top-users` | Top students leaderboard |
| `GET`    | `/analytics/topic-performance` | Average score per topic |
| `GET`    | `/analytics/daily-sessions` | Sessions per day |
| `GET`    | `/admin/users` | List all accounts with stats |
| `DELETE` | `/admin/users/:id` | Delete an account |
| `POST`   | `/admin/users/:id/reset-password` | Reset a user's password |
| `PATCH`  | `/admin/users/:id/role` | Promote / demote a user |
| `GET`    | `/admin/users/:id/sessions` | One student's full history |
| `POST` `PUT` `DELETE` | `/admin/grades` | Manage grades |
| `POST` `PUT` `DELETE` | `/admin/topics` | Manage topics |
| `POST` `PUT` `DELETE` | `/admin/game-types` | Manage game types |

---

## Security Notes

- **Password hashing** — all passwords are hashed with `bcrypt`; plaintext is never stored.
- **Parameterized queries** — every database call uses `mysql2` placeholders (`?`), preventing SQL injection.
- **Token-based authorization** — admin endpoints require a valid, unexpired Bearer token (7-day TTL) tied to an admin role.
- **Server-side validation** — questions and answers are processed on the backend; the client never receives the correct answer for active questions (except the `match` game, which still validates each pair server-side).
- **XSS protection** — user-supplied text is HTML-escaped (`esc()`) before rendering in the UI.
- **Brute-force resistance** — login locks out temporarily after repeated failed attempts.
- **Referential integrity** — foreign keys protect related data, and the last remaining admin cannot be deleted or demoted.
- **CORS** — enabled at the API layer for controlled cross-origin access.

> For production, consider moving tokens from `localStorage` to `httpOnly` cookies and restricting CORS to known origins.

---

## Contributors

This project was developed as an academic assignment (AOL — Application Oriented Learning) for the Software Engineering course, Cyber Security program.

| No | Name | Study Program | Field | Time Allocation | Task Description |
|----|------|---------------|-------|------------------|-------------------|
| 1 | Joy Tan | Cyber Security | Requirements Analysis & Logo | 12 hrs/week | User stories, data gathering, environment observation, logo design, reporting, GitHub, usability testing, bug fixing |
| 2 | Nadya Roselani Bramanjaya | Cyber Security | Application Development & Bug Fixing | 18 hrs/week | Backend, frontend, wireframe, database design, API integration, usability testing, bug fixing, PPT & AOL presentation |

---

## License

No license file is currently included. This project was developed as an academic Software Engineering (AOL) assignment and is intended for educational use. Add a `LICENSE` file to formalize usage terms.
