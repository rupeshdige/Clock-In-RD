# Memoraa Attendance System

Complete attendance + salary management system for **Memoraa Photography Studio**.

## Features

- Punch In / Punch Out with 12-hour AM/PM time (Mumbai / IST)
- Punching from anywhere in India; the area name and pincode (e.g. "Vashi, Navi Mumbai, Maharashtra - 400703") are detected from GPS and saved with each punch
- Attendance Regularization (with manager approval)
- Holiday Management
- Employee Management (Admin)
- Salary Slip PDF generation
- Role-based access (Admin / Manager / Employee)

## Default Admin Login

- **Mobile**: `9324029311`
- **Password**: `Ajay@9311`

> Change the password after first login.

## Setup for Local Development

1. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Create a `.env` file:
```env
DATABASE_URL=postgresql://user:password@localhost:5432/memoraa
SECRET_KEY=your-very-secret-key-here
```

4. Run the app:
```bash
python app.py
```

## Deploy on Vercel

1. Push this project to GitHub
2. Import the repository in Vercel
3. Add Environment Variables:
   - `DATABASE_URL` → Your PostgreSQL connection string (Neon / Supabase / etc.)
   - `SECRET_KEY` → A long random string
4. Deploy

## Tech Stack

- Flask
- Flask-Login
- SQLAlchemy + PostgreSQL (psycopg3)
- ReportLab (PDF generation)
- Bootstrap 5 (UI)

## Punch location & time zone

- All times use **Asia/Kolkata (Mumbai)** and are shown in 12-hour AM/PM format.
- Employees can punch from **any location in India**. Area, city, state and pincode are looked up from GPS
  (OpenStreetMap Nominatim) and saved in `punch_in_location` / `punch_out_location`.
- Set env var `ENFORCE_INDIA=0` to also allow punching from outside India.
- The new columns are added to the database automatically on startup.
