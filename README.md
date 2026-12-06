# BaatChat

BaatChat is a full-stack real-time chat application with a React frontend and Node.js backend. It supports personal and group messaging, authentication, online presence, notifications, and profile and chat management. The frontend provides the interactive chat experience, while the backend exposes REST APIs and Socket.IO events for live messages, typing, presence, unread counts, and message status. MongoDB stores users, chats, memberships, and messages.

The project is split into frontend and backend apps inside this monorepo so the full stack can be developed together, while each side can still be deployed or maintained independently.

## Project links

- Production app: https://baatchat.online/
- Full-stack repository: https://github.com/sunny8080/BaatChat
- Frontend repository: https://github.com/sunny8080/BaatChat-Frontend
- Backend repository: https://github.com/sunny8080/BaatChat-Backend
- API documentation: https://documenter.getpostman.com/view/19721099/2sBY4Jv2K2

## Tech Stack

### Frontend

- React 19
- TypeScript
- Vite
- Tailwind CSS
- React Router
- TanStack Query
- Zustand
- Socket.IO Client
- Axios
- Firebase Messaging

### Backend

- Node.js
- Express 5
- MongoDB and Mongoose
- Socket.IO
- JWT authentication
- Passport and Google auth support
- Firebase Admin
- Cloudinary and Multer
- Nodemailer, Mailtrap, and Mailgen
- Winston and Morgan logging

## Getting Started

### 1. Clone full stack repository

```bash
git clone  --recurse-submodules https://github.com/sunny8080/BaatChat.git
cd BaatChat/backend
```

### 2. Frontend

Run the frontend and backend in separate terminals.

```bash
cd frontend
npm install
npm run dev
```

### 3. Backend

```bash
cd backend
npm install
npm run dev
```

For production backend startup:

```bash
cd backend
npm start
```

Create the required environment files before starting the apps. The backend needs database, auth, email, upload, Firebase, and client URL configuration. The frontend needs API, socket, Google auth, and Firebase configuration.

## Run with Docker

Docker Compose is the recommended way to run the project. Run these commands from the repository root.

### Full stack in development mode

This starts the frontend with Vite hot reload, the backend with nodemon, and MongoDB. Optional Mongo Express is available at `http://localhost:8081`.

1. Create the backend environment file and add the required application secrets and service credentials:

   ```bash
   cp backend/.env.example backend/.env
   ```

   The development compose file supplies `MONGO_URI`, `PORT`, and `NODE_ENV`; keep the remaining required settings in `backend/.env`.

2. Create the frontend environment file. Set the backend URLs to the host-mapped Docker port:

   ```bash
   cp frontend/.env.example frontend/.env
   ```

   Set `VITE_BED_URL=http://localhost:5001` and `VITE_BED_API_URL=http://localhost:5001/api/v1` in `frontend/.env`.

3. Start the services:

   ```bash
   docker compose -f docker-compose.dev.yml up --build
   ```

Open the frontend at `http://localhost:5173` and the backend at `http://localhost:5001`. Stop with `Ctrl+C`; add `-d` to run in the background, then stop with `docker compose -f docker-compose.dev.yml down`.

### Full stack in production mode

The production compose file builds the frontend as static files served by Nginx and runs the backend. MongoDB is not included; configure a reachable MongoDB instance.

1. Create `backend/.env` from `backend/.env.example` and set `MONGO_URI` plus the required backend secrets and credentials. Set `PORT=5001` and configure `CORS_ORIGIN` and `FED_URL` for the frontend origin.
2. Create a root `.env` from `.env.example`. Set the `VITE_*` values to the frontend's public build-time configuration. `VITE_BED_URL` and `VITE_BED_API_URL` must point to a backend URL reachable by the user's browser; for local Docker, use `http://localhost:5001` and `http://localhost:5001/api/v1`.
3. Build and start from the repository root:

   ```bash
   docker compose up --build -d
   ```

Open `http://localhost:5173`. View logs with `docker compose logs -f`; stop with `docker compose down`.

### Run only one app

For the frontend by itself, create `frontend/.env` from `frontend/.env.example`, configure its `VITE_*` values, then run from `frontend/`:

```bash
docker compose up --build -d
```

For the backend by itself, first configure `backend/.env` as above, then run from `backend/`:

```bash
docker build -t baatchat-backend .
docker run --rm --name baatchat-backend --env-file .env -p 5001:5001 baatchat-backend
```

The backend needs a MongoDB instance reachable from the container. If MongoDB runs on the host, configure `MONGO_URI` with a host address reachable from Docker rather than `localhost`.

## Project Structure

```text
.
├── backend/   # Express API, Socket.IO server, and data models
├── frontend/  # React web application
├── docker-compose.yml      # Full-stack production containers
└── docker-compose.dev.yml  # Full-stack development containers and MongoDB
```

## Current Features

- User signup, login, logout, and protected routes
- Google authentication support
- Personal and group chats
- Real-time messaging with Socket.IO
- Online/offline presence and last-seen status
- Typing indicators
- Message status updates
- Push notification registration with Firebase Messaging
- User profile, username, contact, and password settings
- Profile and group avatar upload
- Group name, description, admin, member, leave, and delete flows
- Chat details panel with contact and group information
- File preview/download helpers for uploaded media

## Future Scope

- Audio calls
- Video calls (use SFU WebRTC architecture) (use mediasoup library)
- Screen Sharing
- Files section
- Reply to a message
- Reactions to chats/messages
- Implement Bloom Filter for checking username availability
- use Redis to store online users data
- Fetch contacts from gmail if user registered using gmail
- Provide feature to signup/login with Facebook, and fetch their facebook friends
- Update sent/delivered/read receipt
- Offline support (use Cached API and Indexed DB)
- update websocket to send and receive data in buffer/binary format instead of json format

## Preview Screenshots -

<img width="3024" height="1790" alt="image" src="https://github.com/user-attachments/assets/22de7c15-4a97-45ac-9444-c63455516f22" />

<img width="3024" height="1812" alt="image" src="https://github.com/user-attachments/assets/1945f990-edfc-4643-b244-a74bd1132b0c" />

<img width="3024" height="1804" alt="image" src="https://github.com/user-attachments/assets/844606c1-11da-42a8-8947-b0f83180e94a" />

<img width="3024" height="1782" alt="image" src="https://github.com/user-attachments/assets/178e57c8-5846-4a87-ad26-e0570d9cf18e" />

<img width="896" height="1398" alt="image" src="https://github.com/user-attachments/assets/c7f77e78-f737-4e20-b5f1-7db81ef7f65c" />

<img width="1138" height="1406" alt="image" src="https://github.com/user-attachments/assets/9d3aacd8-d6c7-41aa-8cd9-56ad5d19187e" />

<img width="3012" height="1782" alt="image" src="https://github.com/user-attachments/assets/0fbf3942-3e23-4fe8-8e04-7c7002082f08" />
