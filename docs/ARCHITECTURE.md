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

## Email alerts (R10–R12)
A web page can't send email by itself, so a small **Google Apps Script** does it. It runs free on Google's servers, even when the computer is off, and sends from your Gmail to you.
- Its code sits inside `index.html` (hidden block `gasCode`). The "העתק קוד" button copies it with your secret key filled in.
- **"עקוב" / "הפסק לעקוב"** → the page calls the script's Web App address with the key → the script adds or removes the player and sends a welcome email.
- **Every hour** the script checks each player: if the health status changed it sends an injury email; if there's a new game in the gamelog it sends the game stats and the next game.
- The script remembers (in Google's PropertiesService): the list of players, and for each one the last health status and the last game it emailed about, so nothing is sent twice.

## What data is saved
Saved in **localStorage** only, in this browser only:
- `nba.follow`: a list of the players you follow `{ id, name, teamId }` (R8)
- `nba.seen`: the time of your last visit to each player, so new articles get a "חדש" tag
- `nba.mailKey`: the random secret key that is also inside your Apps Script code
- `nba.mailUrl`: the Web App address of your Apps Script (empty = emails not connected)

Nothing is sent anywhere.

## Key decisions
- **Live ESPN data**: injuries and articles change every day, so a copy saved inside the file would go out of date. This is an exception to the "nothing from the internet" rule, written down in CLAUDE.md.
- **Efficiency rating (EFF)** is worked out in the page: points + rebounds + assists + steals + blocks − missed field goals − missed free throws − turnovers.
- **Hebrew interface**: player names and articles stay in English, the way ESPN sends them.
- **If ESPN stops answering**, the page shows "אין חיבור למקור הנתונים – נסה שוב" instead of an empty screen.
