# 🏋️ FitForge • Train Harder

**Luxury fitness web app** with dark theme, orange accents, and elegant typography.

Live demo: [https://gedionkipchumba.github.io/fitforge/](https://gedionkipchumba.github.io/fitforge/)

---

## ✨ Features (v2 – Expanded)

### Core
- **Luxury dark UI** – same elegant fonts (Playfair Display, Cinzel, Great Vibes) + orange accent
- **Responsive** – works on mobile & desktop
- **User accounts** – Signup / Login (localStorage demo auth)
- **Workout Logger** – Log exercise, sets, reps, weight & notes
- **Progress Dashboard**
  - Day streak
  - Total volume (kg)
  - Workouts logged
  - Personal Records (PRs)
  - Weekly volume bar chart (Chart.js)
  - Recent workouts list
- **Training Programs** – Browse & save programs
- **Community Feed** – Post updates + like posts
- **AI Workout Generator** (demo) – Generate simple plans by goal / level / equipment
- **Profile page** – View your stats & PRs

### Tech
- Pure HTML + Tailwind CSS (CDN) + Vanilla JS
- Chart.js for progress charts
- All data stored in **browser localStorage** (works offline & on GitHub Pages)
- No backend required for the demo

---

## 🚀 How to use

1. Open the live site or open `index.html` locally.
2. Click **Join Now** to create an account (stored only in your browser).
3. Log workouts from the Workouts page or the Progress section.
4. Check your Progress & Profile for streaks, volume and PRs.
5. Post in the Community and like other posts.

> **Note:** Because data lives in localStorage, it is private to your browser. Clearing site data will reset everything.

---

## 🔮 Upgrading to a real backend (Supabase / Firebase / Node / FastAPI)

The current version is a fully working **frontend demo**.  
To make it production-ready:

### Option A – Supabase (easiest)
1. Create a free project at [supabase.com](https://supabase.com)
2. Enable Email Auth
3. Create tables: `profiles`, `workout_logs`, `posts`, `saved_programs`
4. Replace the localStorage helpers in `index.html` with Supabase JS client calls
5. Add your `SUPABASE_URL` and `SUPABASE_ANON_KEY`

### Option B – Firebase
Similar flow using Firebase Auth + Firestore.

### Option C – Custom backend
- **Node.js + Express + MongoDB** or  
- **Python + FastAPI + PostgreSQL**

Expose REST endpoints for auth, logs, posts, etc., then call them from the frontend.

The AI generator can be connected to OpenAI, Groq, or Gemini for real personalized plans.

---

## 📁 Project structure

```
fitforge/
├── index.html      # Full single-page application
└── README.md       # This file
```

---

## 🛠️ Local development

Just open `index.html` in a browser, or use a simple static server:

```bash
npx serve .
# or
python -m http.server 8000
```

---

## 📌 Roadmap ideas

- [ ] Real authentication (Supabase / Firebase)
- [ ] Cloud database for multi-device sync
- [ ] Real AI backend (Groq / OpenAI)
- [ ] Push notifications / email reminders
- [ ] Mobile app (React Native / Flutter)
- [ ] Admin panel for coaches & programs

---

Built with ❤️ for the grind.  
**Forge your strongest self.**
