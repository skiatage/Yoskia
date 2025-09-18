
# Crypto Investment Website

This project is a modern crypto investment platform built with React and Vite. It features:

- **Login page**: Authenticate as one of three demo users.
- **Dashboard**: View your USDT balance, market overview, and perform actions (Buy, Sell, Withdraw).
- **User management**: Three demo users with balances above $80,000.
- **Crypto landing page**: Standard dashboard with market cards for BTC, ETH, and USDT.

## Demo Users

| Username | Password | USDT Balance |
|----------|----------|--------------|
| alice    | pass123  | $85,000      |
| bob      | pass456  | $92,000      |
| carol    | pass789  | $105,000     |

## Features

- Login authentication (client-side demo)
- Dashboard with user info and market overview
- Action buttons: Buy, Sell, Withdraw
- Responsive and modern UI

## Getting Started

1. Install dependencies:
	```sh
	npm install
	```
2. Start the development server:
	```sh
	npm run dev
	```
3. Open [http://localhost:5173](http://localhost:5173) in your browser.
4. Log in with one of the demo users above.

## File Structure

- `src/Login.jsx` — Login page component
- `src/Dashboard.jsx` — Dashboard and landing page
- `src/App.jsx` — Main app logic and routing

## Customization

You can extend the dashboard, add backend integration, or update user data as needed.

---
Built with [Vite](https://vitejs.dev/) and [React](https://react.dev/).
