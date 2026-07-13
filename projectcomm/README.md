# ConnectSphere — MERN Video Conferencing App

Real-time video conferencing and collaboration built on MongoDB, Express, React, Node.js, WebRTC, and Socket.io.

## Features
- Multi-user video calling (full-mesh WebRTC)
- Screen sharing
- File sharing (upload / download, 25 MB max)
- Collaborative whiteboard (real-time sync + persisted for late joiners)
- Live in-room chat (persisted per room)
- User authentication (JWT in httpOnly cookies, bcrypt passwords)

---

## ⚡ Quick Start

### Prerequisites
- **Node.js 18+** — https://nodejs.org
- **MongoDB** running locally — https://www.mongodb.com/try/download/community
  - OR a free cloud cluster: https://www.mongodb.com/atlas

---

### 1. Backend setup

```bash
cd backend

# IMPORTANT: create your .env from the template
cp .env.example .env
```

Open `backend/.env` and make sure every value is filled in:

```env
PORT=5000
NODE_ENV=development
CLIENT_URL=http://localhost:3000
MONGO_URI=mongodb://127.0.0.1:27017/video_conference_app
JWT_SECRET=pick_any_long_random_string_here
JWT_EXPIRES_IN=7d
COOKIE_SECRET=pick_another_long_random_string_here
```

> ❗ **The most common error** is forgetting to create `.env`.  
> If you see `MONGO_URI is not set` or `The uri parameter must be a string, got undefined`,  
> it means `.env` is missing or empty — run `cp .env.example .env` and fill it in.

```bash
npm install
npm run dev       # starts on http://localhost:5000
```

You should see:
```
✅  MongoDB connected: 127.0.0.1
🚀  Server running on http://localhost:5000 [development]
```

---

### 2. Frontend setup

```bash
cd frontend
cp .env.example .env   # values already correct for local dev
npm install
npm start              # starts on http://localhost:3000
```

---

### 3. Test with two users

Open `http://localhost:3000` in a normal browser window and an incognito window.  
Register two accounts → create a meeting in one → join with the room code in the other.

---

## Project structure

```
mern-video-conference/
├── backend/
│   ├── config/db.js              MongoDB connection (validates MONGO_URI at startup)
│   ├── models/                   User, Room
│   ├── middleware/auth.js        JWT protect middleware
│   ├── routes/                   authRoutes, roomRoutes, fileRoutes
│   ├── socket/socketHandler.js   WebRTC signaling + whiteboard/chat events
│   ├── server.js                 Entry point (validates env vars on boot)
│   └── .env.example              → copy to .env
└── frontend/
    ├── src/context/AuthContext.js
    ├── src/hooks/useWebRTC.js     Full-mesh RTCPeerConnection management
    ├── src/components/            VideoPlayer, Controls, Whiteboard, Chat, FileShare
    ├── src/pages/                 Login, Register, Lobby, Room
    └── .env.example               → copy to .env
```

## Push to GitHub

```bash
cd mern-video-conference
git init
git add .
git commit -m "feat: initial MERN video conferencing app"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

## Security notes
- Passwords hashed with bcrypt (12 rounds), never returned by the API
- JWTs stored in httpOnly, sameSite cookies (not localStorage)
- `helmet` hardens HTTP headers; CORS locked to `CLIENT_URL`
- Auth endpoints rate-limited against brute force
- File uploads: mime-type whitelist + 25 MB cap + randomised storage filenames
- WebRTC audio/video is end-to-end encrypted via DTLS-SRTP (mandatory in WebRTC) — the server only relays signaling, never raw media

## Production checklist
- Serve over HTTPS/WSS (required for `getUserMedia` outside localhost)
- Add a TURN server for users behind strict NATs (see `ICE_SERVERS` in `useWebRTC.js`)
- Generate strong random secrets for `JWT_SECRET` and `COOKIE_SECRET`
- Use MongoDB Atlas or a managed Mongo instance
- Switch Socket.io to a Redis adapter if scaling beyond one server
