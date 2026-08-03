# RUReallyLocked

Accountability partner matching for college students because discipline is easier with someone to answer to.

RUReallyLocked pairs you with an accountability partner based on shared goals (running, calling family, LeetCode, whatever you're trying to stick to). Check in daily to keep your streak alive. Miss a day, and you owe your partner collateral...

and you set the stakes.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
  - [Running Locally](#running-locally)
- [Available Scripts](#available-scripts)
- [Routes](#routes)
- [Roadmap](#roadmap)

## Features

| Feature | Description |
|---|---|
| Partner Matching | Get paired with an accountability partner via the matching algorithm |
| Goal Selection | Choose the goal you and your partner are working toward |
| Collateral Selection | Set the stakes for missed check-ins |
| Daily Check-Ins | Log progress and build a streak |
| Streak Calendar | Visualize check-in history at a glance |
| In-App Chat | Message your partner directly |
| Badges | Earn recognition for consistency |
| Reporting | Flag a partner via the report popup |

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | [React 19](https://react.dev/), [Vite](https://vitejs.dev/) |
| Routing | [React Router](https://reactrouter.com/) |
| Backend / Auth / Database | [Supabase](https://supabase.com/) |
| Linting | ESLint |
| UI Extras | canvas-confetti |

## Project Structure

```
RUReallyLocked/
├── src/
│   ├── components/     # Reusable UI components (chat, badges, check-in, etc.)
│   ├── hooks/          # Custom React hooks (auth, database, unread counts)
│   ├── pages/          # Route-level views (Login, Signup, Dashboard, etc.)
│   ├── styles/         # Shared style/color constants
│   ├── types/          # Shared constant definitions (goals, collaterals, schools)
│   ├── utils/          # Utility functions
│   ├── supabaseClient.js
│   ├── App.jsx
│   └── main.jsx
├── index.html
├── vite.config.js
├── eslint.config.js
└── package.json
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 18+
- A [Supabase](https://supabase.com/) project (URL + anon key)

### Installation

```bash
git clone https://github.com/jjjk45/RUReallyLocked.git
cd RUReallyLocked
npm install
```

### Environment Variables

Copy `.env.example` to `.env` and fill in your Supabase credentials:

```bash
cp .env.example .env
```

| Variable | Description |
|---|---|
| `VITE_SUPABASE_URL` | Your Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Your Supabase project's anon/public API key |

### Running Locally

```bash
npm run dev
```

The app will be available at the local URL Vite prints (default `http://localhost:5173`).

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Build for production |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint over the project |

## Routes

| Path | Page |
|---|---|
| `/` | Login |
| `/signup` | Signup |
| `/goal` | Goal selection |
| `/collateral` | Collateral selection |
| `/matching` | Partner matching |
| `/dashboard` | Dashboard (check-ins, streaks, chat, badges) |

## Roadmap

Planned improvements, in no particular order:

- [ ] **Matching visualizer** — surface a word-vectorizer view of the matching algorithm so users can see *why* they were paired with a given partner, not just that they were
- [ ] **Mobile-first restructuring** — reorganize the file/component structure with responsive layouts in mind, so the app scales cleanly from desktop down to mobile
- [ ] **OAuth-based authentication** — move off password-only auth toward OAuth to reduce the app's credential-handling surface and harden account security
