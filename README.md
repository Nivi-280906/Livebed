# 🏥 LiveBed — Real-Time Healthcare Access Platform

**🔗 Live:** [livebed.vercel.app](https://livebed.vercel.app/)

Patients search by symptom and see **live, real-time hospital availability**
— distance, cost, and wait time — and book a same-day slot that draws from
the exact same pool a walk-in patient would use. Hospitals manage their own
departments and capacity from a live dashboard. Every booking, cancellation,
and status change is a real database transaction — not a mockup.

---

## ❓ The problem

Patients don't know, at the moment they need care, which nearby hospital can
actually see them. This leads to wasted trips, blind waits, and appointment
slots lost to no-shows and cancellations that simply sit empty instead of
going to the next patient.

## 💡 The solution

One shared, live view of hospital capacity, connecting two roles:

- 🧑‍🦰 **Patients** search by symptom or department, compare hospitals ranked by
  live wait time / distance / cost, and book (for themselves or a family
  member)
- 🏨 **Hospitals** register with a verified license ID, manage departments and
  capacity live, register walk-ins, and mark patients complete or no-show —
  every action instantly updates what patients see

---

## ✨ Features

**🧑‍🦰 Patient**
- 🔍 Symptom search with free-text matching ("chest pain" → Cardiology) plus category tiles
- 📊 Live ranking: best match, nearest, fastest, or cheapest
- 📍 Real geolocation-based distance
- 👨‍👩‍👧 Book for yourself or someone else (name, age, gender, relation — separate from your own profile)
- ❌ Cancel a booking — instantly frees the slot
- 🗂️ Dashboard with active bookings, full history, and real timestamps

**🏨 Hospital**
- 🔐 License-ID + registered-email verified login
- ➕ Add/edit departments freely — not a fixed list, any hospital can offer any department
- 🟢 Live status per department: capacity, booked, open slots, cost, doctor, time slots
- 🚶 Register walk-ins directly into the same real booking system as online patients
- ✅ Mark bookings Complete / No-show — both instantly free the slot
- 📅 Bookings grouped by date, most recent first
- 🔄 Daily automatic reset so departments start fresh each morning

**⚙️ Under the hood**
- Every booking / cancellation / completion / no-show updates hospital
  capacity **in the same MongoDB transaction** — the number a patient sees
  and the number a hospital sees can never drift apart

---

## 🛠️ Tech stack

| Layer | Tech |
|---|---|
| 🎨 Frontend | React + Vite + Tailwind |
| 🔑 Patient auth | Firebase Authentication (email/password) |
| 🏨 Hospital auth | License ID + registered email (verified against seeded hospital records) |
| ⚙️ Backend | Node.js + Express |
| 🗄️ Database | MongoDB Atlas + Mongoose (with transactions) |
| ☁️ Deployment | Vercel (frontend + backend as separate services from one monorepo) |

---

## 📁 Project structure

```
livebed/
├── backend/
│   ├── config/db.js
│   ├── models/            User, Hospital, Booking
│   ├── routes/             hospitals, bookings, users
│   ├── scripts/             resetHospitalAccount.js
│   ├── seed/                 seedHospitals.js — 10 synthetic hospitals
│   └── server.js
└── frontend/
    └── src/
        ├── components/    Shell, Header, Badge, Logo
        ├── pages/           Landing, Auth, HospitalAuth, RoleSelect,
        │                     PatientHome, FindHospital, HospitalAdmin, Profile
        ├── firebase.js
        └── api.js
```

---

## 🚀 Local setup

### ⚙️ Backend

```bash
cd backend
npm install
cp .env.example .env   # fill in your MongoDB URI
npm run seed            # loads 10 synthetic hospitals
npm run dev
```

### 🎨 Frontend

```bash
cd frontend
npm install
cp .env.example .env   # fill in your Firebase config + API URL
npm run dev
```

Open the printed local URL. Sign up as a patient in one tab and as a
hospital in another to watch real-time updates cross between them. 🔄

---

## 🔐 Environment variables

**backend/.env**
```
MONGODB_URI=<your MongoDB Atlas connection string>
PORT=5000
```

**frontend/.env**
```
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
VITE_FIREBASE_DATABASE_URL=
VITE_API_URL=http://localhost:5000/api
```

---

## 📈 Current status

**🧪 TRL 4 — Technology validated in a laboratory environment.** Core
real-time booking-and-capacity mechanism is fully built and functionally
validated with synthetic hospital data; not yet tested with real hospitals
or patients.

**⚠️ Known limitations**
- Live updates currently use polling (~4s interval), not push — the
  architecture is ready to swap in Firebase Realtime Database listeners
- Hospital license verification checks against seeded data, not a real
  registry
- No payment integration or SMS notifications yet

---

## 📄 License

For educational / prototype use.
