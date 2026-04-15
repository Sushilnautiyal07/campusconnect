# 🎓 CampusConnect AI

> **AI-powered college event and club management system**

A full-stack web application built with Node.js, Express, MongoDB, and EJS — featuring an AI recommendation engine, auto-tagging, and a chatbot.

---

## 📸 Features

| Feature | Description |
|---|---|
| 🔐 JWT Authentication | Secure login/signup for students and clubs |
| 🤖 AI Recommendations | Personalized events based on interests + history |
| 🏷️ Auto-Tagging | AI detects event category from description |
| 💬 CampusBot | Chatbot for event discovery |
| 📅 Event Management | Full CRUD for clubs |
| 📋 Registration System | Register/unregister with capacity tracking |
| 🔔 Notifications | Auto-notify students when relevant events are created |
| 📊 Club Dashboard | Analytics and attendee management |
| 🏢 Placement Section | Company hiring event support |
| 📱 Responsive Design | Works on all devices |

---

## 🛠️ Tech Stack

- **Backend:** Node.js, Express.js
- **Database:** MongoDB with Mongoose
- **Auth:** JWT (JSON Web Tokens) + bcryptjs
- **Templating:** EJS
- **File Uploads:** Multer
- **AI Engine:** Custom rule-based recommendation + keyword NLP (no external API needed)
- **Optional AI:** Gemini API integration ready

---

## 📁 Project Structure

