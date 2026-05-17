# Airline Deal Tracker — Product Brief

## Overview

A flight deal tracking service that continuously monitors airline prices across booking platforms and sends curated, AI-scored deals to users — without requiring them to open an app or search manually.

Inspired by services like RatePunk. The core pitch: *it's like having your own travel agent doing all the flight research for you.*

---

## Core User Flow

1. User sets their home airport, travel preferences, and email address.
2. The system scans booking platforms, airline feeds, and historical price data continuously.
3. When a rare deal is detected, it is scored by an AI model and ranked by how unusual the discount is.
4. A curated deal email is delivered to the user's inbox — no app required to receive value.
5. Users can also set custom route/price alerts for trips they're actively planning.

---

## Key Features

### 1. AI Deal Score
- Every deal receives a score (0–100%) indicating how good the price is relative to historical data.
- Score drives an **AI checkout suggestion**: "85% buy now — we estimate prices will rise soon" or "Wait 15%."
- Displayed prominently on deal cards and in email digests.

### 2. Price History Visualization
- Each deal shows a price range bar: **Low → Current → High** for the route.
- Example: "This route usually costs $1,550–$2,250. Now $639."
- Helps users immediately understand whether a price is genuinely rare.

### 3. Curated Deal Emails
- Periodic (e.g., weekly + flash) email digests with top deals for the user's home airport.
- Each email card shows: Destination, Price, Price difference (e.g. -69%), AI deal score.
- CTA buttons: **Choose Dates** and **See All Top Deals**.

### 4. Custom Price Drop Alerts
- Users define a route (origin → destination), date range, and price threshold.
- When a matching deal appears at or below the threshold, an instant push/email notification fires.
- Alert management UI: view active alerts, edit threshold, delete alert, toggle real-time monitoring on/off.

### 5. Deal Discovery & Filtering
- Browse view with filters: **All Deals | Last Minute | Trending | Beach** (category tags).
- Secondary filters: **Round Trip / One Way**, **Stops**, **Time of Stay**.
- Results show airport pairs, travel month, and AI deal score badge.

### 6. Business Class Focus
- First-class feature differentiator: surface business class fares discounted up to 90%.
- Flag these explicitly in deal cards and email subject lines.

---

## Data & Scoring

| Input | Source |
|---|---|
| Current fare | Booking platform APIs / scrape |
| Historical prices | Stored time-series per route |
| Price range (low/high) | Rolling 12-month window |
| AI deal score | Model trained on historical buy-regret patterns |
| AI checkout suggestion | Probabilistic price-rise forecast |

The AI deal score and checkout suggestion are the primary differentiators from raw price comparison tools.

---

## Screens / Views

| Screen | Purpose |
|---|---|
| Onboarding | Set home airport, preferences, email |
| Deal Feed | Browse & filter all current deals |
| Deal Detail | Price history bar, AI score, checkout suggestion, book CTA |
| Alert Manager | Create / edit / delete custom route alerts |
| Email Digest | Rendered email with top deals (HTML template) |

---

## Tech Stack (suggested starting point)

- **Backend**: Python (FastAPI) — price ingestion, scoring, alert dispatch
- **Scheduler**: APScheduler or Celery + Redis — continuous scan jobs
- **Database**: PostgreSQL — routes, price history, user preferences, alerts
- **AI Scoring**: Simple ML model (XGBoost or similar) on price percentile + trend features
- **Email**: Transactional email via SendGrid or Resend
- **Frontend**: React + TypeScript — deal feed, alert manager
- **Notifications**: WebSockets or push (for real-time alert delivery)

---

## MVP Scope

For a first working version, reduce to:

1. Static set of monitored routes (no user-defined crawl targets yet)
2. Price ingestion from one data source (e.g., a flight data API)
3. Rule-based deal score (price vs. 90-day average) — no ML model yet
4. Weekly digest email with top 5 deals
5. Single-route custom alert (email only)
6. Simple deal feed UI showing score badge and price history bar

Defer: mobile push notifications, business class filter, multi-airport home, category tags (Trending/Beach).

---

## Open Questions

- Which flight data API will be the primary source? (Amadeus, Skyscanner, Serpapi Google Flights, etc.)
- Email-only vs. in-app notifications for MVP?
- Is the AI score rule-based for MVP or a trained model from day one?
- Monetization: freemium (limited alerts free, premium for business class / more alerts)?
