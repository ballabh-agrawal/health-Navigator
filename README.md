# HealthNav: Personalized AI Health Assistant

Upload a food label or blood test report and get an explanation based on your health profile. Not medical advice.

## Features
- Health profile (conditions, medications, diet, goals)
- Image analysis of food labels and blood reports
- Chat assistant that uses your profile
- Dashboard of past scans

## How it works
React app -> FastAPI (`/analyze`, `/chat`) -> LangGraph -> Gemini

Scanning and chat each have their own single-node graph. Firebase handles login and stores profiles and scan history.

## Tech stack
React, TypeScript, Vite, Tailwind CSS, Python, FastAPI, LangGraph, Gemini, Firebase

## Screenshots
<img width="1890" height="854" alt="Screenshot 2025-11-21 024455" src="https://github.com/user-attachments/assets/7244be7e-0838-4706-92ab-def5881374ff" />
<img width="876" height="591" alt="Screenshot 2025-11-21 022629" src="https://github.com/user-attachments/assets/904d649a-e438-47b4-a6fd-5c7ff77418a9" />
<img width="1219" height="682" alt="Screenshot 2025-11-21 022618" src="https://github.com/user-attachments/assets/8d30c281-9362-430e-861a-a19e790ef6c7" />
<img width="757" height="834" alt="Screenshot 2025-11-21 024435" src="https://github.com/user-attachments/assets/32182546-62cd-458f-bdef-598a7ceb7597" />
<img width="1900" height="860" alt="Screenshot 2025-11-21 022554" src="https://github.com/user-attachments/assets/31b6e603-6106-4010-af5d-7d4650956ee6" />
<img width="1896" height="866" alt="Screenshot 2025-11-21 022538" src="https://github.com/user-attachments/assets/d3557da0-db3c-4315-9b20-2cb14c126e29" />
<img width="1892" height="857" alt="Screenshot 2025-11-21 022510" src="https://github.com/user-attachments/assets/b42ea76d-b0cf-48ef-b1ba-dddc51f9ca32" />
<img width="1899" height="864" alt="Screenshot 2025-11-21 022447" src="https://github.com/user-attachments/assets/61b98aa9-59fe-4058-9ee2-84f64283afc5" />

## Run locally
```bash
git clone https://github.com/ballabh-agrawal/health-Navigator.git
cd health-Navigator
```

Backend (create `backend/.env` containing `GOOGLE_API_KEY=your_key`):
```bash
cd backend
pip install -r requirements.txt
python main.py
```

Frontend (new terminal, project root; create `.env` containing `VITE_FIREBASE_API_KEY=your_key`):
```bash
npm install
npm run dev
```

---
**Created by Ballabh Agrawal**
