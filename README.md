# Save My Beach – Beach Guard app

The web app for beach guards (phone or computer).

- Alerts: photo, place, danger level and directions for every unsafe report. Guards never see who reported it.
- Live map of alerts and bins. Visitor clean-ups show only as a number, never as a location.
- Tag a bin: stand next to a bin, take a photo and save its GPS location (geotagging).
- Guards create their own account with the guard pass code (`GUARD_CODE` on the server).

## Install
1. Open `guard.html` and set `const API_URL = "https://<your-worker>.workers.dev";` (line ~820).
2. Put all files in a new GitHub repository (keep `fonts` and `icons`).
3. Render.com → New → Static Site → pick the repository → Build command: empty → Publish directory: `.` → Create.
4. Open the site: `index.html` forwards to `guard.html`. Sign up with the guard pass code, then tag your bins.

Demo (view-only by default): open `guard.html?demo=1` or use the demo code (`DEMO_CODE`, default 2026).
