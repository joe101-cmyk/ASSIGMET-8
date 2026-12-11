# ASSIGMET-8 — Node/Express NoSQL lab

Node/Express application (`no_sql`) demonstrating routing, controllers, and a
NoSQL database connection, with an upload/shell folder and assignment scratch
files.

## Stack

Node.js, Express, a NoSQL driver/ODM (see `package.json`), dotenv.

## Getting started

```bash
npm install
cp .env.example .env   # set DB_URI and PORT
npm start
```

## Environment

| Variable   | Description              |
| ---------- | ------------------------ |
| `DB_URI`   | Database connection string |
| `PORT`     | HTTP port                |

## Status

Assignment lab. `node_modules/` and `.env` are currently tracked in git and
should be ignored/removed from tracking (see `SECURITY_AUDIT.md`).