```
campusconnect/
├── config/
│   ├── db.js              # MongoDB connection
│   ├── aiService.js       # 🤖 AI engine (recommendations, tagging, chatbot)
│   └── seed.js            # Database seeder with sample data
├── controllers/
│   ├── authController.js
│   ├── eventController.js
│   ├── registrationController.js
│   └── dashboardController.js
├── middleware/
│   └── auth.js            # JWT middleware
├── models/
│   ├── User.js
│   ├── Event.js
│   ├── Registration.js
│   └── Club.js
├── routes/
│   ├── index.js
│   ├── auth.js
│   ├── events.js
│   ├── registrations.js
│   ├── club.js
│   └── api.js
├── views/
│   ├── partials/
│   │   ├── header.ejs
│   │   └── footer.ejs
│   ├── auth/
│   │   ├── login.ejs
│   │   ├── signup.ejs
│   │   └── profile.ejs
│   ├── events/
│   │   ├── index.ejs
│   │   ├── detail.ejs
│   │   ├── create.ejs
│   │   └── edit.ejs
│   ├── dashboard/
│   │   ├── student.ejs
│   │   ├── club.ejs
│   │   └── my-registrations.ejs
│   ├── club/
│   │   └── attendees.ejs
│   ├── index.ejs
│   ├── 404.ejs
│   └── error.ejs
├── public/
│   ├── css/style.css
│   ├── js/main.js
│   └── uploads/
├── server.js
├── package.json
└── .env.example
```

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v16 or higher
- [MongoDB](https://www.mongodb.com/try/download/community) (local) or a free [MongoDB Atlas](https://www.mongodb.com/atlas) account

---

### Step 1 — Clone / Download

```bash
# If using git:
git clone <your-repo-url>
cd campusconnect

# Or just navigate to the project folder:
cd campusconnect
```

---

### Step 2 — Install Dependencies

```bash
npm install
```

---

### Step 3 — Configure Environment

```bash
# Copy the example env file
cp .env.example .env
```

Open `.env` and update:

```env
PORT=3000
MONGODB_URI=mongodb://localhost:27017/campusconnect
JWT_SECRET=your_super_secret_key_change_this
SESSION_SECRET=another_secret_key
GEMINI_API_KEY=your_gemini_key_here   # optional
```

**For MongoDB Atlas (cloud):**
```env
MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/campusconnect
```

---

### Step 4 — Seed Sample Data

```bash
npm run seed
```

This creates:
- 4 club accounts
- 4 student accounts  
- 10 sample events across various categories
- Sample registrations

---

### Step 5 — Start the Server

```bash
# Development (auto-reload):
npm run dev

# Production:
npm start
```

Open your browser: **http://localhost:3000**

---

## 🔑 Test Accounts

### 👨‍🎓 Student Accounts

| Name | Email | Password | Interests |
|---|---|---|---|
| Arjun Sharma | arjun@student.edu | password123 | Coding, Gaming, Science |
| Priya Patel | priya@student.edu | password123 | Music, Dance, Art |
| Rahul Gupta | rahul@student.edu | password123 | Sports, Coding, Business |
| Sneha Reddy | sneha@student.edu | password123 | Debate, Literature, Business |

### 🏢 Club Accounts

| Club | Email | Password | Category |
|---|---|---|---|
| CodeCraft Club | codecraft@campus.edu | password123 | Technical |
| Rhythm & Soul | rhythm@campus.edu | password123 | Cultural |
| Sports Committee | sports@campus.edu | password123 | Sports |
| E-Cell Campus | ecell@campus.edu | password123 | Academic |

---

## 🔌 API Endpoints

### Auth
```
POST /auth/signup       - Create account
POST /auth/login        - Login
GET  /auth/logout       - Logout
GET  /auth/profile      - View profile
POST /auth/profile      - Update profile
```

### Events
```
GET    /events          - All events (with filters)
GET    /events/:id      - Event detail
GET    /events/create   - Create form (club only)
POST   /events/create   - Create event (club only)
GET    /events/:id/edit - Edit form
PUT    /events/:id      - Update event
DELETE /events/:id      - Delete event
```

### Registrations
```
POST   /registrations/:eventId   - Register for event
DELETE /registrations/:eventId   - Unregister
GET    /registrations/my         - My registrations
```

### API (JSON)
```
POST /api/chatbot           - AI chatbot
POST /api/detect-category   - Auto-detect category from text
GET  /api/recommendations   - Get AI recommendations
GET  /api/events/search     - Live event search
```

---

## 🧠 AI Features Explained

### 1. Recommendation Engine
Located in `config/aiService.js` → `getRecommendations()`

**Algorithm:**
- +3 points if event category matches user's listed interests
- +2 points if matches a category the user has attended before
- +1 point if event is within 30 days
- +1 point if event has >20 registrations (popular)
- +0.5 per tag matching user's interest keywords

Events are ranked by score and top 6 are returned.

### 2. Auto-Tagging
Located in `config/aiService.js` → `extractTags()` and `detectCategory()`

**Algorithm:**
- Uses a keyword dictionary for 12 categories
- Scans title + description for keyword matches
- Multi-word keywords (e.g., "machine learning") score higher
- Returns top 10 relevant tags

### 3. CampusBot
Located in `config/aiService.js` → `getChatbotResponse()`

**Handles:**
- Category-based queries: "show coding events"
- Upcoming events: "what's happening this week?"
- Popular events: "show trending events"
- Placement: "show placement drives"
- Counts: "how many events?"
- Registration help
- Greetings

**Optional: Gemini API**
To use Google's Gemini API for smarter responses, add your key to `.env` and modify `getChatbotResponse()` in `aiService.js` to call the Gemini API for unrecognized queries.

---

## 🎨 Screenshots Guide

| Page | URL |
|---|---|
| Home | http://localhost:3000 |
| All Events | http://localhost:3000/events |
| Login | http://localhost:3000/auth/login |
| Signup | http://localhost:3000/auth/signup |
| Student Dashboard | http://localhost:3000/dashboard (as student) |
| Club Dashboard | http://localhost:3000/dashboard (as club) |
| Create Event | http://localhost:3000/events/create (as club) |
| My Registrations | http://localhost:3000/registrations/my |

---

## 🔧 Troubleshooting

**MongoDB connection error?**
- Ensure MongoDB is running: `sudo service mongod start` (Linux) or start MongoDB app (Mac/Windows)
- Or update `MONGODB_URI` in `.env` to use MongoDB Atlas

**Port already in use?**
- Change `PORT=3000` to `PORT=3001` in `.env`

**npm install fails?**
- Ensure Node.js v16+: `node --version`
- Try: `npm install --legacy-peer-deps`

**Seed script fails?**
- Ensure MongoDB is connected first
- Run: `node config/seed.js`

---

## 📦 Dependencies

```json
{
  "bcryptjs": "password hashing",
  "connect-flash": "flash messages",
  "cookie-parser": "JWT cookie parsing",
  "dotenv": "environment variables",
  "ejs": "templating engine",
  "express": "web framework",
  "express-session": "session management",
  "jsonwebtoken": "JWT auth",
  "method-override": "PUT/DELETE in forms",
  "mongoose": "MongoDB ODM",
  "multer": "file upload handling",
  "node-fetch": "HTTP requests (Gemini API)"
}
```

---

## 🚀 Deployment

### Deploy to Render (Free)

1. Push code to GitHub
2. Go to [render.com](https://render.com) → New Web Service
3. Connect your repo
4. Set environment variables in Render dashboard
5. Build command: `npm install`
6. Start command: `npm start`

### Deploy to Railway

1. Install Railway CLI: `npm install -g @railway/cli`
2. `railway login`
3. `railway init`
4. `railway add` (add MongoDB plugin)
5. `railway up`

---

## 👨‍💻 Developer Notes

- All AI logic lives in `config/aiService.js` — easy to extend
- To add Gemini API: modify `getChatbotResponse()` to call Gemini for unrecognized queries
- To add email notifications: integrate Nodemailer in `controllers/eventController.js`
- The recommendation algorithm can be upgraded to use collaborative filtering by adding a proper ML model

---

## 📄 License

MIT — Free to use for educational purposes.

---

**Built with ❤️ as a college major project | CampusConnect AI 2024**
