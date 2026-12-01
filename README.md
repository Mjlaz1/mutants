# Week 13 Playoff Picture (live from ESPN)

Files:
- `index.html`: the page
- `netlify/functions/espn.mjs`: small read-only helper that fetches league 885703's scores from ESPN once a minute
- `netlify.toml`: tells Netlify where things are

## Setup (about 10 minutes, no coding)

### 1. Put the files on GitHub
1. Make a free account at github.com if you don't have one.
2. Click **+ → New repository**. Name it e.g. `playoff-picture`. Choosing **Private** is fine. Click **Create repository**.
3. Click **uploading an existing file**, then drag in everything from this folder **including the `netlify` folder** (drag the folder itself so the path stays `netlify/functions/espn.mjs`). Click **Commit changes**.
   - Never put your ESPN cookies in any of these files.

### 2. Connect it to Netlify
1. Log in at app.netlify.com (sign up with your GitHub account, that's easiest).
2. **Add new project → Import an existing project → GitHub**, pick `playoff-picture`.
3. Leave the build settings blank (no build command; publish directory is `.`). Click **Deploy**.

### 3. Add your ESPN cookies as secrets
1. On a computer, log into ESPN Fantasy in Chrome and open your league.
2. Press F12 (or right-click → Inspect) → **Application** tab → **Cookies** → `https://fantasy.espn.com`.
3. Copy the values of **espn_s2** and **SWID** (SWID includes the `{ }` braces).
4. In Netlify: **Project configuration → Environment variables → Add a variable**:
   - `ESPN_S2` = the espn_s2 value
   - `ESPN_SWID` = the SWID value
   (Mark them as secret if offered.)
5. **Deploys → Trigger deploy → Deploy project** so the function picks them up.

Open your `….netlify.app` link. The bar above the games should say **Live from ESPN**. Share that link with the league.

## If something goes wrong
- **"ESPN said no: cookies … expired"**: copy fresh espn_s2/SWID values, update the two variables, redeploy.
- **"Live scores aren't set up yet"**: the variables are missing or misspelled; redeploy after adding them.
- **"Couldn't reach ESPN"**: ESPN hiccup or they changed their unofficial API; the page still works with manual picks.
- To change league/season/week later, add `ESPN_LEAGUE_ID`, `ESPN_SEASON` or `ESPN_WEEK` variables (defaults: 885703, 2026, 13).

## Safety notes
- The cookies act like your ESPN login. They live only in Netlify's environment variables, are never sent to the page, and the helper only reads league scores.
- If you think they leaked, log out of ESPN everywhere and set fresh values.
- Netlify's free plan is enough; if it ever ran out of credits the site pauses rather than charging you.
