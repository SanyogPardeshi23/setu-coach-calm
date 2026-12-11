# SETU: Surge Evaluation & Transit Utility

SETU is a web prototype that helps suburban train passengers decide where and when to board. It combines passenger crowd reports into a coach-by-coach occupancy score and recommends whether to board now, wait for the next train, or move to another coach, with the reasoning shown.

Built for the Smart India Hackathon, using the Mumbai Central Line as its demo setting.

**Live demo:** https://setu-coach-calm.lovable.app

> **Prototype notice:** Train schedules, upcoming-train occupancy, user profiles and trust verification are demo data or simulations. SETU has no live railway feed and no trained crowd-detection model.

## Features

- Coach-wise crowd levels for a 12-coach rake, with a confidence indicator
- Crowd reporting by level or by empty-seat count, with no ticket required
- Rule-based recommendation that explains itself
- Reports shared across devices through Supabase
- Offline queue that submits reports when the connection returns
- Location-based weighting of reports
- Report history, points and a simulated trust score
- Admin dashboard with a demo simulation

## How it works

### Report weighting

Each report carries one of four levels: Low (0), Moderate (1), High (2) or Very High (3), normalised to a score between 0 and 1. A coach's score is the weighted average of its reports:

```
weight = time decay × reporter trust × location factor
```

| Factor | Rule |
| --- | --- |
| Time decay | Half-life of 180 seconds |
| Reporter trust | 0.5 to 1.5, starting at 1.0 |
| Location | 1.0 within 25 m of a station, then halving every further 500 m (minimum 0.15); 0.7 if location is unavailable |

A coach whose total weight falls below 0.05 is shown as **No recent data**. A coach that has never been reported is shown as **No data**.

### Recommendation

Rules are checked in this order:

1. **Wait:** the train averages more than 70% occupancy, and a train due within 6 minutes is at least 15 percentage points less crowded.
2. **Move coach:** a coach of the same class is at least 15 percentage points less crowded than yours.
3. **Board now:** neither condition applies.

## Pages

| Route | Purpose |
| --- | --- |
| `/` | Station and train selection, average occupancy, recommendation |
| `/train` | Coach-wise occupancy |
| `/report` | Submit a crowd report |
| `/history` | Your reports, points and trust score |
| `/admin` | Aggregation details and demo simulation |

## Tech stack

React 19, TypeScript, TanStack Start and Router, Vite, Tailwind CSS 4, Radix UI, Recharts, Lucide and Supabase.

## Getting started

Requires Node.js 22.12 or later.

```bash
git clone https://github.com/SanyogPardeshi23/setu-coach-calm.git
cd setu-coach-calm
npm install
npm run dev
```

Other scripts: `npm run build`, `npm run preview`, `npm run lint` and `npm run format`.

### Database

The Supabase project URL and publishable key are set in `src/lib/supabase.ts`. To use your own project, replace them and create a `crowd_reports` table with these columns:

`id`, `train_id`, `coach_id`, `level`, `timestamp` (milliseconds since the Unix epoch), `user_id`, `user_trust_score`, `location_verified`, `distance_meters`

Enable Row Level Security and allow only the access the app needs.

## Project structure

```
src/
├── routes/       Pages
├── components/   Interface components
├── engine/       Weighting, trust and recommendation logic
├── store/        Application state and remote sync
├── data/         Demo stations, trains, users and seeded reports
├── lib/          Supabase client and shared helpers
└── utils/        Location check and offline queue
```

## Known limitations

- **Camera scan is a placeholder.** The scan on the report page picks a level from image brightness and chance. It does not detect people or seats.
- **No authentication.** All visitors share one demo user ID, so history can include other people's reports. The admin page is open to everyone.
- **Simulation writes to the shared database.** Reports generated on the admin page are saved alongside real ones and appear for other users.
- **Local state.** Points and trust scores reset when the page is reloaded.
- **Location checks are easy to spoof** and use approximate station coordinates.

## Development with Lovable

This project is connected to [Lovable](https://lovable.dev), and commits to the connected branch sync back to the editor. Do not force-push or rewrite published history.
