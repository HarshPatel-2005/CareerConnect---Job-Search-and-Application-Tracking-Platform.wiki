# Setup & Installation Guide

Follow these steps to run **CareerConnect** locally for development or testing.

---

## Prerequisites

Ensure the following tools are installed on your machine and updated to their latest versions:
- **Git**
- **Node.js** and **npm**
- **Docker & Docker Compose** (Docker Desktop on Windows/macOS, or Docker Engine + Compose plugin on Linux)

---

## 1. Clone the Repository

```bash
git clone [https://github.com/HarshPatel-2005/CareerConnect---Job-Search-and-Application-Tracking-Platform.git](https://github.com/HarshPatel-2005/CareerConnect---Job-Search-and-Application-Tracking-Platform.git)
cd CareerConnect---Job-Search-and-Application-Tracking-Platform
```

## 2. Install the Dependencies

Install all backend, testing, and utility packages defined in `package.json`:

```bash
npm install
```

## 3. Configure the Environment Variables

Copy the example environment template and configure your local settings:

```bash
cp .env.example .env
```

Open the `.env` and verify the variables match your local environment.

## 4. Running the Application

Start both the Dockerized MySQL database and the Node.js/Express server simultaneously:

```bash
npm run dev
```

- Once the containers and server intitialize, open your browser and navigate to: `http://localhost:3000`
- To stop the application, press `Ctrl+C` in your terminal and run `docker compose down` if you also wish to stop the database and AI containers.

## 5. Running the Automated Test Suite

CareerConnect uses Jest and Supertest for unit and API integration testing. To run all tests locally:

```bash
npm test
```

You can also run static analysis with:

```bash
npm run lint
```

## Troubleshooting:

If you find some of the AI features taking too long to process, please ensure that your computer has a powerful enough graphics card and that Docker does have the correct settings enabled to make use of it.
