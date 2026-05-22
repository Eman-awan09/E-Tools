# 📧 Email Tools Pro — MERN Stack

A full-featured email & URL utility toolkit built with MongoDB-optional MERN stack (Express + React). All four tools run on your local server with no AI required.

---

## 📁 Folder Structure

```
email-tools/
├── backend/
│   ├── controllers/
│   │   ├── emailController.js     # Remove duplicates + Shuffle logic
│   │   └── urlController.js       # URL cleaner + Email extractor logic
│   ├── routes/
│   │   ├── emailRoutes.js         # POST /api/emails/*
│   │   └── urlRoutes.js           # POST /api/urls/*
│   ├── server.js                  # Express entry point
│   └── package.json
│
├── frontend/
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── components/
│   │   │   └── CopyButton.js      # Reusable copy-to-clipboard button
│   │   ├── pages/
│   │   │   ├── RemoveDuplicates.js
│   │   │   ├── UrlCleaner.js
│   │   │   ├── ExtractEmails.js
│   │   │   └── ShuffleEmails.js
│   │   ├── styles/
│   │   │   └── global.css
│   │   ├── api.js                 # Axios API helper
│   │   ├── App.js                 # Navigation + routing
│   │   └── index.js
│   └── package.json
│
├── package.json                   # Root convenience scripts
└── README.md
```

---

## ✅ Prerequisites

- **Node.js** v16 or higher — https://nodejs.org
- **npm** (comes with Node.js)
- No MongoDB needed (all operations are stateless)

Check you have Node installed:
```bash
node -v    # should print v16+ 
npm -v     # should print 8+
```

---

## 🚀 Step-by-Step Setup

### Step 1 — Install backend dependencies

```bash
cd email-tools/backend
npm install
```

### Step 2 — Install frontend dependencies

```bash
cd email-tools/frontend
npm install
```

> This may take 1–3 minutes the first time (downloads React + all packages).

---

## ▶️ Running the App

You need **two terminals** open at the same time.

### Terminal 1 — Start the Backend (API server)

```bash
cd email-tools/backend
node server.js
```

You should see:
```
Server running on http://localhost:5000
```

### Terminal 2 — Start the Frontend (React app)

```bash
cd email-tools/frontend
npm start
```

Your browser will automatically open at:
```
http://localhost:3000
```

---

## 🛠 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/emails/remove-duplicates` | Analyze + deduplicate emails |
| POST | `/api/emails/shuffle` | Randomly shuffle email list |
| POST | `/api/urls/clean` | Remove duplicates + blocked domains |
| POST | `/api/urls/extract-emails` | Crawl URLs and extract emails |

---

## 🔧 Tool Details

### 1. Remove Duplicate Emails
- Paste any bulk email text (comma/newline/space separated)
- See **total**, **unique**, and **duplicate** counts
- View duplicate emails with their occurrence counts
- Click **Remove Duplicates** to get the final clean list

### 2. URL Cleaner & Duplicate Remover
- Paste URLs one per line
- Automatically removes: duplicate URLs, google.com, facebook.com (and all subdomains), and invalid URLs
- Shows what was removed vs what was kept

### 3. Extract Emails from URLs
- Paste website URLs (one per line)
- The server fetches each page and scrapes all email addresses
- Returns a combined unique list + per-URL breakdown
- Failed/unreachable URLs are reported separately

### 4. Shuffle Emails
- Paste any list of emails
- Uses Fisher-Yates (Knuth) shuffle — truly random
- Click "Shuffle Again" for a new random order
- Copy either the original or shuffled list

---

## ⚠️ Troubleshooting

**"Something went wrong. Is the server running?"**
→ Make sure the backend is running on port 5000 first.

**CORS errors in browser console**
→ The backend has CORS enabled. Make sure you're accessing the frontend at `localhost:3000`.

**URL extraction times out or fails**
→ Some sites block automated requests. The tool skips failed URLs and reports them.

**npm install fails**
→ Try `npm install --legacy-peer-deps` inside the frontend folder.

---

## 💡 No AI Required

All four tools work entirely with server-side logic (regex, HTTP fetching, array operations). No API keys or external AI services needed.
