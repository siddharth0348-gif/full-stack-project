# 🚀 Sorting Visualizer - Full Stack Integration Guide

## 📋 Table of Contents
1. [Project Structure](#project-structure)
2. [Prerequisites](#prerequisites)
3. [Installation & Setup](#installation--setup)
4. [Backend Configuration](#backend-configuration)
5. [Frontend Integration](#frontend-integration)
6. [Database Setup](#database-setup)
7. [Running the Application](#running-the-application)
8. [API Documentation](#api-documentation)
9. [Dashboard Features](#dashboard-features)
10. [Troubleshooting](#troubleshooting)

---

## 📁 Project Structure

```
sorting-visualizer/
├── client/                          # Frontend (HTML, CSS, JS)
│   ├── index.html                  # Main sorting visualization page
│   ├── dashboard.html              # Analytics dashboard
│   ├── style.css                   # Styling
│   ├── sorting.js                  # Core sorting utilities & API integration
│   ├── bubble.js                   # Bubble Sort algorithm
│   ├── selection.js                # Selection Sort algorithm
│   ├── insertion.js                # Insertion Sort algorithm
│   ├── quick.js                    # Quick Sort algorithm
│   ├── merge.js                    # Merge Sort algorithm
│   └── api-service.js              # Backend API communication service
│
├── server/                          # Backend (Node.js + Express)
│   ├── package.json                # Dependencies
│   ├── server.js                   # Main Express server
│   ├── .env.example                # Environment variables template
│   ├── models/
│   │   └── SortingRun.js           # MongoDB schema & model
│   └── routes/
│       └── runRoutes.js            # API endpoints
│
└── README.md                        # Project documentation
```

---

## ✅ Prerequisites

Before you begin, ensure you have:

- **Node.js** (v14 or higher) - Download from https://nodejs.org
- **MongoDB** (v4.4 or higher) - Download from https://www.mongodb.com/try/download/community
- **npm** (comes with Node.js)
- **Git** (optional, for version control)
- **VS Code** or any text editor

### Verify Installation
```bash
node --version      # Should show v14+
npm --version       # Should show 6.0+
mongod --version    # Should show 4.4+
```

---

## 🔧 Installation & Setup

### Step 1: Navigate to Project Directory
```bash
cd c:\Users\siddh\Downloads\sorting-visualizer-main
```

### Step 2: Setup Backend

#### 2.1 Install Backend Dependencies
```bash
cd server
npm install
```

This will install:
- **express** - Web framework
- **mongoose** - MongoDB ODM
- **cors** - Cross-Origin Resource Sharing
- **dotenv** - Environment configuration
- **nodemon** - Auto-restart on file changes (dev)

#### 2.2 Configure Environment Variables
```bash
# Copy the example file
copy .env.example .env

# Edit .env with your settings
```

**.env Configuration:**
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/sorting-visualizer
CLIENT_URL=http://localhost:3000
NODE_ENV=development
```

**For MongoDB Atlas (Cloud):**
```
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/sorting-visualizer?retryWrites=true&w=majority
```

### Step 3: Setup Frontend

The frontend files are already in the `client/` directory. The `api-service.js` is configured to connect to `http://localhost:5000` by default.

#### To change the backend URL in `api-service.js`:
```javascript
const API_BASE = 'http://localhost:5000/api';  // Change this line
```

---

## 🗄️ Database Setup

### Option 1: MongoDB Local Installation

#### 1.1 Start MongoDB Server
```bash
# Windows
mongod

# Linux/Mac
mongod --fork --logpath /var/log/mongodb.log
```

#### 1.2 Verify MongoDB is Running
```bash
mongo
# You should see a MongoDB shell
# Type: exit
```

### Option 2: MongoDB Atlas (Cloud) - Recommended

1. Go to https://www.mongodb.com/cloud/atlas
2. Sign up for free account
3. Create a new cluster
4. Add your IP address to Network Access
5. Create a database user
6. Copy the connection string
7. Update your `.env` file with the connection string

### Verify Database Connection
Once the server starts, you'll see:
```
✅ MongoDB connected successfully
```

---

## 🎯 Backend Configuration

### MongoDB Schema (SortingRun)

Each sorting run stores:
```javascript
{
  algorithm: String,           // "Bubble Sort", "Quick Sort", etc.
  arraySize: Number,           // Size of array (5-1000)
  timeTaken: Number,           // Milliseconds
  comparisons: Number,         // Number of comparisons made
  swaps: Number,               // Number of swaps made
  arrayBefore: [Number],       // Original array values
  arrayAfter: [Number],        // Sorted array values
  userId: String,              // User identifier
  userAgent: String,           // Browser/device info
  timestamp: Date,             // When the run occurred
  createdAt: Date,             // Auto-created
  updatedAt: Date              // Auto-updated
}
```

### Express Server Architecture

```
┌─────────────────────────────┐
│   Frontend (Client)         │
│  index.html, dashboard.html │
└──────────┬──────────────────┘
           │ fetch() / HTTP
           ▼
┌─────────────────────────────┐
│   Express Server (5000)     │
├─────────────────────────────┤
│ Routes:                     │
│ POST /api/runs              │ ← Save run
│ GET /api/runs               │ ← Get all runs
│ GET /api/runs/:id           │ ← Get specific run
│ GET /api/runs/analytics/*   │ ← Analytics data
│ DELETE /api/runs/:id        │ ← Delete run
└──────────┬──────────────────┘
           │ MongoDB Protocol
           ▼
┌─────────────────────────────┐
│   MongoDB Database          │
│  sorting-visualizer(DB)     │
│  └─ SortingRun(Collection)  │
└─────────────────────────────┘
```

---

## 🌐 Frontend Integration

### How It Works

1. **User clicks sorting button** → `bubble.js`, `quick.js`, etc.
2. **Algorithm executes** → Counts comparisons & swaps
3. **Sorting completes** → `sendRunToBackend()` is called
4. **API Service sends data** → `api-service.js` uses fetch() to POST to `/api/runs`
5. **Backend receives & stores** → MongoDB saves the run
6. **Dashboard fetches data** → Shows analytics & charts

### Key Frontend Files

#### `api-service.js` - Backend Communication
```javascript
// Record a sorting run
await SortingAPIService.recordRun({
  algorithm: 'Bubble Sort',
  arraySize: 60,
  timeTaken: 1234,
  comparisons: 1800,
  swaps: 450,
  arrayBefore: [...],
  arrayAfter: [...]
});

// Get all runs
const result = await SortingAPIService.getAllRuns({ 
  algorithm: 'Quick Sort',
  limit: 50 
});

// Get analytics
const analytics = await SortingAPIService.getAnalyticsSummary();
```

#### `sorting.js` - Utilities
- `generateArray()` - Create visualization
- `swap(el1, el2)` - Swap elements & count
- `incrementComparisons()` - Track comparisons
- `sendRunToBackend()` - Send data after sorting
- `disableSortingBtn()` / `enableSortingBtn()` - UI control

#### Individual Sort Files
Each algorithm file (bubble.js, insertion.js, etc.):
1. Disables UI buttons
2. Records start time
3. Resets counter variables
4. Executes sorting with animations
5. Records end time
6. Sends run to backend via `sendRunToBackend()`
7. Re-enables UI buttons

---

## 🚀 Running the Application

### Terminal 1: Start MongoDB
```bash
mongod
# Output: waiting for connections on port 27017
```

### Terminal 2: Start Backend Server
```bash
cd server
npm start
# OR for development with auto-reload:
npm run dev
```

**Expected output:**
```
✅ MongoDB connected successfully
🚀 Server running on http://localhost:5000
📊 API endpoints available at http://localhost:5000/api/runs
```

### Terminal 3: Start Frontend (Simple HTTP Server)

#### Option A: Using Python (if installed)
```bash
cd client
python -m http.server 3000
# Or Python 3:
python -m http.server 3000
```

#### Option B: Using Node.js
```bash
npm install -g http-server
cd client
http-server -p 3000
```

#### Option C: Using VS Code Live Server
- Install "Live Server" extension in VS Code
- Right-click `index.html` → "Open with Live Server"

**Access the application:**
- 🎨 **Visualizer**: http://localhost:3000/index.html
- 📈 **Dashboard**: http://localhost:3000/dashboard.html

---

## 📡 API Documentation

### 1. POST /api/runs - Record a Sorting Run

**Request:**
```bash
curl -X POST http://localhost:5000/api/runs \
  -H "Content-Type: application/json" \
  -d '{
    "algorithm": "Bubble Sort",
    "arraySize": 60,
    "timeTaken": 1234,
    "comparisons": 1800,
    "swaps": 450,
    "userId": "user_123"
  }'
```

**Response:**
```json
{
  "success": true,
  "message": "Sorting run recorded successfully",
  "data": {
    "_id": "6549f52c...",
    "algorithm": "Bubble Sort",
    "arraySize": 60,
    "timeTaken": 1234,
    "comparisons": 1800,
    "swaps": 450,
    "timestamp": "2024-01-10T15:30:00.000Z"
  }
}
```

### 2. GET /api/runs - Fetch All Runs

**Request:**
```bash
GET /api/runs?algorithm=Bubble%20Sort&limit=10&skip=0&sortBy=timestamp

# Query Parameters:
# - algorithm: Filter by algorithm name
# - limit: Number of results (default: 50)
# - skip: Pagination offset (default: 0)
# - sortBy: Sort field (timestamp, timeTaken, arraySize)
```

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "_id": "6549f52c...",
      "algorithm": "Bubble Sort",
      "arraySize": 60,
      "timeTaken": 1234,
      "comparisons": 1800,
      "swaps": 450,
      "timestamp": "2024-01-10T15:30:00.000Z"
    }
    // ... more runs
  ],
  "pagination": {
    "total": 47,
    "limit": 10,
    "skip": 0,
    "pages": 5
  }
}
```

### 3. GET /api/runs/:id - Get Specific Run

**Request:**
```bash
GET /api/runs/6549f52c...
```

**Response:**
```json
{
  "success": true,
  "data": {
    "_id": "6549f52c...",
    "algorithm": "Bubble Sort",
    "arraySize": 60,
    "timeTaken": 1234,
    "comparisons": 1800,
    "swaps": 450,
    "arrayBefore": [45, 23, 78, 12, ...],
    "arrayAfter": [12, 23, 45, 78, ...],
    "userId": "user_123",
    "timestamp": "2024-01-10T15:30:00.000Z"
  }
}
```

### 4. GET /api/runs/analytics/summary - Get Analytics Summary

**Request:**
```bash
GET /api/runs/analytics/summary
```

**Response:**
```json
{
  "success": true,
  "data": {
    "totalRuns": 47,
    "statistics": [
      {
        "_id": "Bubble Sort",
        "count": 12,
        "avgTime": 1234.5,
        "minTime": 1000,
        "maxTime": 1500,
        "avgComparisons": 1800,
        "avgSwaps": 450
      },
      // ... other algorithms
    ],
    "fastestRun": {
      "_id": "6549f52c...",
      "algorithm": "Quick Sort",
      "timeTaken": 245,
      "timestamp": "2024-01-10T14:20:00.000Z"
    },
    "slowestRun": {
      "_id": "6549f52d...",
      "algorithm": "Bubble Sort",
      "timeTaken": 2567,
      "timestamp": "2024-01-10T15:45:00.000Z"
    }
  }
}
```

### 5. GET /api/runs/comparison/algorithms - Compare All Algorithms

**Request:**
```bash
GET /api/runs/comparison/algorithms
```

**Response:**
```json
{
  "success": true,
  "data": {
    "Bubble Sort": {
      "totalRuns": 12,
      "avgTime": 1234.5,
      "minTime": 1000,
      "maxTime": 1500
    },
    "Selection Sort": {
      "totalRuns": 10,
      "avgTime": 987.3,
      "minTime": 875,
      "maxTime": 1230
    },
    // ... other algorithms
  }
}
```

### 6. DELETE /api/runs/:id - Delete Specific Run

**Request:**
```bash
DELETE /api/runs/6549f52c...
```

**Response:**
```json
{
  "success": true,
  "message": "Sorting run deleted successfully"
}
```

---

## 📊 Dashboard Features

### Statistics Cards
- **Total Runs** - Count of all recorded sorting runs
- **Fastest Run** - Shortest execution time
- **Slowest Run** - Longest execution time
- **Most Used** - Most frequently used algorithm

### Charts & Visualizations

#### 1. Algorithm Performance Comparison (Bar Chart)
- Shows average execution time
- Compares all 5 algorithms
- Color-coded bars

#### 2. Time Distribution by Algorithm (Box Plot)
- Shows range of times
- Identifies outliers
- Statistical distribution

#### 3. Algorithm Usage Statistics (Doughnut Chart)
- Pie chart of algorithm usage
- Shows preference patterns
- Clickable legend

#### 4. Array Size Impact (Line Chart)
- Time vs. array size
- Shows performance scaling
- Trend analysis

#### 5. Recent Runs Table
- Last 50 sorting runs
- Sortable columns
- Delete individual runs
- Filter by algorithm

### Filter Options
- **Algorithm Filter** - View specific algorithm data
- **Sort By** - Newest, Fastest, or Largest Array
- **Refresh Button** - Manual data reload
- **Clear Data Button** - Delete all runs

---

## 🐛 Troubleshooting

### Issue 1: "Cannot find module 'express'"
```bash
# Solution: Install dependencies
cd server
npm install
```

### Issue 2: "MongoDB connection error"
```bash
# Check if MongoDB is running
# Terminal: mongod

# Verify connection string in .env
MONGODB_URI=mongodb://localhost:27017/sorting-visualizer

# If using MongoDB Atlas, ensure:
# - Username/password are correct
# - IP address is whitelisted
# - Connection string format is correct
```

### Issue 3: "CORS error" in browser console
```
Access to fetch at 'http://localhost:5000/api/runs' from origin 'http://localhost:3000' 
has been blocked by CORS policy
```

**Solution:** Ensure `.env` has correct CLIENT_URL:
```
CLIENT_URL=http://localhost:3000
```

### Issue 4: Dashboard shows "Offline"
```
✓ Backend server is running on port 5000
✓ MongoDB is connected
✓ No CORS errors in console
✓ API endpoints work in browser:
  - http://localhost:5000/api/health
  - http://localhost:5000/api/runs
```

### Issue 5: Charts not showing in dashboard
```
✓ Chart.js library is loaded (check Network tab)
✓ API is returning data (check Network tab in DevTools)
✓ No JavaScript errors in console
```

### Issue 6: "Connection refused" error
```bash
# Verify all three services are running:

# Terminal 1 - MongoDB
mongod
# Should show: "awaiting connections"

# Terminal 2 - Backend
npm run dev
# Should show: "Server running on 5000"

# Terminal 3 - Frontend
http-server -p 3000
# Should show: "Hit CTRL-C to stop"
```

### Debug Mode
To enable detailed logging, edit `server.js`:
```javascript
// Add detailed logging
app.use((req, res, next) => {
  console.log(`${req.method} ${req.path}`, req.body);
  next();
});
```

---

## 🔐 Security Considerations (Future Enhancement)

For production, add:

1. **Authentication** - User login/signup
2. **JWT Tokens** - Secure API access
3. **Rate Limiting** - Prevent abuse
4. **Input Validation** - Sanitize data
5. **HTTPS** - Encrypt traffic
6. **Environment Secrets** - Never commit .env

---

## 📈 Extension Ideas

### Features to Add:
1. **User Accounts** - Save personal statistics
2. **Leaderboards** - Best times per algorithm
3. **Comparisons** - Run multiple algorithms simultaneously
4. **Difficulty Levels** - Predefined array sizes/speeds
5. **Sound Effects** - Audio feedback on swaps
6. **Export Data** - CSV/JSON download
7. **Algorithm Explanations** - Educational content
8. **Code Snippets** - View actual algorithm code
9. **Performance Metrics** - Big O complexity info
10. **Real-time Multiplayer** - WebSocket support

---

## 📞 Support & Resources

- **Express.js Docs**: https://expressjs.com
- **MongoDB Guide**: https://docs.mongodb.com
- **Mongoose ODM**: https://mongoosejs.com
- **Chart.js**: https://www.chartjs.org
- **Bootstrap 5**: https://getbootstrap.com
- **Web APIs**: https://developer.mozilla.org/en-US/docs/Web/API

---

## 📝 Notes

- All times are in **milliseconds**
- Comparisons & swaps are counted during execution
- Backend stores array before/after for potential future visualization
- Dashboard auto-refreshes every 30 seconds
- Data is persistent in MongoDB until deleted

---

**Happy Sorting! 🎉**
