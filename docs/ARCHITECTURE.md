# Architecture

## Parts of the page
All of this is in one file, `index.html`, with three screens:
1. **Home**: "השחקנים שלי" (the players you follow) at the top, and a grid of 30 team logos under it (R1, R8).
2. **Team**: the roster, with a photo, number and position for each player, plus an injury tag (R2).
3. **Player**: cards for health (R3), season averages (R4), last 3 games (R5), upcoming games (R6) and articles (R7), plus a "עקוב" button (R8).

The current screen is kept in the address after `#` (for example `#team/13/player/3112335`), so a refresh keeps you on the same screen.

## Where the data comes from
The page reads live data from ESPN every time it opens. ESPN needs no key and costs nothing.
| What | ESPN address (short) |
|---|---|
| Teams | **built into the page** (ESPN's team list blocks browser requests; the 30 teams almost never change) |
| Roster | `nba/teams/{team}/roster` |
| Injuries (whole league) | `nba/injuries` (includes the expected return date) |
| Schedule | `nba/teams/{team}/schedule` |
| Articles | the player's own news list (from `overview`) plus `nba/news?team={team}`, keeping only the ones that mention the player; repeats removed |
| Season averages | `athletes/{player}/overview` |
| Game-by-game stats | `athletes/{player}/gamelog` |

Photos and logos come from ESPN's image server (`a.espncdn.com`).

## Email alerts for every user (R10–R13)
A web page can't send email by itself, so ONE **Google Apps Script** does it for all users. It runs free on Google's servers and sends from the agent's Gmail as "סוכן NBA".
- Its code sits inside `index.html` (hidden block `gasCode`). The student installs it once from the hidden `#admin` screen; its address goes into `MAIL_URL` in `index.html`. Until then the email box is hidden.
- **Sign up**: the user types an email → the script sends "אשר את ההרשמה" (at most one per address per day) → the "אשר" link opens a page "ההרשמה אושרה ✓". Players already followed in that browser come along.
- **"התנתק" vs "הפסק לקבל מיילים":** "התנתק" only clears `nba.email`, `nba.mailOk` and `nba.follow` in this browser (nothing is sent; emails keep coming), so the same browser can switch between emails, each with its own players. "הפסק לקבל מיילים" deletes the user in the script.
- **Same list on every device:** when connected, the home screen asks the script for the email's players and shows that list in "השחקנים שלי" (the script's list is the true one; the browser's `nba.follow` is just a copy).
- **Another device** (an email that was already confirmed): connects at once, no confirmation. The owner gets "התחברת ממכשיר חדש" with a "זה לא אני" button that disconnects that device. At most 3 such emails per address per day. Up to 5 devices per email.
- **"עקוב" / "הפסק לעקוב"** → the page sends email + secret id → works only after confirming → welcome email to that user only.
- **Every hour** each followed player is checked once at ESPN; injury and after-game emails go to all its confirmed followers.
- Every email has "הפסק לקבל מיילים"; the home box has the same button. Both delete the user.
- The script remembers (PropertiesService): per user `u_<email>` (email, confirmed, players, devices = browser ids with a "זה לא אני" token, link tokens, day of last confirmation / new-device email); per player `st_<id>` (last health status and last game emailed).
- Limit: about 100 emails a day in total. The script stops sending when the daily quota is almost gone.

## AI summary on the player screen (R14)
This is the step where an AI model works in every run.
- The player screen (own card above "משחקים קרובים") sends ESPN's English text (injury note, or the latest player note) and ESPN's tag to a **second, separate Apps Script** (code in hidden block `aiCode`, address in `AI_URL`). The email script is not touched.
- That script asks **Google Gemini** (free tier; a short list `GEMINI_MODELS`, the next one is tried when one is busy) for JSON `{status, statusHe, summaryHe}` (statusHe = a short natural phrase such as "פציעה קלה, בספק למשחק הבא"). The key is only in its Script Properties (`GEMINI_KEY`). Same text → saved answer for 6 hours; at most 300 Gemini calls a day.
- **Check in plain code** (`checkAi`): the status is כשיר / בספק / פצוע / לא ידוע; the summary is Hebrew, up to 300 characters; every number in it appears in ESPN's text; statusHe is Hebrew, up to 40 characters, no numbers. Fails → "הסיכום לא זמין כרגע". The AI never replaces ESPN's data: the health card still shows ESPN's own tag.
- Until `AI_URL` is filled, the box is hidden.

## What data is saved
Saved in **localStorage** only, in this browser only:
- `nba.follow`: a list of the players you follow `{ id, name, teamId }` (R8)
- `nba.seen`: the time of your last visit to each player, so new articles get a "חדש" tag
- `nba.email`: the email you signed up with (empty = not signed up)
- `nba.sid`: a random secret id made in this browser; only it can change your players
- `nba.mailOk`: whether you already confirmed
- `nba.mailUrl`: only for testing from `#admin`; a script address that wins over `MAIL_URL`
- `nba.aiUrl`: only for testing from `#admin`; an AI script address that wins over `AI_URL`

Only when you sign up: your email, the secret id and your followed players are sent to the student's Apps Script. Nothing else is sent anywhere.

## Key decisions
- **Live ESPN data**: injuries and articles change every day, so a copy saved inside the file would go out of date. This is an exception to the "nothing from the internet" rule, written down in CLAUDE.md.
- **Efficiency rating (EFF)** is worked out in the page: points + rebounds + assists + steals + blocks − missed field goals − missed free throws − turnovers.
- **Hebrew interface**: player names and articles stay in English, the way ESPN sends them.
- **If ESPN stops answering**, the page shows "אין חיבור למקור הנתונים – נסה שוב" instead of an empty screen.
