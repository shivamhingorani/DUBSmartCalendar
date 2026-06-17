# DUBSmart Calendar

**Event:** DubHacks 2019 — University of Washington's Annual Hackathon  
**Year:** October 2019

---

## What It Does

DUBSmart Calendar is a smart scheduling web app that automatically books events into your Google Calendar — no manual time-hunting required. You tell it what you want to schedule and how long it will take; it figures out when.

The app reads your existing calendar, identifies your free windows over the next week, filters out sleep hours (midnight to 8am), and inserts the new event at the earliest slot that fits. If you enable recurring scheduling, it repeats this for each of the next six days — useful for blocking off study sessions, workouts, or other habits you want to establish without having to manually find time every day.

---

## How It Works

**Frontend (React)** — a minimal web UI with a navigation bar and an "Update Calendar" button. Clicking it opens a modal form where you enter the event name and duration in hours. On submission, the frontend calls the backend via Axios with the event parameters.

**Backend (Java Spring Boot on Google App Engine)** — the scheduling engine:

1. **Authenticates** with the Google Calendar API via OAuth2 using stored credentials.
2. **Queries free/busy data** for the authenticated user's primary calendar over the next 7 days using the Google Calendar FreeBusy API.
3. **Marks sleep windows** (midnight–8am each day) as unavailable, treating sleep as a hard constraint.
4. **Computes free slots** by diffing the busy periods against the full available window, producing an ordered list of open time ranges.
5. **Inserts the event** at the first free slot long enough to accommodate the requested duration.
6. **Optionally recurs** — if `recurring=true`, runs the same insertion logic for each of the next 6 days.

The backend exposes a single REST endpoint: `GET /{name}/{duration}/{recurring}`.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, React Bootstrap, Materialize CSS, Axios |
| Backend | Java 11, Spring Boot, Google Calendar API |
| Hosting | Google App Engine Standard |
| Auth | Google OAuth2 (`credentials.json`) |

---

## Repository Structure

```
DubHacks 2019/
├── Frontend/
│   ├── src/
│   │   ├── App.js                  ← root component
│   │   └── parts/
│   │       ├── Navigation.js       ← nav bar ("DUBSmart Calendar")
│   │       ├── Tiles.js            ← event form modal + Axios call to backend
│   │       └── LoginnLink.js       ← Google login link (scaffolded)
│   ├── public/
│   │   └── index.html              ← app shell
│   └── package.json
├── Backend/
│   └── src/main/java/.../
│       └── SpringbootApplication.java   ← scheduling logic + REST endpoint
├── Tutorials/
│   └── Google Calendar API/        ← quickstart tutorial used during development
└── Demo.pptx                       ← hackathon presentation deck
```
