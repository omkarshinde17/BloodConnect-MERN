<div align="center">

# 🩸 BloodConnect

### *Real-time Blood Bank Management System*

[![MongoDB](https://img.shields.io/badge/MongoDB-6.0-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Express.js](https://img.shields.io/badge/Express.js-5.x-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-LTS-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Vite](https://img.shields.io/badge/Vite-8.x-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Socket.IO](https://img.shields.io/badge/Socket.IO-4.x-010101?style=for-the-badge&logo=socket.io&logoColor=white)](https://socket.io/)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-4.x-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![JWT](https://img.shields.io/badge/JWT-Auth-FB015B?style=for-the-badge&logo=jsonwebtokens&logoColor=white)](https://jwt.io/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> **BloodConnect** is a full-stack MERN application that connects **donors**, **hospitals**, and **blood banks** in real time — enabling faster, smarter, and life-saving blood management at scale.

</div>

---

## 📋 Table of Contents

- [✨ Features](#-features)
- [🛠️ Tech Stack](#️-tech-stack)
- [📁 Project Structure](#-project-structure)
- [✅ Prerequisites](#-prerequisites)
- [🚀 Getting Started](#-getting-started)
- [🔐 Environment Variables](#-environment-variables)
- [▶️ Running the App](#️-running-the-app)
- [👤 Default Admin Credentials](#-default-admin-credentials)
- [📡 API Reference](#-api-reference)
- [🔑 Role-Based Access](#-role-based-access)
- [📜 Available Scripts](#-available-scripts)
- [❓ Troubleshooting](#-troubleshooting)
- [🤝 Contributing](#-contributing)

---

## ✨ Features

| Feature | Description |
|---|---|
| 🧑‍🤝‍🧑 **Donor Management** | Register donors, track blood type, donation history |
| 🏥 **Hospital Portal** | Hospitals can raise and manage blood requests |
| 🗃️ **Blood Inventory** | Real-time blood stock tracking per blood group |
| 📡 **Live Notifications** | Socket.IO powered real-time alerts across all users |
| 🔒 **Role-Based Access** | Separate dashboards for Admin, Donor, Hospital, Organization |
| 📊 **Admin Dashboard** | Full system overview — users, requests, inventory stats |
| 📄 **PDF Reports** | Generate donation and request reports via PDFKit |
| 🔐 **JWT Auth** | Secure token-based authentication with bcrypt password hashing |

---

## 🛠️ Tech Stack

### Frontend
| Technology | Version | Purpose |
|---|---|---|
| React | 19 | UI Framework |
| Vite | 8.x | Build Tool & Dev Server |
| TailwindCSS | 4.x | Utility-first Styling |
| Framer Motion | 12.x | Animations |
| React Router DOM | 7.x | Client-side Routing |
| TanStack Query | 5.x | Server State Management |
| Axios | 1.x | HTTP Client |
| Socket.IO Client | 4.x | Real-time Communication |
| Lucide React | 1.x | Icon Library |

### Backend
| Technology | Version | Purpose |
|---|---|---|
| Node.js | LTS | Runtime Environment |
| Express.js | 5.x | Web Framework |
| MongoDB | 6.0 | NoSQL Database |
| Mongoose | 9.x | MongoDB ODM |
| Socket.IO | 4.x | Real-time WebSocket Server |
| JWT | 9.x | Authentication Tokens |
| bcryptjs | 3.x | Password Hashing |
| PDFKit | 0.18 | PDF Generation |
| Morgan | 1.x | HTTP Request Logger |
| Nodemon | 3.x | Dev Auto-restart |

---

## 📁 Project Structure

```
BloodConnect-MERN-main/
│
├── client/                        # ⚛️  React + Vite Frontend
│   ├── public/                    # Static assets
│   ├── src/
│   │   ├── assets/                # Images & icons
│   │   ├── components/            # Reusable UI components
│   │   │   └── ProtectedRoute.tsx # Auth guard for private routes
│   │   ├── context/               # React context providers
│   │   ├── hooks/                 # Custom React hooks
│   │   ├── pages/                 # Page-level components
│   │   │   ├── Home.tsx           # Landing page
│   │   │   ├── Login.tsx          # Login page
│   │   │   ├── Register.tsx       # Registration page
│   │   │   ├── AdminDashboard.tsx # Admin control panel
│   │   │   ├── DonorDashboard.tsx # Donor portal
│   │   │   ├── HospitalDashboard.tsx     # Hospital portal
│   │   │   └── OrganizationDashboard.tsx # Organization portal
│   │   ├── services/              # API service layer (Axios)
│   │   ├── App.tsx                # Root component & routes
│   │   ├── main.tsx               # React entry point
│   │   └── index.css              # Global styles
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
│
├── server/                        # 🟢  Node.js + Express Backend
│   ├── config/
│   │   └── db.js                  # MongoDB connection setup
│   ├── controllers/               # Business logic handlers
│   ├── middlewares/               # Auth & error middleware
│   ├── models/                    # Mongoose schemas
│   │   ├── User.js                # User model (Donor/Hospital/Admin)
│   │   ├── BloodRequest.js        # Blood request model
│   │   ├── Donation.js            # Donation record model
│   │   └── Inventory.js           # Blood inventory model
│   ├── routes/                    # API route definitions
│   │   ├── authRoutes.js          # Auth endpoints
│   │   ├── bloodRequestRoutes.js  # Blood request endpoints
│   │   ├── donationRoutes.js      # Donation endpoints
│   │   └── inventoryRoutes.js     # Inventory endpoints
│   ├── utils/
│   │   └── seedAdmin.js           # Auto-seeds admin on first run
│   ├── .env                       # ⚠️ Environment variables (not committed)
│   ├── index.js                   # Server entry point
│   └── package.json
│
├── docker-compose.yml             # 🐳 Docker setup (optional)
├── .gitignore
└── README.md
```

---

## ✅ Prerequisites

Make sure the following are installed on your system before running the project:

| Tool | Minimum Version | Check Command | Download |
|---|---|---|---|
| **Node.js** | 18+ (LTS) | `node -v` | [nodejs.org](https://nodejs.org) |
| **npm** | 9+ | `npm -v` | Comes with Node.js |
| **MongoDB** | 6.0+ | `mongod --version` | [mongodb.com](https://www.mongodb.com/try/download/community) |
| **Git** | 2.x+ | `git --version` | [git-scm.com](https://git-scm.com) |

> ⚠️ **MongoDB must be running** before you start the backend. You can start it with `mongod` in a terminal, or ensure the MongoDB Windows Service is active.

---

## 🚀 Getting Started

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/BloodConnect-MERN.git
cd BloodConnect-MERN
```

---

### 2️⃣ Set Up Environment Variables

Inside the `server/` folder, create a `.env` file:

```bash
# Windows
copy server\.env.example server\.env

# Mac/Linux
cp server/.env.example server/.env
```

Or create `server/.env` manually with the following content:

```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/bloodconnect
JWT_SECRET=bloodconnect_super_secret_jwt_key_2024

# Auto-created admin account on first run
ADMIN_NAME=System Admin
ADMIN_EMAIL=admin@bloodconnect.com
ADMIN_PASSWORD=admin123
```

> 🔒 **Never commit your `.env` file.** It's already in `.gitignore`.

---

### 3️⃣ Install Dependencies

**Backend:**
```bash
cd server
npm install
```

**Frontend:**
```bash
cd ../client
npm install
```

---

### 4️⃣ Start MongoDB

Make sure MongoDB is running locally:
```bash
# If not running as a service, start it manually:
mongod
```

---

## ▶️ Running the App

Open **two separate terminals** and run:

**Terminal 1 — Backend:**
```bash
cd server
npm run dev
```

Expected output:
```
[nodemon] starting `node index.js`
Server running in development mode on port 5000
MongoDB Connected: localhost
Admin User already exists, skipping seeding.
```

**Terminal 2 — Frontend:**
```bash
cd client
npm run dev
```

Expected output:
```
  VITE v8.x  ready in ~400ms
  ➜  Local:   http://localhost:5173/
```

🌐 Open your browser and go to → **[http://localhost:5173](http://localhost:5173)**

---

## 👤 Default Admin Credentials

On the **first server startup**, an admin account is automatically seeded:

| Field | Value |
|---|---|
| **Email** | `admin@bloodconnect.com` |
| **Password** | `admin123` |
| **Role** | `admin` |

> ✏️ Change these anytime by updating `ADMIN_EMAIL` and `ADMIN_PASSWORD` in `server/.env`.

---

## 📡 API Reference

Base URL: `http://localhost:5000`

### 🔐 Auth
| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| `POST` | `/api/auth/register` | Register a new user | ❌ |
| `POST` | `/api/auth/login` | Login & receive JWT | ❌ |

### 🩸 Donations
| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| `GET` | `/api/donations` | List all donations | ✅ |
| `POST` | `/api/donations` | Record a new donation | ✅ |

### 📋 Blood Requests
| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| `GET` | `/api/requests` | List all blood requests | ✅ |
| `POST` | `/api/requests` | Create a blood request | ✅ |
| `PUT` | `/api/requests/:id` | Update request status | ✅ Admin |

### 🗃️ Inventory
| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| `GET` | `/api/inventory` | Get current blood stock | ✅ |
| `PUT` | `/api/inventory` | Update blood inventory | ✅ Admin |

---

## 🔑 Role-Based Access

BloodConnect implements a 4-tier role system:

| Role | Capabilities |
|---|---|
| 👑 **Admin** | Full system access — manage users, inventory, requests, view reports |
| 🏥 **Hospital** | Raise blood requests, track request status, view inventory |
| 🧑‍🤝‍🧑 **Donor** | View personal donation history, respond to requests, update profile |
| 🏢 **Organization** | Manage organization-level blood drives and donors |

---

## 📜 Available Scripts

### Server (`/server`)
| Command | Description |
|---|---|
| `npm run dev` | Start server with auto-reload via Nodemon |
| `npm start` | Start server (production mode, no hot reload) |

### Client (`/client`)
| Command | Description |
|---|---|
| `npm run dev` | Start Vite dev server with HMR |
| `npm run build` | Build optimized production bundle |
| `npm run preview` | Preview production build locally |
| `npm run lint` | Run ESLint checks |

---

## ❓ Troubleshooting

<details>
<summary>❌ <strong>MongoDB not connected</strong></summary>

- Ensure MongoDB is installed: `mongod --version`
- Start the MongoDB service: run `mongod` in a terminal
- On Windows: Check **Services** → MongoDB should be "Running"
- Or use MongoDB Compass to verify connection at `mongodb://localhost:27017`

</details>

<details>
<summary>❌ <strong>Port 5000 already in use</strong></summary>

- Change `PORT=5001` (or any free port) in `server/.env`
- Restart the server

</details>

<details>
<summary>❌ <strong>npm install fails</strong></summary>

- Verify Node.js is installed: `node -v` (must be 18+)
- Delete `node_modules` and `package-lock.json`, then reinstall:
  ```bash
  rm -rf node_modules package-lock.json
  npm install
  ```

</details>

<details>
<summary>❌ <strong>Frontend shows blank / white page</strong></summary>

- Make sure **both** server (port 5000) and client (port 5173) are running
- Open browser DevTools (`F12`) → Console tab for specific errors
- Verify the backend is reachable: visit `http://localhost:5000/api/inventory`

</details>

<details>
<summary>❌ <strong>JWT / Unauthorized errors</strong></summary>

- Make sure `JWT_SECRET` is set in `server/.env`
- Clear browser `localStorage` and log in again

</details>

---

## 🐳 Docker (Optional)

A `docker-compose.yml` is included for containerized deployment:

```bash
docker-compose up --build
```

This will spin up the MongoDB, backend, and frontend services automatically.

---

## 🤝 Contributing

Contributions are welcome! Here's how:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m "Add amazing feature"`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License**.

---

<div align="center">

Built with ❤️ using the **MERN Stack**

⭐ **Star this repo** if you found it helpful!

</div>
