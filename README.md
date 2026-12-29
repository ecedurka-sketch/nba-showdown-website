# Fantasy Showdown NBA MVP (Prototype)

## Included
- Single-page responsive website prototype
- Admin match setup
- Player pool manual entry
- Player CSV/XLSX import
- Lineup manual entry and CSV/XLSX import
- Validation: six unique players, Captain 1.5x salary, salary cap
- Best Team selection and publish preview
- Customer preview: one free Best Team, 19 locked teams
- Manual fantasy-points entry/import and lineup score calculation
- Browser localStorage demo persistence

## Run
Open `index.html` in a modern browser. For best results, run a local static server:
`python -m http.server 8000`
Then visit `http://localhost:8000`.

XLSX import uses the SheetJS browser CDN and therefore needs an internet connection. CSV works without that dependency.

## Important limitations
This is a front-end prototype, not a production marketplace:
- No real user accounts, server database, payment gateway, receipts, or access control.
- Data is stored only in the current browser's localStorage.
- Customer lock screen is a preview; it is not secure payment enforcement.
- CSV parser is intentionally simple; use clean comma-separated files without embedded commas.
- No live DraftKings data feed or official platform integration.
- Confirm current fantasy-sports, payment, tax, advertising, and app/platform rules before commercial launch.
- Do not promise winnings. Keep timestamped published lineup versions and transparent performance records.

## CSV formats
Players: `name,team,position,salary`
Lineups: `team_id,captain,utility1,utility2,utility3,utility4,utility5`
Fantasy points: `name,points`


## Update: lineup file import
The lineup CSV/XLSX file input is wired in this updated build. Upload `sample_20_lineups.csv`
after importing the player pool. The importer expects headers:
`team_id,captain,utility1,utility2,utility3,utility4,utility5`.
It validates all six distinct players, player names, Captain 1.5x salary, and the salary cap.
Import errors are shown in the Lineup Upload panel.


## Customer Marketplace update
- Customer Marketplace tab added.
- Demo customer session using name + email (sessionStorage only).
- Published Best Team details are visible for free.
- Remaining 19 teams show locked placeholders; lineup details are hidden.
- Logout clears the demo session.

Security note: This is only a front-end demonstration. Do not use it to collect real customer credentials or money. Production login requires server-side authentication, password hashing, session/token security, database-backed purchases, and payment-provider verification.
