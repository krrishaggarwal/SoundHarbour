# SoundHarbour

A music streaming web application combining a listening experience with playlists, social discovery, and chat.

## Features

- Browse and play songs.
- Create and manage playlists.
- Upload songs through the application.
- Discover people, follow profiles, and chat in real time.

## Architecture

The frontend uses React, Vite, Redux Toolkit, and Tailwind CSS. The Express backend uses MongoDB and Mongoose, with Socket.IO for real-time interactions.

```text
React / Vite client
        |
   REST + Socket.IO
        |
   Express backend
        |
     MongoDB
```

## Run locally

Install Node.js with npm and have a MongoDB instance available.

```bash
npm ci --prefix backend
npm ci --prefix frontend
```

Configure the backend's local environment for the database and application settings. Start the services in separate terminals.

```bash
npm run dev --prefix backend
npm run dev --prefix frontend
```

Open the Vite URL printed in the frontend terminal.

## Repository guide

| Directory | Purpose |
| --- | --- |
| `frontend/src/` | Player, playlist, profile and chat interfaces |
| `backend/routes/` | Song, playlist, user, follow and chat endpoints |
| `backend/controllers/` | Application request handling |
| `Documentation/` | Project reports and diagrams |

## Build the frontend

```bash
npm run build --prefix frontend
```
