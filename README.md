# Auth Exercise

A simple signup/login example with a Node.js backend and React frontend.
No database — users are stored in memory.

---

## Project Structure

```
auth-exercise/
├── backend/
│   ├── index.js        # Express server with /signup and /login routes
│   └── package.json
└── frontend/
    ├── public/
    │   └── index.html
    ├── src/
    │   ├── App.js      # React app with login and signup forms
    │   └── index.js
    └── package.json
```

---

## Running the Backend

```bash
cd backend
npm install
npm start
```

The server runs on http://localhost:5000

### Endpoints

- `POST /signup` — body: `{ email, password }` — creates a user
- `POST /login`  — body: `{ email, password }` — checks credentials

---

## Running the Frontend

```bash
cd frontend
npm install
npm run dev
```

The app runs on http://localhost:5173

