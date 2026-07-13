# Verify: run Float locally and drive it

How to launch Float in a fresh container and observe changes end-to-end.

## Database (PostgreSQL 16 preinstalled, cluster down by default)

```bash
pg_ctlcluster 16 main start
su postgres -c "createdb float && psql -c \"CREATE ROLE floatapp LOGIN PASSWORD 'floatpw' SUPERUSER;\""
su postgres -c "psql -d float -f server/initdb.sql"   # NOT auto-applied by the server, despite CLAUDE.md
su postgres -c "psql -d float -c 'GRANT ALL ON ALL TABLES IN SCHEMA public TO floatapp; GRANT ALL ON ALL SEQUENCES IN SCHEMA public TO floatapp;'"
```

Schema drift fixes required on a fresh DB (startup migrations only cover part of it):

```sql
-- server code writes trip_members.trip_calendar_id, initdb.sql only has trip_id NOT NULL
ALTER TABLE trip_members ADD COLUMN IF NOT EXISTS trip_calendar_id INTEGER REFERENCES trip_calendars(id) ON DELETE CASCADE;
ALTER TABLE trip_members ALTER COLUMN trip_id DROP NOT NULL;
CREATE UNIQUE INDEX IF NOT EXISTS trip_members_trip_calendar_user_uq ON trip_members(trip_calendar_id, user_id);
-- getTripFlights joins this table; it's only created lazily elsewhere
CREATE TABLE IF NOT EXISTS proposal_schedule_links (id SERIAL PRIMARY KEY, proposal_type TEXT NOT NULL, proposal_id INTEGER NOT NULL, scheduled_table TEXT NOT NULL, scheduled_id INTEGER NOT NULL, trip_id INTEGER, created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(), UNIQUE (proposal_type, proposal_id, scheduled_table, scheduled_id));
GRANT ALL ON proposal_schedule_links TO floatapp; GRANT ALL ON SEQUENCE proposal_schedule_links_id_seq TO floatapp;
```

## Server

```bash
DATABASE_URL='postgresql://floatapp:floatpw@127.0.0.1:5432/float' SESSION_SECRET=devsecret npm run dev
```

Serves the full app (Vite middleware included) on **http://127.0.0.1:5000** — no separate client dev server needed. Wait for `/health`.

## Auth gotcha

The dev "demo-user" is fabricated per-request inside `isAuthenticated` only; no session is persisted. Routes *without* that middleware (e.g. `GET /api/trips/:id`) return 401 for the demo user, which breaks most pages. Instead register a real user — it sets a persistent session cookie:

```
POST /api/auth/register {firstName,lastName,email,phoneNumber,username,password}  → 201 + session
POST /api/trips {name,destination,startDate,endDate}                              → trip with .id
```

## Driving the UI

Playwright with the preinstalled browser: `chromium.launch({ executablePath: '/opt/pw-browsers/chromium' })` (install `playwright-core` in a scratch dir). Register + create the trip via `page.request` so the browser context owns the session, then navigate.

Flows worth driving:
- Trip calendar (list view is default): `/trip/:id` — day cards render flights/hotels/activities per day.
- Manual flight dialog on trip page: `/trip/:id` → Flights tab → "Add a flight".
- Manual flight dialog on flights page: `/trip/:id/flights` → header "Add Manual Flight" (`data-testid=button-add-manual-flight`).
- Dialog submit buttons duplicate names with the Save/Propose toggle — use `.last()` for the footer button.
- Day cards: `page.locator('div.overflow-hidden', { hasText: 'Monday, August 10' }).last()` (`.first()` matches the page container).

External location/photo APIs have no keys here; autocomplete shows "No locations found" but free-text airport codes are accepted.
