# Vidly Genres REST API

A Node.js and Express API backed by MongoDB, with genre routes mounted at `/api/genres`.

## Requirements

- Node.js and npm
- MongoDB running locally

## Run locally

1. Install dependencies with `npm install`.
2. Start MongoDB using the connection string noted below.
3. Run `node index.js`; the server listens on port `3000` by default. Set `PORT` to use another port.

The current MongoDB URI is `mongodb://localhost/vidly`. `index.js` configures the app and `routes/` contains the API route definitions.
