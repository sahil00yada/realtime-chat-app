# Realtime Chat App

A full-stack, real-time 1:1 messaging app built on the MERN stack with Socket.IO. Users sign up, see who's online, and exchange text and image messages that arrive instantly, with no refresh and no polling.

The backend also serves as the instrumented demo service for **[ObsAI](https://github.com/sahil00-dev/obs-ai)**, my AI root-cause-analysis tool: it can stream its logs to an ObsAI ingest endpoint and ships with OpenTelemetry dependencies for tracing.

## Features

- **Real-time messaging** over WebSockets (Socket.IO): messages are pushed to the receiver's socket the moment they're saved
- **Live online presence**: a server-side `userId → socketId` map is broadcast to all clients on connect and disconnect
- **JWT auth in httpOnly cookies** (`sameSite=strict`, `secure` in production), with a `protectRoute` middleware guarding all private routes
- **Passwords hashed** with bcrypt
- **Image messages and profile pictures** uploaded to Cloudinary
- **Persistent history** in MongoDB via Mongoose
- **32 UI themes** (DaisyUI) with the choice persisted per user
- Loading skeletons, toasts and a responsive layout
- **Optional log streaming** to an external observability endpoint (see below)

## Tech stack

| Layer    | Tech |
|----------|------|
| Frontend | React 18, Vite, Zustand, Tailwind CSS, DaisyUI, Axios, socket.io-client |
| Backend  | Node.js, Express, Socket.IO, JWT, bcryptjs, cookie-parser |
| Data     | MongoDB + Mongoose, Cloudinary (media) |
| Observability | OpenTelemetry SDK, custom log streamer to ObsAI |

## Architecture

```
React (Vite) ──REST (axios, cookie JWT)──▶ Express API ──▶ MongoDB
     ▲                                         │
     └──────────── Socket.IO events ◀──────────┘
                (newMessage, getOnlineUsers)
```

1. The client authenticates over REST; the server sets a JWT cookie.
2. On login the client opens a socket with its `userId`; the server records it and broadcasts the online-user list.
3. `POST /api/messages/send/:id` stores the message (uploading any image to Cloudinary), then emits `newMessage` directly to the receiver's socket if they're online.

## API

| Method | Route | Description |
|--------|-------|-------------|
| POST | `/api/auth/signup` | Create an account |
| POST | `/api/auth/login` | Log in (sets JWT cookie) |
| POST | `/api/auth/logout` | Clear session |
| PUT  | `/api/auth/update-profile` | Update profile picture 🔒 |
| GET  | `/api/auth/check` | Return the current user 🔒 |
| GET  | `/api/messages/users` | Users for the sidebar 🔒 |
| GET  | `/api/messages/:id` | Conversation with a user 🔒 |
| POST | `/api/messages/send/:id` | Send a text or image message 🔒 |

🔒 = requires authentication

## Getting started

**Prerequisites:** Node.js 18+, a MongoDB instance (local or Atlas), and a Cloudinary account.

```bash
git clone https://github.com/sahil00yada/realtime-chat-app.git
cd realtime-chat-app

# configure the backend
cp backend/.env.example backend/.env   # then fill in the values

# install and run (two terminals)
cd backend  && npm install && npm run dev
cd frontend && npm install && npm run dev
```

The app runs at http://localhost:5173 and the API at http://localhost:5001.

### Production build

```bash
npm run build    # installs both apps and builds the frontend
npm start        # Express serves the API and frontend/dist
```

## Environment variables

| Variable | Description |
|----------|-------------|
| `PORT` | API port (e.g. `5001`) |
| `MONGODB_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret used to sign auth tokens |
| `CLOUDINARY_CLOUD_NAME` / `CLOUDINARY_API_KEY` / `CLOUDINARY_API_SECRET` | Cloudinary credentials for image uploads |
| `NODE_ENV` | `development` or `production` |
| `OBS_INGEST_URL` | *(optional)* If set, every `console.log/warn/error` is also POSTed here as `{ message, level }`, which is how this app feeds logs into ObsAI |

## Project structure

```
backend/src
├── controllers/   auth + message handlers
├── middleware/    protectRoute (JWT verification)
├── models/        User, Message
├── routes/        /api/auth, /api/messages
├── lib/           db, socket, cloudinary, token utils
└── seeds/         demo users
frontend/src
├── pages/         Home, Login, SignUp, Profile, Settings
├── components/    Sidebar, ChatContainer, MessageInput, skeletons…
└── store/         Zustand stores (auth, chat, theme)
```
