# USTAZ INSIGHT

AI-powered educational analytics platform for college teachers (Kazakh / Russian interface).

**Status: Phase 2 — database and authentication.** Teachers can register, log in and out, and the session
survives a page refresh. Data is stored in PostgreSQL. The dashboard statistics, groups, students and
assessments are still **DEMO DATA** (clearly labeled) until later phases. There is no Gemini/AI integration yet.

| Part     | Stack                                                                                  |
| -------- | -------------------------------------------------------------------------------------- |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS 4, React Router 7, Lucide, Vitest             |
| Backend  | Python 3.11–3.13, FastAPI, Uvicorn, Pydantic, SQLAlchemy 2, Alembic, psycopg 3, Argon2id, PyJWT |
| Database | PostgreSQL 14+                                                                         |

Design details: [docs/security.md](docs/security.md) (schema, auth architecture, limitations) and
[docs/architecture.md](docs/architecture.md).

## Requirements (Windows 10/11, PowerShell)

- **Node.js 20.19+ or 22.12+** — check `node -v` — <https://nodejs.org>
- **Python 3.11, 3.12 or 3.13** — check `python --version` (or `py -3 --version`) — <https://python.org>
  (tick "Add python.exe to PATH"). Newer Python versions may lack prebuilt PostgreSQL driver packages.
- **PostgreSQL 14 or newer** — see the next section.

## 1. PostgreSQL (one-time setup)

1. Download the installer from <https://www.postgresql.org/download/windows/> and install it with the defaults
   (port **5432**). Remember the password you set for the `postgres` superuser.
2. Open **PowerShell** and start the SQL shell (adjust `16` to your PostgreSQL version):

   ```powershell
   & "C:\Program Files\PostgreSQL\16\bin\psql.exe" -U postgres -h localhost
   ```
3. In the `postgres=#` prompt create an application user and two databases (one for the app, one only for
   automated tests). Replace `choose-a-password` with your own password, then type `\q` to exit:

   ```sql
   CREATE ROLE ustaz LOGIN PASSWORD 'choose-a-password' CREATEDB;
   CREATE DATABASE ustaz_insight OWNER ustaz;
   CREATE DATABASE ustaz_insight_test OWNER ustaz;
   \q
   ```

> If the Windows service is not running, start it from *Services* ("postgresql-x64-16") or run
> `Start-Service postgresql-x64-16` in an Administrator PowerShell.

## 2. Backend setup (one-time)

