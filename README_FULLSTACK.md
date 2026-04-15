# 🎨 Sorting Visualizer - Full Stack Edition

A beautiful, interactive web application that visualizes sorting algorithms with a complete backend, database, and analytics dashboard.

![Status](https://img.shields.io/badge/status-active-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)
![Node](https://img.shields.io/badge/Node.js-14+-green)
![MongoDB](https://img.shields.io/badge/MongoDB-4.4+-green)

## 🌟 Features

### 🎥 Visualization
- **5 Sorting Algorithms**: Bubble, Selection, Insertion, Quick, Merge Sort
- **Real-time Visualization** with color-coded comparisons and swaps
- **Adjustable Parameters**: Array size (5-100) and animation speed
- **Responsive Design**: Works on desktop and mobile devices
- **Smooth Animations**: Elegant transitions and visual feedback

### 📊 Analytics & Dashboard
- **Performance Charts**: Bar charts, line graphs, doughnut charts
- **Algorithm Comparison**: Compare execution times across algorithms
- **Statistics**: Average time, comparisons, swaps tracking
- **History**: View all previous sorting runs with details
- **Filters & Sorting**: Filter by algorithm, sort by speed or size
- **Auto-Updates**: Dashboard refreshes every 30 seconds

### 💾 Data Persistence
- **MongoDB Integration**: All runs saved to database
- **Detailed Metrics**: Tracks time, comparisons, swaps, array size
- **Analytics Summary**: Aggregate statistics per algorithm
- **Data Export**: View and analyze historical data

### 🔧 Full Stack Architecture
- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Backend**: Node.js with Express.js
- **Database**: MongoDB with Mongoose ODM
- **Charts**: Chart.js for visualizations
- **UI Framework**: Bootstrap 5

## 📋 Project Structure

```
sorting-visualizer/
│
├── 📁 client/                    # Frontend application
│   ├── index.html               # Main sorting page
│   ├── dashboard.html           # Analytics dashboard
│   ├── style.css                # Styling
│   ├── sorting.js               # Core utilities
│   ├── bubble.js                # Bubble Sort
│   ├── selection.js             # Selection Sort
│   ├── insertion.js             # Insertion Sort
│   ├── quick.js                 # Quick Sort
│   ├── merge.js                 # Merge Sort
│   └── api-service.js           # API communication
│
├── 📁 server/                    # Backend application
│   ├── server.js                # Express server
│   ├── package.json             # Dependencies
│   ├── .env.example             # Environment template
│   ├── 📁 models/
│   │   └── SortingRun.js        # MongoDB schema
│   └── 📁 routes/
│       └── runRoutes.js         # API routes
│
├── 📄 QUICK_START.md            # 5-minute setup guide
├── 📄 FULL_STACK_SETUP_GUIDE.md # Detailed setup guide
└── 📄 README.md                 # This file
```

## 🚀 Quick Start

### 1️⃣ Prerequisites
```bash
# Install Node.js from https://nodejs.org
# Download MongoDB from https://www.mongodb.com

# Verify installation
node --version    # Should be v14+
npm --version     # Should be 6.0+
mongod --version  # Should be 4.4+
```

### 2️⃣ Setup (3 Terminal Windows)

**Terminal 1: MongoDB**
```bash
mongod
```

**Terminal 2: Backend**
```bash
cd server
npm install
npm run dev
```

**Terminal 3: Frontend (from client folder)**
```bash
cd client

# Python 3
python -m http.server 3000

# OR Node.js
npm install -g http-server
http-server -p 3000
```

### 3️⃣ Access Application
- 🎨 **Visualizer**: http://localhost:3000
- 📈 **Dashboard**: http://localhost:3000/dashboard.html

**That's it! You're ready to visualize! 🎉**

For detailed setup instructions, see [FULL_STACK_SETUP_GUIDE.md](FULL_STACK_SETUP_GUIDE.md).

## 📚 How to Use

### Sorting Visualization
1. Adjust **Array Size** (5-100 elements)
2. Adjust **Animation Speed** (20-300ms)
3. Click a **Sort Button** to start
4. Watch the bars move, swap, and get colored
5. See the algorithm in action!

### Dashboard Analytics
1. Open the **Dashboard** tab
2. View **Statistics Cards** showing total runs and best times
3. Explore **Performance Charts** comparing algorithms
4. Check **Recent Runs Table** with execution details
5. Use **Filters** to focus on specific algorithms
6. Click **Delete** to remove individual runs

## 🎯 Algorithm Details

### Bubble Sort 🫧
- **Time**: O(n²) average, O(n²) worst
- **Space**: O(1)
- **Best for**: Educational purposes
- **Characteristics**: Simple, inefficient, stable

### Selection Sort 🧩
- **Time**: O(n²) all cases
- **Space**: O(1)
- **Best for**: Learning, small datasets
- **Characteristics**: Predictable, minimal swaps

### Insertion Sort 🧱
- **Time**: O(n²) average, O(n) best
- **Space**: O(1)
- **Best for**: Nearly sorted data
- **Characteristics**: Stable, efficient for small n

### Quick Sort ⚡
- **Time**: O(n log n) average, O(n²) worst
- **Space**: O(log n)
- **Best for**: Large datasets
- **Characteristics**: Fast, divide-and-conquer, unstable

### Merge Sort 🌀
- **Time**: O(n log n) all cases
- **Space**: O(n)
- **Best for**: Guaranteed performance
- **Characteristics**: Stable, predictable, requires extra space

## 🔌 API Endpoints

### Core Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/health` | Server health check |
| POST | `/api/runs` | Record new sorting run |
| GET | `/api/runs` | Get all runs (with filters) |
| GET | `/api/runs/:id` | Get specific run |
| DELETE | `/api/runs/:id` | Delete specific run |

### Analytics Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/runs/analytics/summary` | Statistics summary |
| GET | `/api/runs/comparison/algorithms` | Algorithm comparison |

See [FULL_STACK_SETUP_GUIDE.md](FULL_STACK_SETUP_GUIDE.md) for complete API documentation.

## 📊 Dashboard Charts

### 1. Algorithm Performance Comparison
- Bar chart showing average execution time per algorithm
- Helps identify fastest algorithms for different scenarios

### 2. Time Distribution
- Box plot showing time ranges and outliers
- Identifies consistency and best/worst cases

### 3. Algorithm Usage Statistics
- Doughnut chart showing which algorithms are used most
- Helps understand user preferences

### 4. Array Size Impact
- Line chart showing performance scaling with array size
- Shows how algorithms scale with input size

### 5. Recent Runs History
- Table with last 50 sorting runs
- Shows algorithm, size, time, comparisons, swaps
- Includes filter and delete options

## ⚙️ Configuration

### Environment Variables (.env)
```env
# Server Configuration
PORT=5000
NODE_ENV=development

# Database Connection
MONGODB_URI=mongodb://localhost:27017/sorting-visualizer

# CORS Configuration
CLIENT_URL=http://localhost:3000
```

### MongoDB Atlas Setup
```
1. Create account at https://www.mongodb.com/cloud/atlas
2. Create free cluster
3. Add your IP to Network Access
4. Create database user
5. Copy connection string
6. Add to .env as MONGODB_URI
```

## 🛠️ Technology Stack

### Frontend
- **HTML5** - Semantic markup
- **CSS3** - Modern styling and animations
- **JavaScript ES6+** - Interactive features
- **Bootstrap 5** - Responsive framework
- **Chart.js** - Data visualizations

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB ODM
- **CORS** - Cross-origin requests
- **Dotenv** - Environment configuration

### Development Tools
- **Nodemon** - Auto-restart during development
- **npm** - Package management

## 🔐 Security Considerations

### Current Implementation
- Input validation on API routes
- CORS protection against unauthorized access
- Error handling and logging
- User-Agent tracking

### Future Enhancements
- JWT authentication
- Rate limiting
- Input sanitization
- HTTPS encryption
- API key management
- Database backups

## 📈 Monitoring & Logging

### Backend Logs
```
✅ MongoDB connected successfully
🚀 Server running on http://localhost:5000
📊 API endpoints available at http://localhost:5000/api/runs
```

### API Response Structure
```json
{
  "success": true|false,
  "message": "Descriptive message",
  "data": { /* Response data */ },
  "error": "Error details if failed"
}
```

## 🐛 Troubleshooting

### MongoDB Connection Error
```bash
# Ensure MongoDB is running
mongod

# Check connection string in .env
MONGODB_URI=mongodb://localhost:27017/sorting-visualizer
```

### CORS Errors
```bash
# Verify frontend URL in .env
CLIENT_URL=http://localhost:3000

# Check backend is running
npm run dev
```

### Charts Not Showing
```bash
# Check browser console for errors
# Verify API is returning data
# Ensure Chart.js library loads
```

See [FULL_STACK_SETUP_GUIDE.md](FULL_STACK_SETUP_GUIDE.md) for more troubleshooting.

## 🎓 Learning Outcomes

After using this project, you'll understand:

✅ How sorting algorithms work visually  
✅ Performance differences between algorithms  
✅ Time complexity in practice (O notation)  
✅ Full-stack web development  
✅ REST API design and implementation  
✅ MongoDB data modeling  
✅ Frontend-backend communication  
✅ Data visualization with charts  
✅ Responsive web design  

## 🚀 Extension Ideas

### Easy (1-2 hours)
- [ ] Add sound effects on swaps
- [ ] Pause/resume functionality
- [ ] Step-by-step mode
- [ ] Algorithm descriptions

### Medium (2-4 hours)
- [ ] User authentication
- [ ] Personal leaderboards
- [ ] Export data to CSV
- [ ] Dark/light theme toggle

### Advanced (4+ hours)
- [ ] Real-time multiplayer
- [ ] Custom algorithm upload
- [ ] WebSocket live updates
- [ ] Advanced statistics
- [ ] Machine learning predictions

## 📞 Support Resources

- **Express.js**: https://expressjs.com
- **MongoDB**: https://docs.mongodb.com
- **Mongoose**: https://mongoosejs.com
- **Chart.js**: https://www.chartjs.org
- **Bootstrap**: https://getbootstrap.com
- **MDN Web Docs**: https://developer.mozilla.org

## 📝 File Descriptions

### Frontend Files

| File | Purpose |
|------|---------|
| `index.html` | Main visualization interface with controls |
| `dashboard.html` | Analytics dashboard with charts |
| `style.css` | Responsive styling for both pages |
| `sorting.js` | Core utilities and API integration |
| `bubble.js` | Bubble Sort implementation |
| `selection.js` | Selection Sort implementation |
| `insertion.js` | Insertion Sort implementation |
| `quick.js` | Quick Sort implementation |
| `merge.js` | Merge Sort implementation |
| `api-service.js` | Centralized API communication |

### Backend Files

| File | Purpose |
|------|---------|
| `server.js` | Express server setup and routes |
| `models/SortingRun.js` | MongoDB schema definition |
| `routes/runRoutes.js` | API endpoint implementations |
| `.env.example` | Environment variables template |
| `package.json` | Dependencies and scripts |

## 🎯 Use Cases

### 🎓 Education
- Learn sorting algorithms interactively
- Understand Big O complexity visually
- Compare algorithm performance

### 💼 Interview Preparation
- Practice algorithm implementations
- Understand time/space complexities
- Visualize algorithm behavior

### 📊 Performance Analysis
- Compare algorithms objectively
- Identify best algorithms for scenarios
- Track performance metrics

### 🎨 Web Development Portfolio
- Showcase full-stack skills
- Demonstrate API integration
- Show data visualization abilities

## 📜 License

MIT License - Feel free to use this project for learning and personal use.

## 🤝 Contributing

Contributions are welcome! Feel free to:
1. Fork the project
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📞 Questions?

- Check [QUICK_START.md](QUICK_START.md) for rapid setup
- Review [FULL_STACK_SETUP_GUIDE.md](FULL_STACK_SETUP_GUIDE.md) for details
- Check console logs for debugging
- Review API responses for errors

---

## 🎉 Get Started!

```bash
# Follow the Quick Start guide
cd sorting-visualizer-main

# Read the guides
cat QUICK_START.md              # 5-minute setup
cat FULL_STACK_SETUP_GUIDE.md   # Detailed guide

# Start sorting!
mongod                          # Terminal 1
cd server && npm run dev        # Terminal 2
cd client && http-server -p 3000 # Terminal 3

# Visit http://localhost:3000
```

**Happy Sorting! 🚀**

---

*Last Updated: 2024*  
*Made with ❤️ for learners and developers*
