# ✅ Full-Stack Sorting Visualizer - Getting Started Checklist

## 🎯 Phase 1: Pre-Installation Checks (5 mins)

### System Prerequisites
- [ ] Node.js v14+ installed (`node --version`)
- [ ] npm v6+ installed (`npm --version`)
- [ ] MongoDB v4.4+ installed (`mongod --version`)
- [ ] Git installed (optional)
- [ ] Text editor or VS Code ready

### Download & Navigation
- [ ] Project downloaded from sorting-visualizer-main
- [ ] Terminal/Command Prompt open
- [ ] Current directory: `c:\Users\siddh\Downloads\sorting-visualizer-main`

---

## 🔧 Phase 2: Backend Setup (5-10 mins)

### Install Backend Dependencies
```bash
cd server
npm install
```
- [ ] No errors during `npm install`
- [ ] `node_modules/` folder created
- [ ] `package-lock.json` created

### Configure Environment Variables
```bash
# Copy template (Windows Command Prompt)
copy .env.example .env

# Or copy template (PowerShell)
Copy-Item .env.example -Destination .env
```
- [ ] `.env` file created in server folder
- [ ] Content matches `.env.example`
- [ ] File is in `server/` directory

### Verify Backend Files
- [ ] `server/server.js` exists
- [ ] `server/models/SortingRun.js` exists
- [ ] `server/routes/runRoutes.js` exists
- [ ] `server/.env` created from template
- [ ] `server/package.json` has all dependencies

---

## 💾 Phase 3: Database Setup (5-15 mins)

### MongoDB Installation Verification
```bash
mongod --version
```
- [ ] MongoDB version 4.4 or higher

### Choose One Database Option

#### Option A: Local MongoDB
```bash
# Start MongoDB
mongod
```
- [ ] MongoDB running on port 27017
- [ ] See message: "waiting for connections on port 27017"
- [ ] Keep this terminal running

#### Option B: MongoDB Atlas (Cloud)
1. [ ] Account created at mongodb.com/cloud/atlas
2. [ ] Free cluster created
3. [ ] IP address whitelisted in Network Access
4. [ ] Database user created
5. [ ] Connection string copied
6. [ ] Updated in server/.env:
   ```
   MONGODB_URI=mongodb+srv://USERNAME:PASSWORD@cluster.mongodb.net/sorting-visualizer
   ```

### Database Verification
```bash
# If using local MongoDB
mongo
# Should see MongoDB shell
# Type: exit
```
- [ ] MongoDB connection confirmed

---

## 🌐 Phase 4: Frontend Setup (2 mins)

### Verify Frontend Files
- [ ] `client/index.html` exists
- [ ] `client/dashboard.html` exists
- [ ] `client/api-service.js` exists
- [ ] `client/sorting.js` exists
- [ ] All algorithm files present (bubble.js, selection.js, etc.)
- [ ] `client/style.css` exists

### Check API Service Configuration
- [ ] Open `client/api-service.js`
- [ ] Check line 1: `const API_BASE = 'http://localhost:5000/api'`
- [ ] Should match your backend URL and port

---

## 🚀 Phase 5: Launch Services (3 Terminal Windows)

### Terminal 1: MongoDB
```bash
mongod
# Expected output includes:
# "waiting for connections on port 27017"
```
- [ ] MongoDB running ✅
- [ ] Keep terminal open
- [ ] Window title shows: mongod

### Terminal 2: Backend Server
```bash
cd c:\Users\siddh\Downloads\sorting-visualizer-main\server
npm run dev
# OR: npm start
# Expected output:
# ✅ MongoDB connected successfully
# 🚀 Server running on http://localhost:5000
```
- [ ] No errors during startup
- [ ] "MongoDB connected" message shown
- [ ] "Server running" message shown
- [ ] Server listening on port 5000
- [ ] Keep terminal open

