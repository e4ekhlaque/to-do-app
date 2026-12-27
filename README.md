# To-Do App

A full-stack task manager built with React, Express, and MongoDB.

## Requirements

- Node.js
- MongoDB (local or hosted)

## Frontend

From the repository root, create a local environment file and start Vite:

```powershell
Copy-Item .env.example .env
npm install
npm run dev
```

Set `VITE_API_TODO` in `.env` to the backend URL.

## Backend

From `to-do backend`, create its local environment file and start the API:

```powershell
Copy-Item .env.example .env
npm install
npm start
```

Set `MONGO_URI` and a strong `JWT_SECRET`. Configure `CLIENT_URL` for the frontend. `RESEND_API_KEY` is needed for password-reset email delivery.

Do not commit either `.env` file. Use the `.env.example` files as templates.
