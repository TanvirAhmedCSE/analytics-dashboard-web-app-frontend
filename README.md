# Analytics Dashboard: Frontend

Turn raw data into clear insight. Upload a CSV or JSON file, filter it, and watch every chart and number update without reloading the page.

**[Watch the demo](https://player.cloudinary.com/embed/?cloud_name=zojdyo06&public_id=analytics-demo1_uqsn2z)**

---

## Features

**Data and charts**
- Upload CSV or JSON datasets (up to 5 MB)
- Bar, line and donut charts
- Group by any column, then count rows or calculate average, total, lowest or highest
- KPI cards for the filtered data
- Paginated data preview

**Filters**
- Date range: all time, last 7, 30 or 90 days
- Category values
- Minimum and maximum for number columns

**Reports**
- Export the filtered rows as CSV
- Export the KPI cards and chart as an A4 PDF
- PDF libraries load only when you export, for a faster first load

**Accounts**
- Sign up with a 6 digit email verification code
- Log in, forgot password and reset password
- Change your name and password in Settings
- Show or hide password fields

**Responsive layout**
- Collapsible sidebar on desktop and tablet
- Slide-out menu on phones

## Roles

| Action | Admin | Viewer |
|---|:---:|:---:|
| View charts, filter and preview data | Yes | Yes |
| Upload and delete datasets | Yes | No |
| Export CSV and PDF | Yes | No |
| Manage user roles | Yes | No |

Demo datasets cannot be deleted.

## Tech Stack

| Purpose | Library |
|---|---|
| UI | React 19 |
| Build tool | Vite 8 |
| Routing | React Router 8 |
| Charts | Recharts 3 |
| PDF export | jsPDF 4, html2canvas |
| Styling | Plain CSS |

## Getting Started

### Requirements
- Node.js **22.22 or newer**
- npm
- A running instance of the backend API

### Installation

```bash
# 1. Install dependencies
npm ci

# 2. Create your environment file (Windows: copy .env.example .env)
cp .env.example .env

# 3. Start the development server
npm run dev
```

The app opens at `http://localhost:5173`.

### Environment Variables

| Variable | Description | Default |
|---|---|---|
| `VITE_API_URL` | Base URL of the backend API, including `/api` | `http://localhost:4000/api` |

Example:

```env
VITE_API_URL=https://your-backend.onrender.com/api
```

> Vite reads environment variables at build time. Restart the dev server, or rebuild, after changing them.

### Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Serve the production build locally |

## Project Structure

```
├── public/                 # Static files (favicon)
├── src/
│   ├── components/         # Reusable UI: layout, charts, table, filters, forms
│   ├── lib/
│   │   ├── export.js       # File download helpers
│   │   ├── filters.js      # Filter state and API mapping
│   │   └── pdf.js          # PDF export, loaded on demand
│   ├── pages/              # Login, register, verify, reset, dashboard, users, settings
│   ├── api.js              # API client and token handling
│   ├── auth.jsx            # Auth context
│   ├── config.js           # App settings
│   ├── useCountdown.js     # Resend code timer
│   ├── App.jsx             # Routes
│   ├── main.jsx            # Entry point
│   └── styles.css          # Global styles
├── index.html
├── vercel.json             # SPA rewrite rule
└── vite.config.js
```

## API Endpoints Used

All paths are relative to `VITE_API_URL`.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/auth/register` | Create an account |
| POST | `/auth/verify-email` | Verify the email code |
| POST | `/auth/resend-code` | Send a new code |
| POST | `/auth/login` | Log in |
| POST | `/auth/forgot-password` | Request a reset code |
| POST | `/auth/reset-password` | Set a new password |
| GET | `/auth/me` | Restore the session |
| PATCH | `/auth/profile` | Update name |
| PATCH | `/auth/password` | Change password |
| GET, POST | `/datasets` | List or upload datasets |
| GET, DELETE | `/datasets/:id` | Dataset details or delete |
| POST | `/datasets/:id/analytics` | KPIs and chart data |
| POST | `/datasets/:id/rows` | Paginated rows |
| POST | `/datasets/:id/export` | CSV download |
| GET | `/users` | List users (admin) |
| PATCH | `/users/:id/role` | Change a user's role (admin) |

## Deployment (Vercel)

1. Push the project to a Git repository and import it in Vercel.
2. Keep the detected framework preset: **Vite**.
3. Set the Node.js version to **24.x** in the project settings.
4. Add the `VITE_API_URL` environment variable.
5. Deploy.

`vercel.json` sends every route to `index.html`, so refreshing a page such as `/settings` works.

## Troubleshooting

| Problem | What to check |
|---|---|
| "Cannot reach server" | The backend is running and `VITE_API_URL` is correct. A sleeping server may need a minute to wake up. |
| Requests blocked in the browser | The backend CORS settings must allow the frontend's address. |
| No verification email | Check the spam folder. The code expires in 10 minutes. |
