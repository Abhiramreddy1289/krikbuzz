# Krikbuzz Live

### More than a scoreboard — experience cricket live.

Krikbuzz Live is a real-time cricket match centre designed to make cricket more interactive. It combines live score updates, ball-by-ball commentary, match predictions, leaderboards, and fan conversations with AI-powered chat moderation.

The platform uses WebSockets to deliver real-time match updates and Google's Gemini API to moderate fan messages.

## Live Demo

- **Frontend:** https://krikbuzz-live-two-sand.vercel.app/
- **Backend API:** https://krikbuzz-live-t0vu.onrender.com
- **GitHub:** https://github.com/myth-21/krikbuzz-live

## Features

### Real-Time Match Centre
- Live scoreboard with runs, wickets, and overs.
- Ball-by-ball match updates.
- WebSocket-powered real-time communication.
- Automatic demo match simulation.

### Match Predictions
- Predict runs scored in an upcoming over.
- Three prediction ranges: 0–5, 6–10, and 11+.
- Points-based prediction scoring.
- Prediction history and leaderboard.

### Fan Chat
- Real-time conversations between cricket fans.
- Message broadcasting through WebSockets.
- Rate limiting to prevent message spam.
- AI-powered content moderation using Google Gemini.
- Inappropriate messages are rejected before publication.

### AI Integration
- Gemini-powered fan chat moderation.
- Ask the Match feature for match-related questions.

### Authentication and Security
- User registration and login.
- JWT-based authentication.
- Password hashing using bcrypt.
- Server-side role-based access control.
- Protected API endpoints.

### User Experience
- Responsive, mobile-first interface.
- Light, dark, and system appearance modes.
- Persistent user preferences.
- Interactive match and prediction interface.

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React, Vite |
| Styling | Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas, Mongoose |
| Real-time communication | WebSocket (`ws`) |
| Authentication | JWT, bcrypt |
| AI integration | Google Gemini API |
| Deployment | Vercel, Render |
| Version control | Git, GitHub |

## Project Structure

```text
krikbuzz-live/
│
├── client/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── .env.example
│
├── server/
│   ├── src/
│   │   ├── config/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   └── ...
│   ├── tests/
│   ├── package.json
│   └── .env.example
│
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- Node.js
- npm
- MongoDB Atlas account or a MongoDB instance
- Google Gemini API key

### 1. Clone the Repository

```bash
git clone https://github.com/myth-21/krikbuzz-live.git
cd krikbuzz-live
```

### 2. Set Up the Backend

```bash
cd server
npm install
```

Create a `.env` file inside the `server` directory using `.env.example` as a reference.

Configure the required environment variables:

```env
NODE_ENV=development
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secure_random_secret
CLIENT_ORIGIN=http://localhost:5173
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-3.5-flash-lite
SIMULATOR_ENABLED=true
SIMULATOR_INTERVAL_MS=3000
```

Start the backend:

```bash
npm run dev
```

### 3. Set Up the Frontend

Open another terminal:

```bash
cd client
npm install
```

Create a `.env` file inside the `client` directory:

```env
VITE_API_BASE_URL=http://localhost:5000/api
```

Start the frontend:

```bash
npm run dev
```

Open the local URL provided by Vite, usually:

```text
http://localhost:5173
```

## API Overview

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Check API health |
| POST | `/api/auth/signup` | Register a user |
| POST | `/api/auth/login` | Authenticate a user |
| GET | `/api/matches` | Retrieve matches |
| GET | `/api/matches/:id/balls` | Retrieve ball-by-ball data |
| POST | `/api/matches/:id/predictions` | Submit a prediction |
| GET | `/api/matches/:id/leaderboard` | Retrieve leaderboard |
| POST | `/api/matches/:id/chat` | Send a fan chat message |
| POST | `/api/matches/:id/ask` | Ask a match-related question |
| POST | `/api/matches/:id/simulate` | Trigger match simulation (admin only) |

### WebSocket

Connect to the match WebSocket endpoint:

```text
ws://localhost:5000/ws?matchId=demo&since=0
```

The WebSocket connection provides real-time ball updates and approved chat messages.

## Prediction Scoring

| Result | Points |
|---|---:|
| Exact prediction | 10 |
| Adjacent prediction | 3 |
| Incorrect prediction | 0 |

Predictions lock when the over begins.

## Testing

Run backend tests:

```bash
cd server
npm test
```

The backend test suite covers authentication, match data, predictions, simulator behavior, and fan chat moderation.

## Current Development Status

-  Authentication and authorization
-  Match data models and score calculation
-  Automated demo match simulator
-  Real-time WebSocket updates
-  Match predictions and leaderboard
-  Fan chat and AI moderation
-  Gemini integration
-  Frontend and backend deployment
-  Integration with a real cricket data provider
-  Further production reliability and security testing

**Note:** The current match simulator generates demo cricket data. It should not be mistaken for verified live scores from actual cricket matches. Real cricket data provider integration is a planned enhancement.

## Security Notes

- Never commit `.env` files or API keys.
- Keep Gemini API keys on the backend.
- Use a strong, randomly generated JWT secret.
- Configure database network access securely.
- Validate and authenticate protected API requests.

## Future Enhancements

- Real-time cricket data provider integration.
- Real match schedules and fixtures.
- Advanced player and team statistics.
- Enhanced prediction competitions.
- Improved match analytics and fan engagement.



---

If you find Krikbuzz Live interesting, consider giving the repository a star.

**Built with passion for cricket and technology.**
