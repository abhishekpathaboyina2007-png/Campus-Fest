# CampusFest — Flask Event Portal

A complete Flask web app for college clubs to publish events, accept registrations & payments, scan QR tickets at the venue, broadcast updates, view live analytics, collect feedback, and auto-generate digital certificates.

Built for the **NSRIT Launch Pad Hack Fest 2026** problem statement.

## Features

| Module | What it does |
|---|---|
| **Event CRUD** | Organisers create/edit events with poster upload, schedule, capacity, fee. |
| **Listings** | Public, paginated, filterable by category / date / free vs paid + search. |
| **Registration** | Students register; capacity-aware; team name for hackathons. |
| **Payments** | Razorpay test integration (auto-falls-back to a "simulate" button if no keys). |
| **E-ticket** | Email with embedded QR PNG attachment + on-site ticket page. |
| **QR Check-in** | Mobile-friendly volunteer scanner using `html5-qrcode`. |
| **Broadcast** | Organiser sends an email to all registrants in one click. |
| **Live Analytics** | Real-time counters, revenue, gender & year split (Chart.js, polls every 3 s). |
| **Feedback + Certificates** | Auto-emailed feedback request after event ends; certificate PNG generated with Pillow. |
| **Recommendations** | "Events you might like" based on past registrations. |

## Tech stack

- **Backend:** Flask 3, Flask-SQLAlchemy, Flask-Login, Flask-Mail, APScheduler
- **DB:** SQLite by default (swap to PostgreSQL/MySQL via `DATABASE_URL`)
- **Frontend:** Bootstrap 5, Chart.js, html5-qrcode (CDN, no build step)
- **QR & images:** `qrcode`, `Pillow`
- **Payments:** Razorpay (test mode)

## Quick start

```bash
# 1. Set up
python -m venv .venv && source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                                  # then edit values

# 2. Seed sample data (5 events + 20 registrations)
python -m scripts.seed

# 3. Run
python run.py
# → http://127.0.0.1:5000
```

## Demo logins (after seeding)

| Role | Email | Password |
|---|---|---|
| Organiser | `organiser@nsrit.edu` | `password123` |
| Volunteer | `volunteer@nsrit.edu` | `password123` |
| Students | `aarav@nsrit.edu` … `avni@nsrit.edu` (20 total) | `password123` |

## Configuration (`.env`)

- `MAIL_*` — SMTP credentials. Without them, emails are silently suppressed (the app still works).
  - **Gmail:** create an App Password and use `MAIL_SERVER=smtp.gmail.com`, `MAIL_PORT=587`, `MAIL_USE_TLS=1`.
  - **Local dev:** run `python -m smtpd -n -c DebuggingServer localhost:1025` and unset `MAIL_USERNAME`.
- `RAZORPAY_KEY_ID` / `RAZORPAY_KEY_SECRET` — get test keys from https://dashboard.razorpay.com/app/keys. If unset, the payment page shows a "Simulate payment" button so the demo flow still works.
- `BASE_URL` — used to build absolute QR URLs in e-tickets. For phone scanning on LAN, use your machine's IP (e.g. `http://192.168.1.10:5000`) and run with `python run.py` (binds to `0.0.0.0`).

## QR check-in (mobile)

1. From a phone, log in as the volunteer (`volunteer@nsrit.edu`).
2. Open `/checkin/`.
3. Allow camera access. Point at any student's ticket QR.
4. The page calls `/checkin/scan/<token>` and flips the registration to `attended`. Live analytics update within 3 s.

> ⚠️ Browsers require **HTTPS** for camera access on non-localhost addresses. For LAN demo, use `localhost` from the same machine, or run behind `ngrok http 5000` for HTTPS on a phone.

## Project structure

```
campusfest/
├─ run.py                  # entry point
├─ requirements.txt
├─ .env.example
├─ app/
│  ├─ __init__.py          # app factory + scheduler bootstrap
│  ├─ models.py            # User, Club, Event, Registration, Payment, Feedback
│  ├─ utils.py             # auth decorators, QR generation, certificate generator, mail helper
│  ├─ scheduler.py         # APScheduler job: post-event feedback emails
│  ├─ routes/
│  │  ├─ main.py           # home
│  │  ├─ auth.py           # signup/login
│  │  ├─ events.py         # CRUD + listing + filtering + recommendations
│  │  ├─ registrations.py  # register, pay, verify, ticket, QR png
│  │  ├─ checkin.py        # volunteer scanner page + scan endpoint
│  │  ├─ analytics.py      # dashboard + JSON stats endpoint
│  │  ├─ broadcast.py      # email all registrants
│  │  └─ feedback.py       # rate event + certificate
│  ├─ templates/           # Jinja2 + Bootstrap 5
│  └─ static/
│     ├─ css/style.css
│     ├─ uploads/posters/  # uploaded images live here
│     └─ certificates/     # generated cert PNGs
├─ scripts/
│  └─ seed.py              # sample data
└─ instance/
   └─ campusfest.db        # SQLite (auto-created)
```

## Deployment

- **Render / Railway / Fly.io:** add `gunicorn run:app` as the start command, set env vars in the dashboard, point `DATABASE_URL` to a managed Postgres.
- **Docker:** standard Flask Dockerfile works; mount `app/static/uploads` and `app/static/certificates` as volumes.

## Evaluation criteria mapping

| Criterion | Where it's implemented |
|---|---|
| Event CRUD with posters | `app/routes/events.py` + `templates/events/form.html` |
| Registration & payment | `app/routes/registrations.py` + Razorpay JS in `pay.html` |
| QR check-in | `app/routes/checkin.py` + `templates/checkin/scanner.html` |
| Broadcast email | `app/routes/broadcast.py` |
| Live analytics | `app/routes/analytics.py` + `templates/analytics/event.html` |
| Certificates / recommendations | `app/utils.generate_certificate` + `events.detail` recs block |
| Feedback (auto) | `app/scheduler.py` + `app/routes/feedback.py` |

## License

MIT — use freely for the hackathon and beyond.
