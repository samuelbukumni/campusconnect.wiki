## Phase 7: Cloud Deployment on Render.com,

Deploying the backend live on Render makes it available for testing and defense presentation:

### Step 1: Create a Managed PostgreSQL Database on Render
1. Go to [dashboard.render.com](https://dashboard.render.com/) and click **New +** ➔ **PostgreSQL**.
2. Set the Name to `campusconnect-db` and select the **Free Plan**.
3. Once created, copy the **Internal Database URL** (or individual credentials: Host, Port, User, Password, Database).

### Step 2: Create a Web Service on Render
1. Click **New +** ➔ **Web Service** and connect your GitHub repository (`samuelbukumni/campusconnect`).
2. Configure settings:
   * **Runtime:** `Node`
   * **Build Command:** `npm install && npm run build`
   * **Start Command:** `npm run start:prod`
   * **Plan:** `Free`

### Step 3: Add Environment Variables in Render Dashboard
Under the **Environment** tab of your Render Web Service, add:
* `NODE_ENV` = `production`
* `PORT` = `3000`
* `API_PREFIX` = `api/v1`
* `DB_HOST` = *(From your Render PostgreSQL)*
* `DB_PORT` = `5432`
* `DB_USERNAME` = *(From your Render PostgreSQL)*
* `DB_PASSWORD` = *(From your Render PostgreSQL)*
* `DB_DATABASE` = *(From your Render PostgreSQL)*
* `DB_SYNCHRONIZE` = `true`
* `JWT_SECRET` = *(A secure random secret key)*
* `RESEND_API_KEY` = *(Your Resend.com API Key)*
* `MAIL_FROM` = `onboarding@resend.dev`

### Step 4: Verify Live API
* **Health Check:** `https://your-app.onrender.com/api/v1/health`
* **Swagger Documentation:** `https://your-app.onrender.com/docs`