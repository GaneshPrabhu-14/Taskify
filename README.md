# Taskify

A full-stack MERN task manager demonstrating REST API development with Express.js, API testing with Postman, and a React interface that reads and writes data through the API.

## Features

- Create an account and sign in with JWT bearer-token authentication.
- Store users and tasks in MongoDB; passwords are hashed with bcrypt.
- Create, view, edit, complete, and delete personal tasks.
- Organize tasks by to-do, in-progress, and completed status.
- Set low, medium, or high priority, a due date, description, and comma-separated tags.
- Search tasks and see completion progress.
- Enforce per-user task ownership on every task endpoint.
- Responsive React dashboard, loading and empty states, and clear API error feedback.
- Helmet security headers, authentication rate limiting, request validation, and centralized API errors.

## Project structure

```text
Exp9/
├── client/
│   ├── index.html
│   ├── vite.config.js
│   └── src/
│       ├── api/client.js
│       ├── components/TaskCard.jsx
│       ├── components/TaskModal.jsx
│       ├── context/AuthContext.jsx
│       ├── pages/AuthPage.jsx
│       ├── pages/Dashboard.jsx
│       ├── App.jsx
│       ├── main.jsx
│       └── styles.css
├── postman/Taskify.postman_collection.json
├── server/
│   ├── .env.example
│   └── src/
│       ├── config/db.js
│       ├── controllers/authController.js
│       ├── controllers/taskController.js
│       ├── middleware/auth.js
│       ├── middleware/errorHandler.js
│       ├── models/Task.js
│       ├── models/User.js
│       ├── routes/authRoutes.js
│       ├── routes/taskRoutes.js
│       ├── utils/asyncHandler.js
│       ├── app.js
│       └── server.js
├── package.json
└── README.md
```

## Requirements

- Node.js 18 or newer and npm.
- MongoDB running locally, or a MongoDB Atlas connection string.

## Run locally

1. Create `server/.env` by copying `server/.env.example`. Set `MONGODB_URI` to your MongoDB connection string and replace `JWT_SECRET` with a long, private random value.
2. Install dependencies from the project root:

   ```bash
   npm install
   ```

3. Start MongoDB if using a local database.
4. Start both the API (`http://localhost:5000`) and React app (`http://localhost:5173`):

   ```bash
   npm run dev
   ```

5. Open `http://localhost:5173` and create an account. Each account sees only its own tasks.

The client development server proxies `/api` requests to the Express API. For a different frontend origin, update `CLIENT_ORIGIN` in `server/.env`.

## Deploy both services to Render without a Blueprint

You can create the API and frontend separately in the Render dashboard from this same GitHub repository; a Blueprint is optional. Choose Render's **Free** instance option for the backend if it is available for your account.

### 1. Create the backend web service

1. In Render, choose **New + → Web Service**, connect GitHub if needed, and select this repository and branch.
2. Configure the service:

   | Setting | Value |
   |---|---|
   | Name | `taskify-backend-nf3o` |
   | Language/runtime | Node |
   | Root directory | `server` |
   | Build command | `npm install` |
   | Start command | `npm start` |
   | Instance type | Free, if available |

3. In **Environment Variables**, add:
   - `MONGODB_URI` — your MongoDB Atlas connection string.
   - `JWT_SECRET` — a long, random secret. Do not reuse or publish a real secret.
   - `CLIENT_ORIGIN` — set this to `https://taskify-frontend-j1tz.onrender.com`.
4. Create the service and wait for its deploy. The current backend URL is `https://taskify-backend-nf3o.onrender.com`. Check `https://taskify-backend-nf3o.onrender.com/api/health` returns `{"status":"ok","service":"Taskify API"}`.

### 2. Create the React static site

1. Choose **New + → Static Site**, select the same GitHub repository and branch.
2. Configure:

   | Setting | Value |
   |---|---|
   | Name | `taskify-frontend` |
   | Root directory | `client` |
   | Build command | `npm install && npm run build` |
   | Publish directory | `dist` |

3. Add the environment variable `VITE_API_URL` with the backend URL followed by `/api`: `https://taskify-backend-nf3o.onrender.com/api`.
4. Create the static site and wait for its deploy. The current frontend URL is `https://taskify-frontend-j1tz.onrender.com`.

### 3. Connect the services

1. Open the backend service's **Environment** settings and set `CLIENT_ORIGIN` to the static site's exact origin: `https://taskify-frontend-j1tz.onrender.com`.
2. Save the setting and redeploy the backend if Render does not redeploy it automatically.
3. If either service has a different hostname than the examples, make sure the static site's `VITE_API_URL` points to the actual backend URL. Save and redeploy the static site after changing it; Vite embeds this value during the frontend build.
4. In MongoDB Atlas **Network Access**, allow connections from the Render API. Prefer allowlisting Render's outbound IP addresses when available, and protect the database with a strong database-user password.
5. Test registration, sign-in, and task operations on the deployed frontend. Free web services may spin down when idle and take a little longer to respond on the first request.

The [`render.yaml`](./render.yaml) Blueprint is optional and is not needed for these manual dashboard steps. Free-tier availability and limits depend on Render's current offerings and your account.

## REST API

Base URL: `http://localhost:5000/api`

| Method | Endpoint | Auth | Purpose |
|---|---|---:|---|
| GET | `/health` | No | API health check |
| POST | `/auth/register` | No | Create account; returns user and JWT (201) |
| POST | `/auth/login` | No | Authenticate; returns user and JWT |
| GET | `/auth/me` | Yes | Get the signed-in user |
| GET | `/tasks` | Yes | List the signed-in user's tasks |
| POST | `/tasks` | Yes | Create a task (201) |
| PATCH | `/tasks/:id` | Yes | Update task fields |
| DELETE | `/tasks/:id` | Yes | Delete a task |

Send protected requests with `Authorization: Bearer <token>`. Task list filters are optional query parameters: `status` (`todo`, `in-progress`, `completed`), `priority` (`low`, `medium`, `high`), and `search`.

Example task JSON:

```json
{
  "title": "Finish Experiment 09 report",
  "description": "Test the API and connect the React frontend.",
  "status": "todo",
  "priority": "high",
  "dueDate": "2026-12-31",
  "tags": ["college", "web development"]
}
```

Errors are returned as JSON with a descriptive `message` and an appropriate HTTP status (for example 400 invalid input, 401 unauthenticated, 404 missing task, 409 duplicate account).

## Test with Postman

1. Start the API and MongoDB using the setup instructions.
2. In Postman, choose **Import** and select `postman/Taskify.postman_collection.json`.
3. Run **Health**, then **Register** (use an email not already registered) or **Login**.
4. The collection saves the returned JWT automatically. Run **Create task**, **List tasks**, **Update task**, and **Delete task** in order; Create task saves the task ID for later requests.
5. For another test account, change `testEmail` and `testPassword` in the collection variables.

## Build the frontend

```bash
npm run build
```

## Experiment record

**Aim:** Develop a full-stack web application by creating REST APIs using Express.js, testing endpoints using Postman, and integrating the backend with a React application that fetches and displays data dynamically.

**Program:** Taskify implements a React task-management client, an Express REST API, MongoDB persistence, and JWT-protected user accounts. The Postman collection demonstrates health, registration/login, current-user, task list/create/update/delete requests.

**Output:** A responsive personal task dashboard with account registration and login; task records persist in MongoDB and update dynamically through the REST API.

**Conclusion:** The experiment demonstrates the complete MERN request cycle: React sends HTTP requests to Express, Express validates/authenticates them and reads or writes MongoDB records, and JSON responses update the interface. Postman can independently verify the API endpoints and status codes.
