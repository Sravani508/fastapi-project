# Full-Stack Enterprise Web Application Engine

A modern, high-performance, and secure full-stack enterprise web application architecture built using clean code patterns, automated software validation, and containerized deployment infrastructure.

## 🛠️ Technology Stack & Architecture

- **Backend API:** Python (FastAPI) providing rapid performance and asynchronous routing capabilities.
- **Data Layer & ORM:** SQLModel for seamless object-relational mapping to a PostgreSQL enterprise database.
- **Data Validation:** Strict structural runtime data validation via Pydantic.
- **Frontend UI:** React configured with TypeScript, Vite, Tailwind CSS, and shadcn/ui.
- **Automated Validation:** Test automation framework built with Pytest (Backend unit tests) and Playwright (End-to-End browser workflows).
- **Infrastructure & DevOps:** Containerized architecture via Docker Compose with Traefik routing reverse-proxy and automated HTTPS certificates.
- **CI/CD:** Automated builds, code testing, and continuous integration workflows powered by GitHub Actions.

## 📁 System Core Architecture

```text
├── .github/workflows/   # Automated CI/CD integration testing pipelines
├── backend/             # Python core backend code, models, schemas, and endpoints
│   ├── app/             # Application business logic and database routes
│   └── pyproject.toml   # Python package dependencies and workspace management
├── frontend/            # React user interface components and layouts
├── scripts/             # Development, setup, and configuration helper scripts
├── compose.yml          # Container configuration for system orchestration
└── .env                 # Application configuration and secure secret key storage
```

## 🚀 Quality Assurance & Software Validation

To ensure 100% adherence to software quality parameters and to minimize bugs, the project utilizes comprehensive automated test execution suites:

### Running Backend Unit Tests
Execute the backend verification test cases via Pytest to check APIs and data validity:
```bash
docker compose exec backend pytest
```

### Running End-to-End User UI Tests
Execute browser automation scenarios using Playwright to validate front-to-back operational workflows:
```bash
docker compose exec frontend npx playwright test
```

## 💻 Step-by-Step System Installation

Follow these steps to deploy and run the system locally for development or validation:

### 1. Clone the Codebase
Clone the project repository to your local operating environment:
```bash
git clone https://github.com
cd wipro-fastapi-project
```

### 2. Configure Environment Variables
Generate highly secure cryptographic tokens for your environment secrets:
```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
```
Create a `.env` configuration file in the root directory and update your parameters (`SECRET_KEY`, `POSTGRES_PASSWORD`, etc.) to initialize secure connections.

### 3. Build and Orchestrate Infrastructure
Build the system software images and stand up the backend, frontend, database, and reverse proxy layers simultaneously via Docker Compose:
```bash
docker compose up -d --build
```

The server interfaces will initialize on your local machine:
- **Interactive API Swagger Layouts:** `http://localhost/docs`
- **Frontend Admin Panel Layout:** `http://localhost`

---
*Developed as a high-performance blueprint demonstration for modern enterprise application standards.*
