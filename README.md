# Slot Booking App

A web app for booking 30-minute appointments between 9:00 AM and 5:00 PM. Pick a date, choose a free slot and book it with your email. No account is needed.

![Available slots for a day](docs/screenshots/home.png)

## Features

- Calendar to pick a date, with past dates turned off
- 16 slots a day, coloured by status: available, booked, past or yours
- 30-minute gap kept free after every booking
- One booking per email per day
- See all your bookings by entering your email
- Works on phones, tablets and computers

## Screenshots

**Choosing a date**

![Calendar with past dates turned off](docs/screenshots/calendar.png)

**A confirmed booking**

![Booking confirmation and booking list](docs/screenshots/my-bookings.png)

**On a phone**

<img src="docs/screenshots/phone.png" alt="Slot Booking App on a phone" width="280">

## Tech Stack

| Part | Technology |
| --- | --- |
| Frontend | React 18, React DatePicker, React Toastify, Axios |
| Backend | Node.js, Express, Moment.js |
| Database | Cloud Firestore (Firebase Admin SDK) |

## Getting Started

You need [Node.js](https://nodejs.org) 18 or newer and a [Firebase](https://console.firebase.google.com) project with Firestore turned on.

```bash
git clone https://github.com/ParmodKumar28/Slot-Booking-App.git
cd Slot-Booking-App
npm install
```

In Firebase, open **Project settings → Service accounts** and generate a new private key. Copy the values from the downloaded file into a new `server/.env` file:

```env
PORT=5000
APP_TIMEZONE=Asia/Kolkata
FIREBASE_PROJECT_ID=your_project_id
FIREBASE_CLIENT_EMAIL=your_client_email
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\nyour_key\n-----END PRIVATE KEY-----\n"
```

Start the server and the website together:

```bash
npm run dev
```

Open `http://localhost:3000` in your browser.

## API Endpoints

| Method | Path | What it does |
| --- | --- | --- |
| GET | `/api/slots/:date` | Slots for a date (`YYYY-MM-DD`) |
| POST | `/api/book` | Book a slot (`date`, `time`, `userEmail`) |
| GET | `/api/bookings/:userEmail` | All bookings for an email |
| GET | `/api/health` | Check that the server is running |

## Project Structure

```
Slot-Booking-App/
├── client/src/
│   ├── components/   # Date picker, slot grid, booking list
│   ├── hooks/        # Booking logic
│   └── services/     # API calls
└── server/
    ├── config/       # Firebase setup
    ├── controllers/  # Request handlers
    ├── middleware/   # Input checks and errors
    ├── routes/       # API routes
    └── services/     # Slot and booking logic
```

## Good to Know

`client/public/index.html` is not in this repo yet, so create it before starting the app:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Slot Booking App</title>
  </head>
  <body>
    <div id="root"></div>
  </body>
</html>
```

## Author

**Parmod Kumar** – [@ParmodKumar28](https://github.com/ParmodKumar28)
