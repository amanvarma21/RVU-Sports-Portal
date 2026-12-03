# RVU Sports Portal

A full-stack sports management portal for RV University that brings varsity sports information and campus competitions into one place. Students and athletes can browse teams, rosters, match results, and tournaments, then register for competitions using their university account. Authorized staff can maintain the sports directory and tournament listings through a management dashboard.

The project separates the React user interface from an Express REST API. MongoDB stores account, sport, match, and tournament data, while API validation and role-based authorization control how that data is accessed and updated.

## Features

- Responsive React interface for sports, teams, rosters, match results, and tournaments.
- Student sign-in and registration restricted to `@rvu.edu.in` addresses.
- JWT authentication, bcrypt password hashing, and role-based access for staff actions.
- Staff dashboard for creating, editing, and deleting sports and tournaments.
- Tournament registration with duplicate-registration checks.
- REST API backed by MongoDB Atlas, with validation and centralized error handling.

## Technology

- **Frontend:** React 19, Vite 8
- **Backend:** Node.js, Express 4
- **Database:** MongoDB Atlas with Mongoose
- **Authentication:** JSON Web Tokens and bcrypt

## Project structure

The tree below lists the tracked project files; dependency folders, build output, and local environment secrets are excluded.

```text
rvu-sports/
├── .gitignore
├── package.json
├── package-lock.json
├── README.md
├── client/
│   ├── eslint.config.js
│   ├── index.html
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.js
│   ├── public/
│   │   ├── RVU-logo.svg
│   │   └── favicon.svg
│   └── src/
│       ├── App.css
│       ├── App.jsx
│       ├── index.css
│       ├── main.jsx
│       ├── assets/
│       │   └── images/
│       │       ├── Artboard 1.png
│       │       ├── Football.jpeg
│       │       ├── RVU-logo.svg
│       │       └── rvu-sports-logo.png
│       ├── components/
│       │   ├── AboutSection.jsx
│       │   ├── AuthStatusBar.jsx
│       │   ├── FeaturesSection.jsx
│       │   ├── Footer.jsx
│       │   ├── HeroSection.jsx
│       │   ├── LoginModal.jsx
│       │   ├── Navbar.jsx
│       │   ├── SportCard.jsx
│       │   ├── SportsSection.jsx
│       │   ├── ToastBanner.jsx
│       │   ├── TournamentCard.jsx
│       │   ├── TournamentsSection.jsx
│       │   └── staff/
│       │       ├── SportForm.jsx
│       │       ├── SportsManagement.jsx
│       │       ├── StaffDashboard.jsx
│       │       ├── StaffSidebar.jsx
│       │       ├── TournamentForm.jsx
│       │       └── TournamentManagement.jsx
│       └── services/
│           └── api.js
├── server/
│   ├── .env.example
│   ├── package.json
│   ├── package-lock.json
│   ├── test-api.js
│   ├── data/
│   │   └── db.json
│   └── src/
│       ├── app.js
│       ├── server.js
│       ├── config/
│       │   └── db.js
│       ├── controllers/
│       │   ├── authController.js
│       │   ├── sportsController.js
│       │   └── tournamentsController.js
│       ├── middleware/
│       │   ├── authMiddleware.js
│       │   └── errorHandler.js
│       ├── models/
│       │   ├── Match.js
│       │   ├── Sport.js
│       │   ├── Tournament.js
│       │   ├── User.js
│       │   └── database.js
│       └── routes/
│           ├── authRoutes.js
│           ├── sportsRoutes.js
│           └── tournamentsRoutes.js
```

## Run locally

Prerequisites: Node.js 18+ and npm.

1. Install dependencies from the repository root:

   ```bash
   npm run install:all
   ```

2. Create `server/.env` and configure the database:

   ```env
   MONGO_URI=your_mongodb_atlas_connection_string
   JWT_SECRET=your_long_random_secret
   PORT=5000
   CLIENT_URL=http://localhost:5173
   ```

3. Start the backend and frontend in separate terminals:

   ```bash
   npm run dev:server
   npm run dev:client
   ```

   The API runs at `http://localhost:5000` and the frontend at `http://localhost:5173`. On an empty database, the backend seeds sports, tournaments, match results, and demo accounts.

   **Local API note:** The frontend API client currently targets the deployed backend. To use your local backend, change `API_BASE_URL` in `client/src/services/api.js` to `http://localhost:5000/api`.

## Demo accounts

These accounts are created when the database is first seeded:

| Role | Email | Password |
|---|---|---|
| Student / Athlete | `aman.varma@rvu.edu.in` | `password123` |
| Coach / Staff | `coach.sharma@rvu.edu.in` | `password123` |
| Student | `kavya.nair@rvu.edu.in` | `password123` |

New student accounts can be provisioned using an official university email. Staff accounts must be provisioned by an administrator.

## API overview

All endpoints are prefixed with `/api`.

| Area | Endpoints |
|---|---|
| Authentication | `POST /auth/login`, `POST /auth/register`, `GET /auth/me` |
| Sports | `GET /sports`, `GET /sports/:id`, `GET /sports/matches/recent` |
| Sports management | `POST /sports`, `PUT /sports/:id`, `DELETE /sports/:id` (staff only) |
| Tournaments | `GET /tournaments`, `GET /tournaments/:id`, `POST /tournaments/:id/register` |
| Tournament management | `POST /tournaments`, `PUT /tournaments/:id`, `DELETE /tournaments/:id` (staff only) |

Protected endpoints require a Bearer token. Sports and tournament management endpoints require a staff, faculty, or admin role.

## Checks

```bash
npm run build:client
npm run lint:client
npm run test:server
```

The server test suite exercises API behavior, authentication, authorization, validation, and CRUD operations. It requires a working MongoDB connection configured in `server/.env`.


## Deployment

The frontend and backend are deployed on Render. The frontend calls the deployed backend API:

- **Frontend:** [rvu-sports-portal.onrender.com](https://rvu-sports-portal.onrender.com)
- **Backend API:** [rvu-sports-portal-backend.onrender.com](https://rvu-sports-portal-backend.onrender.com)

The backend connects to MongoDB Atlas using environment variables configured in Render.
