# System Architecture

CareerConnect follows a **client-server layered architecture** built around a RESTful Node.js/Express backend, a containerized MySQL relational database, a modular HTML/CSS/JavaScript frontend, and a containerized Generative AI service for resume analysis.

---

## Technology Stack

| Layer | Technologies | Role |
| :--- | :--- | :--- |
| **Frontend** | HTML5, Modular CSS, Vanilla JavaScript | Responsive multi-role UI for Job Seekers and Recruiters; communicates with backend via REST (`fetch`). |
| **Backend** | Node.js, Express.js | REST API routing, business logic, role-based access control (RBAC), and file upload handling. |
| **Database** | MySQL (Dockerized) | Persistent relational storage for users, profiles, resumes, job postings, applications, and notifications. |
| **Authentication** | JWT (JSON Web Tokens), `bcrypt` | Stateless session authentication and salted password hashing. |
| **Generative AI** | Ollama (Dockerized) running `qwen 2.5:3B-instruct`| Automated resume parsing, skill extraction, and resume/profile optimization feedback. |
| **Testing & CI/CD** | Jest, Supertest, ESLint, GitHub Actions | Automated unit/integration testing, static code linting, and PR merge gating. |

---

## High-Level System Flow

1. **Client Layer (`src/public`):** Renders role-specific dashboards (Job Seeker vs. Recruiter). Stores the authenticated JWT locally and attaches it via the `Authorization: Bearer <token>` header on protected API requests.
2. **API & Middleware Layer (`src/api`):**
   * **Auth Middleware:** Verifies JWT signatures.
   * **Controllers & Services:** Handle input validation, file storage for uploaded resumes, database queries, AI services, and notification triggers.
3. **Persistence Layer (`db/`):** A Docker-managed MySQL instance initialized via SQL schemas in `db/`, enforcing foreign-key integrity across users, jobs, applications, and company-follow relationships.
4. **AI Processing Pipeline:** When a user requests an AI Resume Review, the backend extracts text from the stored resume file and sends a structured prompt to the ollama container, returning categorized improvement suggestions or extracted skills and experience.

---

## Repository Layout

```text
CareerConnect/
├── .github/workflows/          # GitHub Actions CI pipeline (test.yml)
├── AI-Log/                     # Individual team member Generative AI usage logs
├── db/                         # MySQL initialization schemas (init.sql, applications.sql) and migration runner (migrate.js)
├── docs/                       # API documentation (API/auth.md) and team workflow guidelines (team-processes.md)
├── meeting-minutes/            # Chronological team meeting records
├── sprint-deliverables/        # Sprint plans, reports, and individual contribution logs
├── src/
│   ├── api/                    # Express backend
│   │   ├── controllers/        # Request handlers (auth, jobs, applications, resumes, candidates, archive, invites, profile, recruiter)
│   │   ├── db/                 # Persistence helpers (resumeStore.js)
│   │   ├── middleware/         # JWT authentication and 404 error-handling middleware
│   │   ├── routes/             # REST API endpoint definitions
│   │   ├── services/           # Business & background services (aiResumeService.js, deadlineReminders.js)
│   │   ├── utils/              # Shared utilities (jwt.js)
│   │   ├── app.js              # Express app configuration and middleware wiring
│   │   └── server.js           # HTTP server entry point
│   ├── config/                 # Database connection configuration (db.js)
│   └── public/                 # Static frontend served by Express
│       ├── css/                # Modular stylesheets (base/, components/, layouts/, pages/)
│       ├── js/                 # Client-side page scripts, API fetch calls, and UI state logic
│       └── *.html              # Multi-page HTML views (Job Seeker, Recruiter, Auth, Settings)
├── tests/
│   ├── browser/                # Playwright end-to-end browser tests (*.spec.js)
│   ├── integration/            # MySQL database integration tests (*.mysql.js)
│   └── *.test.js               # Jest & Supertest unit and API route tests
├── .env.example                # Template for required environment variables
├── docker-compose.yml          # Container orchestration for the MySQL database
├── eslint.config.mjs           # ESLint static analysis configuration
├── playwright.config.js        # Playwright E2E test configuration
└── package.json                # Node.js dependencies and npm scripts
```

## Security & CI/CD Safeguards

- **Password Security**: Passwords are never stored in plain text, all credentials are salted and hashed using `bcrypt` prior to databases insertion.
- **Route Protection**: Protected endpoints validate JWT expiration and payload integrity before executing controller logic.
- **Continuous Integration**: Every pull request triggers a GitHub Actions workflow that spins up the test environment, runs ESLint static analysis and the full Jest/Supertest suite.