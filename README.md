# MedEase

Turns a photo of a prescription into a pharmacy bill. A pharmacist uploads or captures the photo, checks what was read, and confirms the bill with a PIN. Stock then updates automatically.

## How it works

1. The React app sends the photo to a FastAPI backend.
2. The Gemini API reads the medicines, strengths, dosages and quantities, and returns them as structured data.
3. The backend looks up each medicine in the inventory and calculates prices and GST.
4. The pharmacist reviews the bill and confirms it. Stock is reduced and the action is logged.

## Features

- Prescription upload or camera capture
- Bill review before anything is saved
- Inventory with low-stock filter, stock history and analytics
- PIN sign-in for pharmacists and an audit log

## Built with

React, TypeScript, Vite, Tailwind CSS, FastAPI, SQLAlchemy, PostgreSQL or SQLite, Gemini API

## Limits

- It has not been tested on a labelled set of prescriptions yet, so there is no accuracy score.
- Medicines are matched by exact name, so a small misreading can cause a missed match.
- PINs are stored as plain text, which is only acceptable for a demo.
- A pharmacist must check every result. This is a student project, not a medical device.

## Run it

Create a `.env` file in the main folder with your own key, and never commit it:

```
GOOGLE_API_KEY=your_key_here
```

Backend:

```bash
pip install -r requirements.txt
cd backend
python -m app.db_init
uvicorn app.main:app --reload
```

`db_init` creates the tables and adds sample medicines and a demo pharmacist with the PIN `1234`.

Frontend, in a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Without a `DATABASE_URL`, the backend uses a local SQLite file.

## Credits

Final-year B.Tech project by a team of four. I built the application.
