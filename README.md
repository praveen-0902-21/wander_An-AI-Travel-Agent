# Wander — AI Travel Planner & Unified Booking Hub

Wander is an all-in-one web platform that combines AI-driven itinerary planning, multi-modal travel booking (flights, stays, buses, and cabs), and an in-trip companion with an Emergency SOS feature.

**Live Deployment:** https://wanderunitravel.netlify.app

---

## Features

- **AI Itinerary Generator:** Generates day-by-day travel schedules based on destination, travel dates, budget, and travel style.
- **Unified Bookings:** Centralizes access to flights, hotels, buses, and local ride-hailing (Rapido, Uber) in one place.
- **Route & Preference Engine:** Uses `scikit-learn` ($K$-Means clustering and Cosine Similarity) to group nearby attractions per day and match destinations to user preferences.
- **In-Trip Companion & Emergency SOS:** Provides trip tracking and one-tap location sharing with saved emergency contacts.

---

## Tech Stack

- **Frontend:** HTML5, CSS3 / Tailwind CSS, JavaScript / React (Hosted on Netlify)
- **Backend:** Python, Django, Django REST Framework
- **Machine Learning:** `scikit-learn`
- **Database:** SQLite / PostgreSQL

---

## Project Structure

```text
wander/
├── frontend/          # UI components, trip planner form, booking & SOS views
├── backend/           # Django project, REST APIs, ML recommendation scripts
├── requirements.txt   # Python dependencies
└── README.md          # Project documentation# wander_An-AI-Travel-Agent
Wander — An all-in-one AI travel planner, multi-modal booking aggregator (flights, hotels, buses, and local cabs), and real-time passenger Emergency SOS companion
