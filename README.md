# Event Booking Hub

Full stack event reservation app with a Node.js backend, built-in SQLite database, and responsive frontend. No external services or npm install needed.

## Run

Requires Node.js 22 or newer.

```bash
npm start
```

Open http://localhost:3000. The first launch seeds three example events.

## Features

- See current seat availability.
- Reserve 1–10 seats and look up bookings by email.
- Cancel your own booking using the same email.
- Input validation and overbooking protection for this single-process demo.

## API

`GET /api/events`, `GET /api/bookings?email=`, `POST /api/bookings`, `DELETE /api/bookings/{id}?email=`.

For production, add authenticated accounts and a database transaction for concurrent reservations.
