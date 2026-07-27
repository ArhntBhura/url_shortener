# URL Shortener

A simple full-stack URL shortener with an Express/MongoDB backend and a React + Vite frontend.

## Project Structure

- `BACKEND/` - API, database connection, auth, and short URL logic
- `FRONTEND/` - React UI for creating and managing short links

## Setup

1. Install dependencies in both folders:
   - `cd BACKEND && npm install`
   - `cd ../FRONTEND && npm install`
2. Create a `.env` file in `BACKEND/` with:
   - `MONGO_URI`
   - `JWT_SECRET`
   - `APP_URL`
   - `NODE_ENV`

## Run

- Backend: `cd BACKEND && npm run dev`
- Frontend: `cd FRONTEND && npm run dev`

## Scripts

- Backend: `npm run start`, `npm run dev`
- Frontend: `npm run dev`, `npm run build`, `npm run lint`, `npm run preview`