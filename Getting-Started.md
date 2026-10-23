##  Getting Started (Quick Setup Guide)

### Prerequisites
1. **Node.js** (v20+): Check with `node -v`
2. **PostgreSQL 16**: Ensure PostgreSQL is running on your machine.

---

### Step 1: Install Dependencies
```bash
npm install
```
*(Or `corepack pnpm install`)*

---

### Step 2: Configure Environment Variables
Copy `.env.example` to create your local `.env` file:
```bash
cp .env.example .env
```
Ensure your database credentials match your local PostgreSQL:
```env
PORT=3000
API_PREFIX=api/v1
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=postgres
DB_PASSWORD=your_password
DB_DATABASE=study_connect_db
DB_SYNCHRONIZE=true
JWT_SECRET=your_jwt_secret_here
RESEND_API_KEY=re_your_api_key_here
MAIL_FROM=onboarding@resend.dev
```

---

### Step 3: Run the Application in Development Mode
```bash
npm run start:dev
```

You will see:
```text
[Bootstrap] StudyConnect API is running on: http://localhost:3000/api/v1
[Bootstrap] Swagger API Docs available at: http://localhost:3000/docs
```

---

### Step 4: Run the Test Suite
```bash
npm test
```
*(All 9 test suites and 40 unit test assertions run in band and pass cleanly).*

