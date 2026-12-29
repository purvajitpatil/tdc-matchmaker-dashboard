# TDC Matchmaker Dashboard

**A dashboard that helps a matchmaker browse clients, find compatible matches and write the introduction.** Runs fully in the browser on sample data.

**[Live demo](https://tdc-matchmaker-dashboard-wine.vercel.app)** · login `matchmaker@tdc.com` / `tdc@2025`

`React 18` `Vite` `Tailwind CSS` `React Router` `Gemini API`

## Screenshots

![Ranked matches for one client](screenshots/matches.png)

![Client directory](screenshots/clients.png)

All people shown are made up.

## Highlights

- **Transparent scoring:** each match gets 0 to 100 points in five groups, and the card shows the points per group.
- **AI on request:** Gemini explains why two people fit and drafts an introduction email that the matchmaker can edit or regenerate. Without a key, the app uses prepared texts.
- **Client directory** with search, filters, detailed profiles and notes saved in the browser.

## How the score works

| Group | Points | Looks at |
|---|:-:|---|
| Core | 30 | Age, height, income |
| Values | 25 | Children, relocation, pets |
| Lifestyle | 20 | Diet, drinking, smoking |
| Culture | 15 | Religion, caste, family type |
| Profession | 10 | Job stability, education |

The core rules follow the traditional preferences in the project brief and differ by gender. They are kept in one file, [`matchingLogic.js`](src/utils/matchingLogic.js), so they are easy to read and change.

## Run it

You need Node.js 18 or later.

```bash
git clone https://github.com/purvajitpatil/tdc-matchmaker-dashboard.git
cd tdc-matchmaker-dashboard
npm install
cp .env.example .env      # optional: add a Gemini key as VITE_GEMINI_API_KEY
npm run dev               # http://localhost:5173
```

## Project structure

```
src/components    login, dashboard, profile, match cards, notes
src/data          110 sample clients and 100 sample matches
src/utils         scoring and Gemini calls
```

## Limits

- A prototype without a server. The login is checked in the browser and protects nothing, and all data stays in `localStorage`.
- A key set as `VITE_GEMINI_API_KEY` ends up in the public bundle. Restrict it to your domain, or enter a key in the app's settings instead.
- "Send match" does not send a real email.
- All profiles are made up. No automated tests yet.