### Terminal 3: Frontend Server
```bash
cd c:\Users\siddh\Downloads\sorting-visualizer-main\client

# Option A: Python 3
python -m http.server 3000

# Option B: Node http-server
npm install -g http-server
http-server -p 3000

# Option C: VS Code Live Server
# Right-click index.html → "Open with Live Server"

# Expected output:
# Server running on http://localhost:3000
# or confirmation message
```
- [ ] No errors during startup
- [ ] Server running on port 3000
- [ ] Keep terminal open

---

## 🎨 Phase 6: Application Access (2 mins)

### Test Main Visualizer
```
URL: http://localhost:3000/index.html
or:  http://localhost:3000
```
- [ ] Page loads successfully
- [ ] No console errors (F12 → Console)
- [ ] Array bars visible
- [ ] Buttons visible (New Array, Sort buttons)
- [ ] Size and Speed sliders visible
- [ ] "View Dashboard" button visible
- [ ] Connection status shows "● Connected" (green)

### Test Backend Health
```
URL: http://localhost:5000/api/health
```
- [ ] Response: `{"status":"Server is running ✅"}`
- [ ] HTTP 200 status code

### Test API
```
Try this in browser:
http://localhost:5000/api/runs
```
- [ ] Returns JSON with empty data array (initially)
- [ ] HTTP 200 status code

---

## ✨ Phase 7: Test Sort Algorithm (5 mins)

### Run a Sorting Test
1. [ ] Go to http://localhost:3000
2. [ ] Click "Bubble Sort" button
3. [ ] Watch visualization animate
4. [ ] See success alert message
5. [ ] Check browser console (F12)
   - [ ] Should see logs indicating API call
   - [ ] Should see success message

### Verify Data Saved
```
URL: http://localhost:5000/api/runs
```
- [ ] Now shows 1 record in data array
- [ ] Contains: algorithm, arraySize, timeTaken, etc.
- [ ] Document has _id field

### Check Dashboard
```
URL: http://localhost:3000/dashboard.html
```
- [ ] Dashboard page loads
- [ ] Statistics cards show data
- [ ] "Total Runs: 1" or higher
- [ ] Charts attempt to render
- [ ] Recent Runs table shows your sort

---

## 📊 Phase 8: Dashboard Testing (5 mins)

### Test Dashboard Features
- [ ] **Statistics Cards** display data
- [ ] **Algorithm filter** shows all 5 options
- [ ] **Sort by filter** shows multiple options
- [ ] **Refresh button** works (page updates)
- [ ] **Charts load** (bar, doughnut, line, box)
- [ ] **Recent runs table** shows records
- [ ] **Delete button** on runs works

### Test Data Persistence
1. [ ] Run 3-4 different sorting algorithms
2. [ ] Check dashboard - should show all runs
3. [ ] Refresh page - data persists
4. [ ] Close and reopen dashboard - data still there

---

## 🐛 Phase 9: Troubleshooting (As Needed)

### If MongoDB Error
```
Error: connect ECONNREFUSED 127.0.0.1:27017
```
- [ ] Check: Is mongod running in Terminal 1?
- [ ] Run: `mongod` command
- [ ] Verify: "waiting for connections" message
- [ ] Restart: Backend server after MongoDB starts

### If Backend Error
```
Error: Cannot find module 'express'
```
- [ ] Check: Did `npm install` complete?
- [ ] Check: Are you in `server/` directory?
- [ ] Run: `npm install` again
- [ ] Check: node_modules folder exists

### If API Error
```
Failed to fetch: CORS error
```
- [ ] Check: Backend running on 5000?
- [ ] Check: Frontend running on 3000?
- [ ] Check: server/.env CLIENT_URL=http://localhost:3000
- [ ] Restart: Backend server

### If Charts Don't Show
```
Console shows: "Cannot read property of undefined"
```
- [ ] Check: Data in /api/runs? (run at least 1 sort)
- [ ] Check: Chart.js library loads (Network tab)
- [ ] Check: No console JavaScript errors
- [ ] Refresh: Page and try again

---

## 📚 Phase 10: Verify Complete Setup

### Startup Command Quick Reference
```bash
# Terminal 1
mongod

# Terminal 2
cd server && npm run dev

# Terminal 3
cd client && python -m http.server 3000
```
- [ ] All 3 commands bookmarked or noted

