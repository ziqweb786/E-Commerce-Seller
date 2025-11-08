# Seller Center Express App

This Express-based Seller Center application provides product and user management powered by MongoDB, Pug templates, and session-based authentication. Follow the steps below to run it locally.

## Prerequisites

- Node.js 14+ and npm
- MongoDB running locally (default connection string `mongodb://localhost/productsList`)
- Git (optional, for cloning)

## Getting Started

1. **Clone or download** this repository to your machine.
2. **Install dependencies**
   ```bash
   npm install
   ```
3. **Start MongoDB** if it is not already running.
4. **Launch the development server**
   ```bash
   npm start
   ```
   The app uses Nodemon and will reload when files change. By default, it listens on the port defined in `bin/www` (typically `http://localhost:3000`).

## Project Structure

- `app.js` – Express app configuration, middleware, and route wiring.
- `routes/` – Application routes for products, users, and landing pages.
- `views/` – Pug templates for the UI.
- `public/` – Static assets (CSS, JS, images).

## Environment Configuration

- The MongoDB connection string is hard-coded in `app.js`. Update it if your database is hosted elsewhere.
- Session configuration (secret, max age) is set in `app.js`. Adjust as required for production.

## Troubleshooting

- **MongoDB connection errors**: Ensure MongoDB is running and reachable at `mongodb://localhost/productsList`.
- **Port already in use**: Update the port in `bin/www` or stop the process using the current port.
- **Nodemon not found**: The project relies on a local install via `npm install`. Verify `node_modules/.bin` is on your PATH or run with `npx nodemon ./bin/www`.

## Next Steps

- Add environment variable support (e.g., with `dotenv`) for configurable secrets and connection strings.
- Review security best practices before deploying beyond development.


