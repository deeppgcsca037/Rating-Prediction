# Fyde Assignment - AI Feedback System

This repository contains the implementation for two tasks:

## Task 1: Rating Prediction via Prompting
Python notebook with multiple prompting approaches for Yelp review classification. Evaluates accuracy, JSON validity, and consistency.

## Task 2: Two-Dashboard AI Feedback System
User Dashboard: Public-facing interface for submitting reviews. Admin Dashboard: Internal dashboard for viewing all submissions with AI-generated insights. Backend API: Server-side LLM integration with persistent data storage.

## Project Structure

```
.
├── task1/
│   └── Task1_Rating_Prediction_via_Prompting.ipynb
├── task2/
│   ├── backend/
│   │   ├── app.py
│   │   ├── schemas.py
│   │   ├── config.py
│   │   └── requirements.txt
│   ├── frontend/
│   │   ├── user-dashboard/
│   │   └── admin-dashboard/
│   └── report/
│       └── report.md
└── requirements.txt
```

## Setup

Task 1
1. Install dependencies: `pip install -r requirements.txt`
2. Download Yelp dataset from Kaggle
3. Run the notebook: `Task1_Rating_Prediction_via_Prompting.ipynb`

Task 2
1. Backend: `cd task2/backend && pip install -r requirements.txt`
2. Frontend: `cd task2/frontend && npm install`
3. Set environment variables (see config files)
4. Deploy to Vercel/Render

## Quick Start

Task 1: Rating Prediction

1. Download Yelp dataset from [Kaggle](https://www.kaggle.com/datasets/omkarsabnis/yelp-reviews-dataset)
2. Place dataset in `data/` directory
3. Set up `.env` file with `GEMINI_API_KEY` or `OPENROUTER_API_KEY`
4. Open and run `task1/Task1_Rating_Prediction_via_Prompting.ipynb`

Task 2: Web Application

Backend Setup
```bash
cd task2/backend
pip install -r requirements.txt
python app.py
```

Frontend Setup
```bash
User Dashboard
cd task2/frontend/user-dashboard
npm install
npm run dev

Admin Dashboard
cd task2/frontend/admin-dashboard
npm install
npm run dev
```

## Deployment

See DEPLOYMENT.md for detailed deployment instructions.

Quick Deploy:
1. Backend: Deploy to Render
2. User Dashboard: Deploy to Vercel
3. Admin Dashboard: Deploy to Vercel

## Deployment Links
- User Dashboard: https://rating-prediction-user-dashboard-ab.vercel.app/
- Admin Dashboard: https://rating-prediction-admin-dashboard.vercel.app/
- Backend API: [To be added after deployment]

## Report
See REPORT.md for detailed approach, design decisions, and results.

## Environment Variables

Backend (.env)
```
GEMINI_API_KEY=your_key_here
USE_GEMINI=true
DATABASE_URL=sqlite:///reviews.db
CORS_ORIGINS=http://localhost:3000,http://localhost:5173
```

Frontend (.env)
```
VITE_API_URL=http://localhost:5000
```

