# CheckIn

A location-based social app: check in at real venues, see what is happening nearby, and keep a record of where you have been.

**Why it exists:** the check-in apps that had this feature set either died or turned into ad surfaces for the venues that paid. This one pulls venues from OpenStreetMap instead of a paid places API, so every business in the map data is discoverable, not just the ones with a marketing budget.

**What it does:** real venues from OpenStreetMap, a map and list view, an activity feed filtered by distance, a trending tab, friend connections, replies and likes, profiles with streaks and achievements, saved venues, and an installable PWA with offline behavior.

**Built by [Matthew Robin](https://github.com/mrobin88)** — React 18, TypeScript, Supabase, MapLibre.

Live: [checkin-app-psi.vercel.app](https://checkin-app-psi.vercel.app)

---

## Features

**Discovery** — Nearby venues from OpenStreetMap via the Overpass API, rendered on a MapLibre map with a synchronized list. Distance filtering on the activity feed, and a Hot tab ranking venues by recent check-in volume.

**Social** — Check in with a comment, reply to check-ins, likes, bookmarks, friends, and a profile with stats, streaks, achievements, and saved places. Google sign-in through Supabase Auth, with an optional anonymous check-in mode.

**Trust** — Velocity checks reject check-ins that would require physically impossible travel between two points, per-user hourly rate limits cap abuse, and venue owners can submit a claim that goes to pending approval rather than granting access automatically.

**Mobile** — Installable PWA with a web manifest, service worker, haptics, pull-to-refresh, and geolocation handling.

---

## Architecture

```
src/
  App.tsx           Shell: map, feed, and trending tabs
  components/       22 components (map, feed, modals, profile, settings)
  contexts/         Auth state and profile avatar
  hooks/            Geolocation, pull-to-refresh
  lib/
    supabase.ts     Client and connection health check
    overpass.ts     OpenStreetMap venue queries
    geohash.ts      Proximity encoding and distance
    antiSpoof.ts    Velocity and rate-limit checks
    notifications.ts
  types/            Venue, CheckIn, Message, User
```

**Data** — Supabase Postgres with six tables: `users`, `friendships`, `messages` (check-ins and replies), `likes`, `bookmarks`, `venue_claims`. Row-level security and realtime replication on messages and friendships.

**Maps** — MapLibre GL with OpenStreetMap raster tiles. No Google Maps or Foursquare dependency.

---

## Engineering notes

**No paid places API.** Venues come from OpenStreetMap through Overpass, which keeps the app free to run and covers businesses that never signed up for a listings service. The tradeoff is that Overpass is a shared public endpoint, so queries are scoped to a radius and cached client-side rather than issued per keystroke.

**Anti-spoofing is real, not decorative.** `antiSpoof.ts` computes travel velocity between a user's consecutive check-ins and rejects anything above roughly 150 m/s, plus an hourly cap per user. Check-in radius verification is 100 meters. This stops the obvious "check in from home to every venue in the city" abuse without requiring a device attestation SDK.

**Realtime without a custom backend.** Supabase realtime subscriptions handle feed updates and messages directly from the client, so there is no separate websocket server to operate.

**Offline-tolerant shell.** The service worker and manifest make the app installable and keep the shell usable when connectivity drops, which matters for a location app used on the street.

---

## Local setup

Requires Node 20+ and a Supabase project.

1. **Environment** — create `.env`:

```
VITE_SUPABASE_URL=your-project-url
VITE_SUPABASE_ANON_KEY=your-anon-key
```

2. **Database** — in the Supabase SQL editor, run `SCHEMA_SIMPLE.sql`. Then enable Realtime for `messages` and `friendships` under Database → Replication.

3. **Auth** — enable the Google provider under Authentication → Providers and add your redirect URL.

4. **Run** — `npm install && npm run dev`, then open `http://localhost:5173`.

**Optional profile photos:** create a public `avatars` storage bucket with an authenticated upload policy scoped to `{user_id}/*`.

**Deploy:** `npm run build`, deploy `dist/`, set the two `VITE_` variables in the host, and add the production URL to Supabase Auth redirect URLs.