From the project folder:

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
Copy-Item ..\.env.example .env
```

(`requirements.txt` is enough to just run the app; `requirements-dev.txt` also installs the test tools.
If `python` is not recognized, use `py -3` instead.)

Generate a secret and edit `backend\.env` (e.g. `notepad .env`):

```powershell
.\.venv\Scripts\python.exe -c "import secrets; print(secrets.token_urlsafe(64))"
```

In `backend\.env` set:

- `JWT_SECRET_KEY=` the generated value,
- the password in `DATABASE_URL` and `TEST_DATABASE_URL` (the one from step 1; URL-encode special characters, e.g. `@` → `%40`).

`backend\.env` is ignored by Git — never commit it.

## 3. Create the database tables (Alembic migrations)

```powershell
cd backend
.\.venv\Scripts\python.exe -m alembic upgrade head
```

Useful migration commands (all non-destructive unless stated):

```powershell
.\.venv\Scripts\python.exe -m alembic current      # which revision the database is at
.\.venv\Scripts\python.exe -m alembic history      # list of migrations
.\.venv\Scripts\python.exe -m alembic upgrade head # apply new migrations (safe to repeat)
.\.venv\Scripts\python.exe -m alembic check        # models and database agree?
# After you change a model in a later phase:
.\.venv\Scripts\python.exe -m alembic revision --autogenerate -m "describe the change"
```

Migration `0002` (Phase 3) adds `users.role` and the `groups`, `students`, `subjects` and `group_subjects`
tables. It only adds things: existing users and sessions are kept (every existing account becomes a
`teacher`). Back up first if the database holds real data, then run `alembic upgrade head`.

### First administrator

Public registration always creates a **teacher**. Register the account in the browser, then promote
it from the command line (safe to run more than once; it refuses unknown or deactivated accounts):

```powershell
cd backend
.\.venv\Scripts\python.exe -m app.cli promote-admin teacher@example.kz
```

> `alembic downgrade` removes tables and **deletes their data**. Don't run it on a database with real users.

## 4. Run the project

**Backend** (first PowerShell window, from `backend`):

```powershell
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload --port 8000
```

**Frontend** (second PowerShell window, from the project folder):

```powershell
cd frontend
npm install
npm run dev
```

| What                  | URL                                   |
| --------------------- | ------------------------------------- |
| Frontend (open this)  | <http://localhost:5173>               |
| Backend               | <http://localhost:8000>               |
| Health                | <http://localhost:8000/api/health>    |
| Database health       | <http://localhost:8000/api/health/db> |
| Interactive API docs  | <http://localhost:8000/api/docs>      |

Open **http://localhost:5173** (use `localhost`, not `127.0.0.1`, so the cookies and the security origin check agree —
although `127.0.0.1` is also accepted in development). Click **Тіркелу / Зарегистрироваться** to create the first teacher account.

## 5. Run the tests

Backend (uses the separate `ustaz_insight_test` database; it refuses to run against any other database):

```powershell
cd backend
.\.venv\Scripts\python.exe -m pytest
```

Frontend:

```powershell
cd frontend
npm run typecheck   # TypeScript
npm test            # unit + component tests (validation, protected routes, session, logout, translation parity)
npm run build       # production build
```

## Authentication in short

- Passwords are hashed with **Argon2id**; plain passwords are never stored or logged.
- Tokens live only in **HttpOnly, SameSite=Strict cookies** (JavaScript can't read them; nothing in `localStorage`).
- Short-lived access token (15 min) + single-use, rotating refresh token (14 days) stored hashed in `refresh_sessions`.
- Logout revokes the session immediately. Replaying a used refresh token revokes the whole session.
- State-changing requests are CSRF-protected (double-submit token + Origin check).
- Every future private table must belong to a teacher (`owner_id`), taken from the verified token — see
  [docs/security.md](docs/security.md).

## Project structure

```
USTAZ-INSIGHT/
├── backend/
│   ├── app/
│   │   ├── main.py            # app factory, CORS
│   │   ├── api/               # routes: auth.py, health.py, deps.py (get_current_user, CSRF)
│   │   ├── core/              # config (env), security (Argon2/JWT), cookies, errors
│   │   ├── db/                # engine/session, Base, ownership mixin
│   │   ├── models/            # User, RefreshSession
│   │   ├── schemas/           # Pydantic request/response models
│   │   └── services/          # auth_service.py (register, login, refresh rotation, logout)
│   ├── migrations/            # Alembic (versions/0001_create_users_and_refresh_sessions.py)
│   ├── tests/                 # pytest suite
│   ├── alembic.ini, pytest.ini
│   └── requirements.txt, requirements-dev.txt
├── frontend/
│   └── src/
│       ├── components/        # Sidebar, Header, AuthForm, AuthRoutes (route guards), ErrorBoundary, ...
│       ├── hooks/             # useAuth, useI18n, useToast, useBackendHealth
│       ├── pages/             # Login, Register, Dashboard, Groups, Students, ...
│       ├── services/          # api client (CSRF, auto-refresh), auth, validation, demo data
│       ├── locales/{kz,ru}/   # translations (Kazakh default)
│       └── test/, *.test.ts(x)
├── docs/
├── .env.example
└── README.md
```

## Troubleshooting

| Problem | Fix |
| ------- | --- |
| Frontend shows "Сервер қолжетімсіз" (Kazakh) / "Сервер недоступен" (Russian) with Retry | Backend isn't running or can't reach PostgreSQL. Start it (step 4), check `http://localhost:8000/api/health/db`, click **Retry**. |
| Backend: `Invalid configuration - DATABASE_URL ... JWT_SECRET_KEY` | `backend\.env` is missing or incomplete. Redo step 2. |
| `password authentication failed for user "ustaz"` | Wrong password in `DATABASE_URL`. Fix `.env` (URL-encode special characters). |
| `connection refused` on port 5432 | PostgreSQL service isn't running (see the note in step 1). |
| `relation "users" does not exist` | You haven't run the migrations (step 3). |
| "Қауіпсіздік тексеруінен өтпеді" / security check failed | Open the app at `http://localhost:5173` (the address in `FRONTEND_URL`). |
| `pytest` stops with `TEST_DATABASE_URL is not set` | Add it to `backend\.env` (database name must end in `_test`). |
| `Port 5173` or `8000` already in use | Close the other window using the port. |
| Forgot to activate the venv? | Not needed: all commands call `.\.venv\Scripts\python.exe` directly. |

## Roadmap (not yet implemented)

Subjects, groups, students, assessments and results, Google Gemini analysis and recommendations,
Recharts analytics, report generation, rate limiting and password reset, Docker deployment.
