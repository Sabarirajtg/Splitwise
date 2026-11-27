# SplitShare

A collaborative, Splitwise-style expense-sharing app for groups of friends, trips, households, and shared activities. SplitShare helps members record shared expenses, track who owes whom, settle balances, and stay up to date with changes made by the rest of the group.

The application supports multi-currency spending, recurring expenses, configurable debt simplification, UPI-based settlement confirmation, and browser push notifications.

## Features

### Groups and membership
- Create groups with a name, base currency, and spending currency.
- Join an existing group using its group code or a shareable invitation link.
- Invitation links use tokens and support expiration and revocation.
- Existing members are recognized when they open an invitation link.
- View all groups and each group's current balance from the groups dashboard.

### Expense management
- Add, edit, and remove group expenses.
- Choose who paid and how the expense is split among group members.
- Record an expense date independently of when it was created.
- Categorize expenses with context-aware icons.
- Set expenses to recur weekly or monthly; recurring entries are generated when the group is loaded.
- Keep historical expenses in the Activity feed after a fully settled cycle, while the active Expenses view focuses on expenses after the settlement cutoff.
- Protect older expenses associated with settlement activity from edits while balances remain outstanding; newer expenses remain editable.

### Multi-currency support
- Configure a group's **base currency** (used for balances and settlement calculations) and **spending currency** (the default currency for new expenses).
- Record expenses in a supported currency and convert them to the group's base currency.
- Persist the applied exchange-rate snapshot and converted amount with each expense so historical balances do not change when market rates move.
- Use live exchange rates from [open.er-api.com](https://open.er-api.com), cached by the backend.
- Cash expenses support a manually adjustable exchange rate. The last saved cash rate is remembered for each currency pair.
- Digital Payment expenses use the current exchange rate at the time they are recorded.
- Currency-aware expense summaries and member spending breakdowns are available in the group view.

Supported currencies currently include: **USD, EUR, GBP, INR, THB, JPY, AUD, CAD, SGD, AED**.

### Balances and debt simplification
- Calculate net balances for every group member from expenses and confirmed settlements.
- Optionally simplify debts to reduce the number of payments needed to settle a group.
- Each member can control their own debt-simplification preference.
- Perform monetary calculations in integer minor units (for example, paise) and use deterministic largest-remainder allocation when distributing converted totals. This keeps member shares, expense breakdowns, and group totals reconciled without floating-point rounding drift.

### Settlements and UPI payment confirmation
- Record a settlement between the member who pays and the member who receives.
- Members can optionally save a UPI ID to their profile.
- For INR settlements, open a UPI payment app through a payment deep link when the recipient has configured a UPI ID; a manual payment option is also available.
- A payer can mark a payment as paid and request confirmation from the recipient.
- A payment remains **pending confirmation** until the recipient confirms it; returning from a payment app is not treated as proof of payment.
- The recipient can confirm the payment or report a problem with it.
- Only confirmed settlements affect group balances. Pending and reported payments appear in the dashboard's **Needs attention** area and in group settlement history.
- Existing legacy settlement records continue to be treated as settled.

### Activity, live updates, and notifications
- The Activity feed combines expense and settlement events and orders them by the time the event was created or updated, rather than by the expense's editable date.
- Expense lists show the newest-added expenses first.
- Group data (expenses, settlements, balances, and group details) refreshes automatically while the group page is visible. Polling pauses when the page is hidden and refreshes when the user returns.
- The dashboard refreshes pending settlement tasks periodically and when the page regains focus.
- Browser push notifications can alert opted-in members about relevant expense additions, edits, and removals, recurring expenses, and UPI payment updates.
- Selecting a notification opens the relevant group.
- Toast messages, loading states, skeleton screens, and responsive layouts provide feedback during common actions.

### Sign-in
- Sign in with Google through NextAuth.
- The authenticated Google account is synchronized with the app's user record in MongoDB.
- The backend auth-sync endpoint is protected by a shared server-side secret.

## Tech stack

| Area | Technology |
| --- | --- |
| Frontend | Next.js 14, React 18, JavaScript (Pages Router) |
| Authentication | NextAuth.js 4, Google OAuth |
| Backend | Node.js, Express |
| Database | MongoDB, Mongoose |
| Exchange rates | Open Exchange Rates API (open.er-api.com) |
| Browser notifications | Web Push API, VAPID, service worker |
| Testing | Node.js built-in test runner |
| Deployment | Vercel (frontend), Render or Railway (backend), MongoDB Atlas |

## Repository structure

```text
splitshare/
├── backend/
│   ├── server.js          # Express API and application routes
│   ├── models.js          # Mongoose schemas
│   ├── calculations.js    # Balance, split, rounding, and debt calculations
│   ├── fx.js              # Exchange-rate fetching, caching, and conversion
│   ├── webPush.js         # Web Push / VAPID support
│   └── scripts/           # Utility scripts, including VAPID key generation
└── frontend/
    ├── pages/             # Next.js pages and API routes
    ├── components/        # Reusable UI components
    ├── lib/               # API client and shared utilities
    └── styles/            # Global styles
```

## Getting started

### Prerequisites
- Node.js and npm
- A MongoDB database (MongoDB Atlas free tier is sufficient)
- A Google OAuth 2.0 Client ID and Client Secret

### 1. Configure MongoDB

1. Create a cluster in [MongoDB Atlas](https://www.mongodb.com/cloud/atlas).
2. Create a database user.
3. Configure Network Access for your development environment or deployment platform.
4. Copy the MongoDB connection string. The database name can be `splitshare`.

### 2. Configure and run the backend

```bash
cd backend
cp .env.example .env
npm install
npm start
```

Set the following values in `backend/.env`:

| Variable | Required | Description |
| --- | --- | --- |
| `MONGODB_URI` | Yes | MongoDB connection string |
| `PORT` | No | API port; defaults to 4000 |
| `INTERNAL_API_SECRET` | Yes | Shared secret used by the frontend server and backend |

Generate a strong shared secret, for example:

```bash
openssl rand -hex 32
```

The backend starts at [http://localhost:4000](http://localhost:4000).

### 3. Configure and run the frontend

In a second terminal:

```bash
cd frontend
cp .env.example .env.local
npm install
npm run dev
```

Set the following values in `frontend/.env.local`:

| Variable | Required | Description |
| --- | --- | --- |
| `NEXT_PUBLIC_API_URL` | Yes | Backend URL; use `http://localhost:4000` locally |
| `NEXTAUTH_SECRET` | Yes | Random secret used by NextAuth |
| `NEXTAUTH_URL` | Yes | Frontend origin; use `http://localhost:3000` locally |
| `GOOGLE_CLIENT_ID` | Yes | Google OAuth client ID |
| `GOOGLE_CLIENT_SECRET` | Yes | Google OAuth client secret |
| `INTERNAL_API_SECRET` | Yes | Must exactly match the backend value |

Register the Google OAuth redirect URI:

```text
http://localhost:3000/api/auth/callback/google
```

The frontend is available at [http://localhost:3000](http://localhost:3000). Open it and sign in with Google.

> Keep `INTERNAL_API_SECRET`, `NEXTAUTH_SECRET`, and OAuth client secrets server-side. Do not expose them through `NEXT_PUBLIC_*` variables or commit environment files.

## Web push notification setup

Push notifications are optional. They require a supported browser, notification permission, and HTTPS in deployed environments (localhost is suitable for local development).

1. Generate a VAPID key pair:

   ```bash
   cd backend
   node scripts/generate-vapid-keys.js
   ```

2. Configure these variables in the backend environment:

   | Variable | Description |
   | --- | --- |
   | `VAPID_PUBLIC_KEY` | Public VAPID key |
   | `VAPID_PRIVATE_KEY` | Private VAPID key; keep this secret |
   | `VAPID_SUBJECT` | Contact URI, for example `mailto:you@example.com` |

3. Restart or redeploy the backend.
4. Open the app and choose **Enable push notifications** from the groups dashboard. Allow the browser permission prompt.

The service worker is served from `/sw.js`. Push subscriptions are stored per app user, and expired subscriptions are cleaned up when the push service reports that they are no longer valid. The VAPID private key must never be exposed to the browser.

## Deployment

### Backend — Render or Railway
- Create a web service from this repository and set the root directory to `backend`.
- Use `npm install` as the build command and `npm start` as the start command.
- Configure `MONGODB_URI` and `INTERNAL_API_SECRET`.
- Configure the three VAPID variables if push notifications are required.
- The API exposes `/health` for health checks.

### Frontend — Vercel
- Import the repository and set the root directory to `frontend`.
- Configure `NEXT_PUBLIC_API_URL` with the deployed backend URL.
- Configure `NEXTAUTH_SECRET`, `NEXTAUTH_URL`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, and the matching `INTERNAL_API_SECRET`.
- Register the deployed NextAuth callback URL with Google OAuth:

  ```text
  https://<your-frontend-domain>/api/auth/callback/google
  ```

- Deploy the frontend over HTTPS.

Once deployed, group data is stored centrally in MongoDB and shared with members who sign in and join the same group.

## Running tests

Backend tests use Node.js' built-in test runner:

```bash
cd backend
npm test
```

The frontend production build can be checked with:

```bash
cd frontend
npm run build
```

## Current platform note

SplitShare is intended to be used directly in the browser. PWA installation metadata is currently disabled; the service worker remains in place for browser push notifications.

## Security and scope

SplitShare is designed for sharing everyday group expenses among trusted people. It is not a banking, payment-processing, or accounting platform. UPI handoff opens a payment app, but payment completion is confirmed by the recipient inside SplitShare rather than verified automatically against a bank or UPI provider.
