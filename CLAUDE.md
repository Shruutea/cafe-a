# Cafe A – Check-in Networking App

## What this is
A web app for a coworking cafe ("Cafe A"). People check in, share their
LinkedIn profile, and others currently in the cafe can see it and connect.
A profile is visible ONLY while the person is physically in the space.

## Product rules (do not break these)
- Check-in requires BOTH: scanning the cafe QR code AND being on cafe Wi-Fi
  (request comes from the cafe's public IP).
- On check-in, the user picks a timer: min 30 min, max 3 hrs.
- 5 min before the timer ends, ask "Extend?" (+30 min / +1 hr / I'm leaving).
- If no response when the timer ends:
  - not seen on cafe Wi-Fi recently -> HIDE immediately
  - still on cafe Wi-Fi -> 5 min grace period, then HIDE
- HIDE, never delete. A hidden user can rejoin with one tap (only on cafe Wi-Fi).
- Hard cutoff at cafe closing time, whatever the timer says.
- Profiles are open to everyone checked in (no mutual-wave/approval gate).
- No "who viewed my profile" feature.
- Users can set "Open to" tags (hiring, co-founder, freelance, networking),
  a "Heads-down" status, or invisible mode.
- Never show how many people are in the cafe but not on the app.
- The "Connect" button only opens the person's LinkedIn profile URL.
  LinkedIn's API does not allow sending connection requests.

## Presence states
CHECKED_OUT -> VISIBLE -> (extend) VISIBLE
VISIBLE -> (leave / timeout / closing time) HIDDEN
HIDDEN -> (one-tap rejoin on cafe Wi-Fi) VISIBLE

## Tech stack
- Backend: Python + FastAPI, managed with uv
- Presence: Redis keys with TTL (key expires = timer over)
- Users/profiles: PostgreSQL
- Frontend: plain HTML + JS (mobile-first, no framework for now)
- Local services: Docker Compose (Redis + Postgres)

## Config (never hardcode these, read from config/env)
TIMER_MIN_MINUTES=30, TIMER_MAX_MINUTES=180, EXTEND_PROMPT_BEFORE_MINUTES=5,
GRACE_PERIOD_MINUTES=5, HEARTBEAT_INTERVAL_SECONDS, CAFE_PUBLIC_IP, CLOSING_TIME

## How to work with me (I'm learning)
- I am a student building this as a learning + resume project.
- I write the presence/TTL logic myself. Don't write it for me unless I ask;
  review it and point out bugs instead.
- Before making a change, briefly explain what you'll change and why.
- Keep code simple and readable over clever.
- Make small changes. One feature per git branch.
- Every change to presence logic needs a test.