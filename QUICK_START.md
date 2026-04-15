# ⚡ Quick Start Guide

**Get your full-stack sorting visualizer running in 5 minutes!**

## 🎯 Prerequisites
- Node.js (v14+)
- MongoDB (running locally or Atlas cloud)
- Terminal/Command line

## 🚀 Start These in Parallel (3 Terminals)

### Terminal 1: MongoDB
```bash
mongod
```
Wait for: `waiting for connections on port 27017`

### Terminal 2: Backend Server
```bash
cd server
npm install
npm run dev
```
Wait for: `✅ MongoDB connected successfully` and `🚀 Server running on http://localhost:5000`

### Terminal 3: Frontend
```bash
cd client

# Option A: Python HTTP server
python -m http.server 3000

# Option B: Node http-server
npm install -g http-server
http-server -p 3000

# Option C: VS Code Live Server (right-click index.html)
```

## 🌐 Access the App
- **Visualizer**: http://localhost:3000/index.html (or http://localhost:3000)
- **Dashboard**: http://localhost:3000/dashboard.html
- **Backend Health**: http://localhost:5000/api/health

## ⚙️ Configuration

### Edit `.env` file (Backend)
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/sorting-visualizer
CLIENT_URL=http://localhost:3000
NODE_ENV=development
```

### For MongoDB Atlas Cloud:
```
MONGODB_URI=mongodb+srv://YOUR_USERNAME:YOUR_PASSWORD@cluster.mongodb.net/sorting-visualizer
```

## ✨ Features Available Right Away

✅ **5 Sorting Algorithms** - Bubble, Selection, Insertion, Quick, Merge  
✅ **Data Tracking** - All runs saved to MongoDB  
✅ **Analytics Dashboard** - Charts and statistics  
✅ **Performance Metrics** - Time, comparisons, swaps tracked  
✅ **Responsive UI** - Desktop and mobile friendly  

## 🎮 Usage

1. **Adjust array size** with slider (5-100)
2. **Adjust speed** with speed slider  
3. **Click any sort button** to visualize
4. **View Dashboard** to see statistics and charts
5. **Refresh to see new data** in real-time

## 🔧 Troubleshooting

| Error | Solution |
|-------|----------|
| "Cannot find module" | Run `npm install` in server folder |
| "MongoDB connection error" | Start MongoDB with `mongod` |
| "CORS error" | Check `.env` CLIENT_URL is correct |
| Different port? | Change `PORT` in `.env` and access accordingly |

## 📊 What's Being Tracked?

Each sorting run records:
- ⏱️ Time taken (ms)
- 📊 Array size
- 🔄 Number of comparisons
- 🔀 Number of swaps
- 🕐 Timestamp
- 🆔 Algorithm name

## 📁 Key Files

```
client/
  ├─ index.html          Main visualization page
  ├─ dashboard.html      Analytics with charts
  ├─ api-service.js      Backend communication
  └─ [algorithm].js      Sorting implementations

server/
  ├─ server.js           Express server
  ├─ .env                Configuration
  ├─ models/
  │   └─ SortingRun.js   MongoDB schema
  └─ routes/
      └─ runRoutes.js    API endpoints
```

## 🎯 Next Steps

1. Explore the **visualizations** with different array sizes
2. Check the **Dashboard** for performance analytics
3. Review the **full setup guide** in `FULL_STACK_SETUP_GUIDE.md`
4. Consider **extensions** (leaderboards, users, etc.)

## 🌟 Pro Tips

- Use small arrays (20-30) to see the algorithm steps clearly
- Use large arrays (90+) to see performance differences
- Slow speed is great for understanding the algorithm
- Fast speed shows real performance metrics
- Dashboard updates automatically every 30 seconds

---

**That's it! You now have a fully functional full-stack sorting visualizer! 🎉**
