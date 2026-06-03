# WMT Restaurant App

Full-stack food ordering app (backend API + React Native frontend).

## Features
- REST API with authentication, promotions, orders, payments (Stripe), reviews.
- React Native (Expo) mobile client with customer, rider and admin screens.

## Prerequisites
- Node.js (16+ recommended)
- npm or yarn
- MongoDB (local or Atlas)
- Expo CLI for mobile: `npm install -g expo-cli` (optional but recommended)

## Environment variables
Create a `.env` file in `backend/` with at least the following:

- `MONGODB_URI` - MongoDB connection string
- `JWT_SECRET` - secret for signing JWTs
- `JWT_EXPIRE` - token expiry (optional, default `7d`)
- `PORT` - backend port (optional, default `5001`)
- `STRIPE_SECRET_KEY` - Stripe secret key (for payments)
- `NODE_ENV` - `development` or `production` (optional)

## Install & Run

Backend
```bash
cd backend
npm install
# create backend/.env with required variables
npm run dev   # development with nodemon
# or
npm start     # production / plain node
```

Frontend (Expo)
```bash
cd frontend
npm install
npm start      # runs `expo start`
npm run android # open on Android emulator/device
npm run ios     # open on iOS simulator (macOS only)
```

## Seed data & handy scripts
From the `backend/` folder:
```bash
npm run seed:admin     # create admin user
npm run seed:riders    # seed rider users
npm run delete:orders  # delete all orders (use with caution)
```

## Notes & Troubleshooting
- The backend reads `MONGODB_URI` from the environment; make sure your database is reachable.
- If you get authentication/permission errors when pushing to GitHub, ensure your local Git user matches your GitHub account.

## License
Add a license file if you plan to publish this repository.

---
If you want, I can add a `.env.example`, a basic `LICENSE`, or expand the README with API docs and screenshots.
