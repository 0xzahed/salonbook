# SalonBook

A booking dashboard for salons and spas that replaces the paper notebook. It will not let two customers book the same staff member at the same time.

## Features

- Services with duration and price, and staff with roles
- Double-booking guard: an overlapping slot for the same staff member is rejected
- Booking statuses: booked, done and cancelled
- Today's schedule and monthly revenue

## Getting started

You need Node.js 20.9 or newer.

```bash
git clone https://github.com/0xzahed/salonbook.git
cd salonbook
npm install
npm run dev
```

Open http://localhost:3000 and use the demo data button to fill the dashboard.

## Configuration

Everything is optional. To change a setting, create a `.env.local` file in the project root:

```bash
MONGODB_URI=mongodb://localhost:27017/salonbook
```

Without `MONGODB_URI` the app saves to a local file in `.data/`, which is git-ignored.

## API

| Route | Methods | Purpose |
|---|---|---|
| `/api/services` | GET, POST, DELETE | Manage services |
| `/api/staff` | GET, POST, DELETE | Manage staff |
| `/api/bookings` | GET, POST, DELETE | Manage bookings, with optional `date` |
| `/api/bookings/status` | PATCH | Change a booking status |
| `/api/today` | GET | Today's schedule, counts and monthly revenue |
| `/api/seed` | POST | Add demo data |

## Project structure

```text
app/       dashboard page and API routes
lib/       business rules, storage and database connection
models/    Mongoose schemas
```

## Good to know

- There is no login yet. Add authentication before putting real customer data in it or hosting it publicly.

## Built with

Next.js 16, React 19, TypeScript, Tailwind CSS 4 and Mongoose.