### Access Points
```
Visualizer:  http://localhost:3000/index.html
Dashboard:   http://localhost:3000/dashboard.html
API Health:  http://localhost:5000/api/health
All Runs:    http://localhost:5000/api/runs
```
- [ ] All URLs tested and working

### Files Location
- [ ] Know location of all key files
- [ ] Can find and modify `.env`
- [ ] Can find `api-service.js` if needed
- [ ] Know where sorting algorithms located

---

## 📖 Phase 11: Read Documentation

### Essential Reading
- [ ] Skim: QUICK_START.md (5 mins)
- [ ] Review: FULL_STACK_SETUP_GUIDE.md sections 1-4
- [ ] Reference: API Documentation section
- [ ] Bookmark: FULL_STACK_SETUP_GUIDE.md

### File Guide
- [ ] Understand: client/ folder contents
- [ ] Understand: server/ folder contents
- [ ] Know: What each sorting file does
- [ ] Know: What api-service.js does

---

## 🎯 Phase 12: Ready to Use!

### You Can Now:
- [ ] View sorting visualizations with 5 algorithms
- [ ] Control array size and speed
- [ ] Watch real-time sorting animations
- [ ] See data saved to database
- [ ] View analytics dashboard
- [ ] Filter and sort historical data
- [ ] See performance charts
- [ ] Track metrics (time, comparisons, swaps)

### You Understand:
- [ ] How to start all 3 services
- [ ] How to access frontend and backend
- [ ] How data flows: Frontend → Backend → MongoDB
- [ ] How to view data in API responses
- [ ] How to use the dashboard

---

## 🚀 Phase 13: Next Steps (Optional)

### Learn More
- [ ] Review sorting algorithm code in `/client`
- [ ] Study API routes in `server/routes/runRoutes.js`
- [ ] Understand MongoDB schema in `server/models/SortingRun.js`
- [ ] Explore dashboard code in `client/dashboard.html`

### Potential Enhancements
- [ ] Add more algorithms
- [ ] Implement user authentication
- [ ] Create custom themes
- [ ] Add export functionality
- [ ] Build leaderboard
- [ ] Add algorithm explanations

### Performance Optimization
- [ ] Profile sorting algorithms
- [ ] Optimize database queries
- [ ] Implement caching
- [ ] Optimize chart rendering

---

## ✅ Final Verification Checklist

### Services Running
- [ ] MongoDB: Terminal 1 showing "waiting for connections"
- [ ] Backend: Terminal 2 showing "Server running on http://localhost:5000"
- [ ] Frontend: Terminal 3 showing server running message

### Application Functionality
- [ ] Visualizer loads at http://localhost:3000
- [ ] Buttons respond to clicks
- [ ] Sorting animations play
- [ ] Data sends to backend
- [ ] Dashboard displays data
- [ ] Charts render
- [ ] No console errors

### Data Persistence
- [ ] After 1 sort: 1 run in database
- [ ] After 5 sorts: 5 runs in database
- [ ] Refresh page: Data persists
- [ ] Restart application: Data still there

### Documentation
- [ ] QUICK_START.md read
- [ ] FULL_STACK_SETUP_GUIDE.md bookmarked
- [ ] API reference understood
- [ ] File structure clear

---

## 🎉 YOU'RE READY!

### Congratulations! ✨
You have successfully:
- ✅ Installed all dependencies
- ✅ Configured the backend
- ✅ Set up the database
- ✅ Launched all services
- ✅ Verified the application
- ✅ Tested core functionality
- ✅ Understood the architecture

### Start Using:
```bash
# Run these 3 commands in 3 different terminals
mongod
cd server && npm run dev  
cd client && python -m http.server 3000

# Then visit:
http://localhost:3000
```

### Questions or Issues?
→ Check `FULL_STACK_SETUP_GUIDE.md` Troubleshooting section

---

**Date Completed**: _____________  
**Notes**: _______________________________________________________  

**Enjoy sorting and visualizing! 🚀**
