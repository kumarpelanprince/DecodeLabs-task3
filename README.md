# 🏋️ FitForge — Full Stack Application (MongoDB Atlas Integration)

> **Task 3 | DecodeLabs Full Stack Development Internship 2026**

FitForge is a production-ready, full-stack gym tracking application built for **Task 03: Database Integration** of the DecodeLabs Full Stack Development Internship.

This milestone upgrades FitForge from a flat-file API to a cloud-persisted, **MongoDB Atlas + Mongoose** powered system — completing the full MERN-style stack (without React). All data is now permanently stored in the cloud with schema validation, referential integrity, and aggregate query support.

---

## 📌 Project Overview

FitForge allows users to manage gym exercises, log workouts, and track fitness progress — all persisted in **MongoDB Atlas** (free tier). The frontend is a single-page glassmorphism app that communicates with the backend via `fetch()` REST calls.

---

## 📁 Complete Project Structure

```
fitforge-p4/
├── config/
│   └── db.js                    ← MongoDB Atlas connection (Mongoose)
├── controllers/
│   ├── exercisesController.js   ← Exercise CRUD logic
│   ├── workoutsController.js    ← Workout CRUD logic
│   └── progressController.js   ← Progress CRUD logic
├── models/
│   ├── Exercise.js              ← Mongoose schema + validation
│   ├── Workout.js               ← Mongoose schema + sub-documents
│   └── Progress.js              ← Mongoose schema + constraints
├── routes/
│   ├── exercises.js             ← REST routes for exercises
│   ├── workouts.js              ← REST routes for workouts
│   └── progress.js             ← REST routes for progress
├── public/
│   └── index.html              ← Complete SPA Frontend
├── .env                        ← Environment variables (NOT in git ⚠️)
├── .gitignore
├── package.json
├── server.js                  ← App entry point
└── README.md
```

---

## 🚀 Quick Start

### 1. Install Dependencies
```bash
npm install
```

### 2. Setup MongoDB Atlas (FREE)
1. Go to [https://cloud.mongodb.com](https://cloud.mongodb.com)
2. Sign up → Create a **FREE shared cluster (M0)**
3. Database Access → Add user → set username & password
4. Network Access → Add IP Address → **Allow Access from Anywhere** (`0.0.0.0/0`)
5. Clusters → Connect → Drivers → Copy the connection string

### 3. Configure `.env`
Create a `.env` file in the root directory:
```
PORT=5000
MONGO_URI=mongodb+srv://YOUR_USERNAME:YOUR_PASSWORD@cluster0.xxxxx.mongodb.net/fitforge?retryWrites=true&w=majority
NODE_ENV=development
```

### 4. Run the Server
```bash
npm run dev    # Development (auto-restart)
npm start      # Production
```

### 5. Open the App
```
http://localhost:5000
```
You should see **MongoDB Connected ✅** in the console.

---

## 🔗 API Reference

### Health Check
| Method | URL | Description |
|--------|-----|-------------|
| GET | `/api/health` | Check server + DB status |

### Exercises
| Method | URL | Description |
|--------|-----|-------------|
| GET | `/api/exercises` | Get all exercises |
| GET | `/api/exercises?category=Chest` | Filter by category |
| GET | `/api/exercises/:id` | Get single exercise |
| POST | `/api/exercises` | Create exercise |
| PUT | `/api/exercises/:id` | Update exercise |
| DELETE | `/api/exercises/:id` | Delete exercise |

### Workouts
| Method | URL | Description |
|--------|-----|-------------|
| GET | `/api/workouts` | Get all workouts |
| GET | `/api/workouts?status=completed` | Filter by status |
| GET | `/api/workouts/:id` | Get single workout |
| GET | `/api/workouts/stats/summary` | Aggregate statistics |
| POST | `/api/workouts` | Log new workout |
| PUT | `/api/workouts/:id` | Update workout |
| DELETE | `/api/workouts/:id` | Delete workout |

### Progress
| Method | URL | Description |
|--------|-----|-------------|
| GET | `/api/progress` | Get all entries |
| GET | `/api/progress?limit=7` | Get last N entries |
| GET | `/api/progress/:id` | Get single entry |
| GET | `/api/progress/stats/summary` | Latest weight + history |
| POST | `/api/progress` | Log new entry |
| PUT | `/api/progress/:id` | Update entry |
| DELETE | `/api/progress/:id` | Delete entry |

---

## 📤 GitHub Deployment

```bash
# 1. Initialize git
git init

# 2. Create .gitignore FIRST (VERY IMPORTANT ⚠️)
# Make sure .env is listed in .gitignore

# 3. Stage all files
git add .

# 4. Commit
git commit -m "Task 3: FitForge Full Stack — MongoDB Atlas + Mongoose integration complete"

# 5. Add your remote
git remote add origin https://github.com/YOUR_USERNAME/Task-3-Prince.git

# 6. Push
git push -u origin main
```

> ⚠️ `.env` is in `.gitignore` — it will **NOT** be pushed. Your `MONGO_URI` stays private.

---

## ☁️ Deploy to Render (Free Hosting)

1. Go to [https://render.com](https://render.com) → Sign up with GitHub
2. New → **Web Service** → Connect your `Task-3-Prince` repo
3. Settings:
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
4. **Environment Variables** → Add:
   - `MONGO_URI` = your full Atlas connection string
   - `NODE_ENV` = `production`
5. Deploy → App goes live at `https://fitforge-xxxx.onrender.com` 🚀

---

## ✅ Project 3 Compliance Checklist

| Requirement | Status | Evidence |
|---|---|---|
| Database schema designed | ✅ | 3 Mongoose schemas with typed fields |
| MongoDB Atlas integration | ✅ | `config/db.js` with `mongoose.connect()` |
| ORM/ODM used | ✅ | Mongoose (industry standard for MongoDB) |
| CREATE operation | ✅ | `POST /api/exercises`, `/workouts`, `/progress` |
| READ operation | ✅ | `GET /api/...` (all + by ID) |
| UPDATE operation | ✅ | `PUT /api/.../:id` |
| DELETE operation | ✅ | `DELETE /api/.../:id` |
| Data persistence | ✅ | MongoDB Atlas cloud storage |
| Schema validation | ✅ | `required`, `enum`, `min`, `max`, `minlength` |
| Error handling | ✅ | `try/catch` + `400`/`404`/`500` status codes |
| Environment config | ✅ | `dotenv` + `.env` file |
| RESTful API design | ✅ | Proper HTTP verbs + status codes |
| Frontend connected to DB | ✅ | `fetch()` calls to real API endpoints |
| Data integrity constraints | ✅ | Schema-level validation |
| Injection protection | ✅ | Mongoose parameterizes all queries |

---

*Developed for the 2026 Full Stack Summer Internship | Database Integration Milestone Completed ✅*
