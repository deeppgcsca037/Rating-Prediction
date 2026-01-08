# Quick Start Guide

## 🚀 Fast Setup (5 Minutes)

### Prerequisites Check
```bash
python --version    # Should be 3.8+
node --version     # Should be 18+
npm --version      # Should be 9+
```

### Step 1: Install Dependencies

**Task 1 (Python):**
```bash
pip install -r requirements.txt
```

**Task 2 Backend:**
```bash
cd task2/backend
pip install -r requirements.txt
cd ../..
```

**Task 2 Frontend:**
```bash
cd task2/frontend/user-dashboard
npm install
cd ../admin-dashboard
npm install
cd ../../..
```

### Step 2: Get API Key

1. Go to [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Create API key
3. Copy it

### Step 3: Create Environment Files

**Root `.env`:**
```bash
echo "GEMINI_API_KEY=your_key_here" > .env
```

**Backend `.env`:**
```bash
cd task2/backend
echo "GEMINI_API_KEY=your_key_here" > .env
echo "USE_GEMINI=true" >> .env
echo "DATABASE_URL=sqlite:///reviews.db" >> .env
echo "CORS_ORIGINS=http://localhost:3000,http://localhost:5173" >> .env
cd ../..
```

**User Dashboard `.env`:**
```bash
cd task2/frontend/user-dashboard
echo "VITE_API_URL=http://localhost:5000" > .env
cd ../..
```

**Admin Dashboard `.env`:**
```bash
cd task2/frontend/admin-dashboard
echo "VITE_API_URL=http://localhost:5000" > .env
cd ../..
```

### Step 4: Download Dataset (Task 1)

1. Go to [Kaggle Dataset](https://www.kaggle.com/datasets/omkarsabnis/yelp-reviews-dataset)
2. Download CSV
3. **Create `data` folder in project root:**
   ```bash
   # Make sure you're in: C:\Users\admin\Desktop\fyde assignment
   mkdir data
   ```
   **Or manually:** Right-click in project folder → New Folder → name it `data`
4. **Place downloaded CSV file inside `data` folder:**
   - Copy the CSV file you downloaded
   - Paste it into the `data` folder
   - Rename it to: `yelp_reviews.csv`
   
   **Result:** `fyde assignment/data/yelp_reviews.csv`

### Step 5: Run Everything

**Terminal 1 - Backend:**
```bash
cd task2/backend
python app.py
# Should see: Running on http://127.0.0.1:5000
```

**Terminal 2 - User Dashboard:**
```bash
cd task2/frontend/user-dashboard
npm run dev
# Should see: Local: http://localhost:3000
```

**Terminal 3 - Admin Dashboard:**
```bash
cd task2/frontend/admin-dashboard
npm run dev
# Should see: Local: http://localhost:5173
```

### Step 6: Test

1. Open `http://localhost:3000` → Submit a review
2. Open `http://localhost:5173` → See the review appear

## 📋 Command Cheat Sheet

```bash
# Task 1: Run Notebook
jupyter notebook task1/rating_prediction.ipynb

# Task 2: Start Backend
cd task2/backend && python app.py

# Task 2: Start User Dashboard
cd task2/frontend/user-dashboard && npm run dev

# Task 2: Start Admin Dashboard
cd task2/frontend/admin-dashboard && npm run dev

# Check Backend Health
curl http://localhost:5000/health
```

## 🔍 Quick Troubleshooting

| Problem | Solution |
|---------|----------|
| Port 5000 in use | Change port in `config.py` or kill process |
| Module not found | Run `pip install -r requirements.txt` |
| npm not found | Install Node.js from nodejs.org |
| CORS errors | Check `.env` files have correct URLs |
| LLM errors | Verify API key in `.env` files |

## 📁 Important Files

- `.env` files - API keys and configuration
- `task2/backend/reviews.db` - Database (auto-created)
- `data/yelp_reviews.csv` - Task 1 dataset (download from Kaggle)

## 🎯 URLs

- Backend API: `http://localhost:5000`
- User Dashboard: `http://localhost:3000`
- Admin Dashboard: `http://localhost:5173`
- Backend Health: `http://localhost:5000/health`

---

**For detailed explanations, see [PROJECT_GUIDE.md](PROJECT_GUIDE.md)**

