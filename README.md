# Collaborative Whiteboard

A real-time, guest-based collaborative whiteboard built with React, HTML5 Canvas, Socket.IO, Express, and MongoDB. Create or join a room with a shareable room code, then draw together with persisted board state.

## Live Demo

[https://collaborative-whiteboard-frontend-qbzp.onrender.com/](https://collaborative-whiteboard-frontend-qbzp.onrender.com/)

> Hosted on Render's free tier — the backend may take a few seconds to wake up on the first request after a period of inactivity.

## Features

- Create or join a room with a 6–32 character room code
- Guest identity and display name stored in the browser for the session
- Room membership with `OWNER` / `MEMBER` roles
- Real-time room presence and activity updates with Socket.IO
- Persistent rooms, members, and drawing objects stored in MongoDB
- Pencil and rectangle drawing tools
- Select, move, resize, erase, delete, and clear board objects
- Adjustable stroke color and width
- PNG export and a share-link button
- Optimistic board updates confirmed with Socket.IO acknowledgements
- Per-object revisions prevent stale updates from overwriting newer changes
- Reconnect automatically after a network interruption or browser refresh
- HTTP security middleware: Helmet, CORS, JSON request size limit, and rate limiting

## Tech Stack

| Area | Technology |
| --- | --- |
| Frontend | React, Vite, React Router, HTML5 Canvas |
| Real time | Socket.IO |
| Backend | Node.js, Express |
| Database | MongoDB with Mongoose |
| Security | Helmet, CORS, express-rate-limit |

## How It Works

```text
React Canvas client
        |
 REST API + Socket.IO
        |
Express / Socket.IO server
        |
MongoDB rooms, members, and drawing data
```

The client creates a `guestId` once per browser session and sends it in the Socket.IO handshake. Socket.IO assigns a new `socket.id` on refresh or reconnect, but the `guestId` lets the server recognize the same guest in the room.

Drawing changes use optimistic updates: the client updates the canvas immediately, sends a `whiteboard:operation` event, and receives an acknowledgement. The server persists valid operations, broadcasts them to the other room members, and rejects conflicting edits using object revisions.

## Data Model

Each room is stored as a single MongoDB document. Members and drawing objects are embedded arrays on that document, not separate collections.

```text
Room
├─ roomId              unique room code (indexed)
├─ lastActivity         timestamp of the most recent change
├─ members[]
│   ├─ guestId          stable per-browser-session identity
│   ├─ name
│   ├─ avatar
│   └─ role             "OWNER" | "MEMBER"
└─ drawingData[]
    ├─ id                client-generated object id
    ├─ revision          bumped on every accepted update, used for conflict checks
    ├─ type              "pencil" | "line" | "rectangle" | "circle" | "arrow" | "text"
    ├─ x, y, width, height
    ├─ points[]          { x, y } pairs, for freehand strokes
    ├─ text
    ├─ strokeColor, fillColor, strokeWidth, fontSize, fontFamily
```

## Project Structure

```text
client/                  React application
  src/components/        Room entry, whiteboard, toolbar, and canvas
  src/socket.js          Shared Socket.IO client and guest handshake
server/                  Express and Socket.IO server
  controllers/           Room HTTP handlers
  models/                MongoDB room schema
  routes/                Room API routes
  socket/                Room presence and whiteboard event handlers
  tests/                 Validation tests
  utils/                 Input validation helpers
```

## Run Locally

### Prerequisites

- Node.js 18 or later
- MongoDB running locally or a MongoDB Atlas connection string

### 1. Configure and start the backend

Create `server/.env`:

```env
PORT=8000
MONGODB_URI=mongodb://127.0.0.1:27017/collaborative_whiteboard
CLIENT_URI=http://localhost:5173
```

Then run:

```bash
cd server
npm install
npm run dev
```

### 2. Configure and start the frontend

Create `client/.env`:

```env
VITE_BACKEND_URL=http://localhost:8000
VITE_API_URL=http://localhost:8000/api/v1
```

Then run:

```bash
cd client
npm install
npm run dev
```

Open the Vite URL shown in the terminal, normally `http://localhost:5173`.

## HTTP API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/api/v1/rooms` | Create a room or join an existing room |
| `POST` | `/api/v1/rooms/join` | Create or join a room using a room code and guest identity |
| `GET` | `/api/v1/rooms/:roomId` | Get a room, its members, and persisted drawing data |

Room codes must contain 6–32 letters, numbers, underscores, or hyphens.

## Socket.IO Events

| Direction | Event | Purpose |
| --- | --- | --- |
| Client → Server | `room:join` | Join a room and receive the current board state; uses an acknowledgement |
| Client → Server | `whiteboard:operation` | Persist a `create`, `update`, `delete`, `clear`, or `replace` operation; uses an acknowledgement |
| Client → Server | `cursor:update`* | Send the guest's cursor coordinates |
| Server → Client | `whiteboard:sync` | Send persisted objects and room members to a joining client |
| Server → Client | `whiteboard:operation` | Send a persisted operation to the other clients in the room |
| Server → Client | `presence:update` | Send the connected-user list for a room |
| Server → Client | `cursor:update` / `cursor:remove`* | Broadcast or remove a connected user's cursor |
| Server → Client | `activity` | Announce joins, leaves, and board actions |

\* The server fully implements cursor broadcasting, but the current client does not emit or listen for these events, so live cursors are not yet visible in the UI.

## Security and Limits

- Helmet sets security-related HTTP headers.
- CORS permits origins specified by `CLIENT_URI`.
- JSON request bodies are limited to 1 MB.
- HTTP requests are rate-limited to 180 requests per 60 seconds per client/IP.
- Socket.IO operations validate room IDs and drawing object payloads before they are stored.
- Socket.IO event rate limiting is not currently implemented.

## Known Limitations

- No authentication. Guest identity (`guestId`) is generated client-side and never verified by the server — a room code is the only access control.
- Every drawing operation re-saves the entire room document in MongoDB, including the full `drawingData` array, rather than updating just the changed object.
- Presence tracking and Socket.IO broadcasting are held in server memory per process. Running more than one server instance requires a shared adapter (for example, `@socket.io/redis-adapter`) for presence and broadcasts to stay consistent across instances.
- Undo and redo replace the entire board state and broadcast to the whole room — an undo is not private to the user who triggered it.
- Automated tests currently cover input validation only (`server/tests/validation.test.js`); there is no automated integration or end-to-end test of the real-time collaboration flow.

## Verify

```bash
cd server
npm test

cd ../client
npm run build
```

For a collaboration check, open the same room in two browser windows. Draw, move, resize, delete, or clear an object in one window and verify that the other window updates. Refresh a window to confirm that the persisted board reloads and the guest reconnects.

## License

This project is available for personal and educational use. If you plan to publish this repository publicly, consider replacing this section with a standard open-source license (for example, MIT) so the terms are unambiguous, or state explicitly that all rights are reserved.