# 🚨 HelpLink
**Real-time community emergency response — for everyone, everywhere.**

Connect people in crisis with nearby helpers through live maps, instant SOS signals, and smart request broadcasting.

---

## 📌 Table of Contents

- [✨ Features](#-features)
- [🛠️ Tech Stack](#️-tech-stack)
- [📁 Project Structure](#-project-structure)
- [🚀 Getting Started](#-getting-started)
- [🔌 API Overview](#-api-overview)
- [👥 User Roles](#-user-roles)
- [⚙️ Environment Variables](#️-environment-variables)

---

## ✨ Features

| | Feature | Description |
|---|---|---|
| 🆘 | **One-tap SOS** | Hold 2 seconds to broadcast your GPS location — no account needed |
| 🗺️ | **Live Map** | See nearby open requests and available helpers update in real time |
| 📡 | **Smart Rebroadcast** | Unaccepted requests auto-expand their radius every 60 seconds |
| 🏥 | **Emergency Profiles** | Blood group, allergies, medications & contacts — snapshotted into every request |
| 🔄 | **Request Lifecycle** | Open → Accepted → Completed, with star ratings for helpers |
| 📱 | **OTP Verification** | Phone number verification for trusted, verified accounts |
| 🔗 | **Guest Tracking** | Shareable public link for live request status — no login needed |
| 🖼️ | **Media Uploads** | Attach incident images via Cloudinary |
| 🛡️ | **Admin Dashboard** | Manage users, issue warnings, soft/hard delete accounts, view all requests |

---

## 🛠️ Tech Stack

### ⚙️ Backend

| Package | Purpose |
|---|---|
| Node.js + Express 5 | Server & REST API |
| MongoDB + Mongoose | Database with `2dsphere` geospatial indexing |
| Socket.IO | Real-time map updates and request broadcasting |
| Cloudinary + Multer | Image upload & storage |
| JWT + bcryptjs | Authentication & password security |
| Helmet + express-rate-limit | Security hardening |
| express-validator | Input validation |

### 🎨 Frontend

| Package | Purpose |
|---|---|
| React 18 + Vite | UI framework & build tool |
| React Router v6 | Client-side routing |
| Tailwind CSS | Utility-first styling |
| Socket.IO Client | Real-time updates |
| Axios | HTTP client |
| react-hot-toast | Toast notifications |

---

## 📁 Project Structure

```
HelpLink/
├── backend/
│   ├── controllers/
│   ├── middleware/
│   │   ├── authMiddleware.js
│   │   └── upload.js
│   ├── models/
│   │   ├── User.js · Request.js · EmergencyProfile.js
│   │   ├── Warning.js · Counter.js
│   ├── routes/
│   │   ├── authRoutes.js · userRoutes.js · requestRoutes.js
│   │   ├── emergencyProfileRoutes.js · statsRoutes.js · profileRoutes.js
│   ├── services/
│   │   └── rebroadcastService.js
│   ├── utils/
│   │   ├── otpStore.js · idGenerator.js · distance.js · validators.js
│   ├── .env
│   ├── package.json
│   └── server.js
│
└── frontend/
    ├── public/
    │   └── HelpLink_logo.png
    ├── src/
    │   ├── components/
    │   │   ├── profile/               ← ProfileHeader · ProfileStats · ActivitySummary
    │   │   └── Navbar · RequestCard · EmergencyProfileForm · MapPreview · VerifyOTPModal · ...
    │   ├── context/                   ← AuthContext · SocketContext · RequestContext · WarningContext
    │   ├── pages/
    │   │   ├── LandingPage · Login · Register · Dashboard · MapView
    │   │   ├── CreateRequest · EmergencyProfilePage · ProfilePage
    │   │   └── TrackingPage · GuestTracking · AdminDashboard
    │   └── services/                  ← api.js · emergencyProfileService.js
    ├── package.json
    └── vite.config.js
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following before starting:

- ✅ Node.js v18+
- ✅ MongoDB — local instance or MongoDB Atlas
- ✅ A Cloudinary account

### Step 1 — Clone the repository

```bash
git clone https://github.com/your-username/helplink.git
cd helplink/HelpLink
```

### Step 2 — Backend setup

```bash
cd backend
npm install
```

Create a `.env` file inside `backend/`:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/helplink
JWT_SECRET=your_jwt_secret_here

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

NODE_ENV=development
```

Start the server:

```bash
# Development — with auto-reload
npm run dev

# Production
npm start
```

> 🟢 Server runs on `http://localhost:5000`

### Step 3 — Frontend setup

```bash
cd ../frontend
npm install
```

Create a `.env` file inside `frontend/`:

```env
VITE_API_URL=/api
```

```bash
npm run dev
```

> 🔵 Frontend runs on `http://localhost:5173`

The Vite dev server proxies `/api` and `/socket.io` to the backend automatically.

---

## 🔌 API Overview

All routes are prefixed with `/api`.

| Method | Route | Description |
|---|---|---|
| `POST` | `/api/auth/register` | Register a new user |
| `POST` | `/api/auth/login` | Log in and receive a JWT |
| `POST` | `/api/auth/send-otp` | Send OTP to phone number |
| `POST` | `/api/auth/verify-otp` | Verify OTP |
| `GET` | `/api/requests/nearby` | List open requests near a location |
| `POST` | `/api/requests` | Create a help request |
| `POST` | `/api/requests/sos` | Trigger SOS (guest or user) |
| `PATCH` | `/api/requests/:id/accept` | Accept a request |
| `PATCH` | `/api/requests/:id/complete` | Mark request as completed |
| `POST` | `/api/requests/:id/rate` | Rate a helper after completion |
| `GET` | `/api/users/nearby` | Get nearby available users |
| `GET` | `/api/stats/overview` | Platform-wide statistics |
| `GET` | `/api/requests/admin/all` | Admin — view all requests |

---

## 👥 User Roles

| Role | Capabilities |
|---|---|
| **guest** | Trigger SOS · track requests via public link · attach media |
| **user** | Everything guests can do · create detailed requests · emergency profile · rate helpers · view history |
| **admin** | Everything — manage users, issue warnings, delete accounts, monitor all requests and stats |

---

## ⚙️ Environment Variables

### Backend — `backend/.env`

| Variable | Description |
|---|---|
| `PORT` | Express server port (default: `5000`) |
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret key for signing JWTs |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |
| `NODE_ENV` | `development` or `production` |

### Frontend — `frontend/.env`

| Variable | Description |
|---|---|
| `VITE_API_URL` | Base URL of the backend API (default: `/api`) |

---

Built with ❤️ to help people help people · ISC License
