# Northstar — Personal Productivity & Life Hub

## Run locally
Open `index.html` in a modern browser. Data is stored in that browser's localStorage. Export a JSON backup before clearing browser data or switching devices.

## Install as a PWA
For full PWA installation/offline caching, serve this folder over HTTPS (or localhost). On iPhone/iPad, open the deployed site in Safari → Share → Add to Home Screen. On macOS Chrome/Edge, use the Install app option; in Safari, use Add to Dock where available. The service worker cannot be registered from a `file://` URL.

## What's in v1
- Dashboard with countdowns, verse card, Bible check-in, anchors, weekly completion and streak.
- Editable daily anchors and friction tags.
- Local timetable with Gym Day and Rest / Football Day templates.
- Assessments, completion marks and searchable error log.
- Griffith planning: savings buckets, NDIS checklist and weekly budget simulator.
- To-do list, brain dump inbox, mood/one-win log.
- JSON export/import.

## Google Calendar and cloud sync
Not connected in this prototype. Google Calendar two-way sync requires OAuth client setup and Calendar API scopes; do not embed a client secret in frontend code. Cloud sync needs authentication and a backend (e.g. Supabase/Firebase). Keep localStorage as an offline cache and sync records using stable IDs and updated-at timestamps.


## Visual refresh (v1.2)
- Rain-on-window atmospheric background with liquid-glass panels and tactile controls.
- Home screen is a modular launcher; the persistent side and bottom navigation are removed.
- Mood labels are Great, Good, Okay, Low, Rough, with optional Tired and Energised tags.
- Assessment creation/editing/results use a focused editor; each Griffith savings bucket has its own edit action.


## Version 1.3 appearance update
- Added animated rainy-night and emerald rainy-forest wallpapers. The motion is CSS-based (slow camera drift, falling rain and drifting mist), so no streaming video is required.
- Appearance settings let you switch scenes, pause animation, adjust background darkness and glass blur, and enable reduced motion.
- Every workspace section now has a Back to home control.
- Appearance preferences are saved separately in this browser and do not overwrite your Northstar planning data.
