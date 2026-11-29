# Changelog
<!-- Newest first. One line per change: date, what changed, which requirement. Claude adds a line after every change. -->
<!-- Example: - 2026-11-24: Added the score screen (R3) -->
- 2026-11-29: The student tested from the public link (sign-up, confirm, second device, welcome email, unsubscribe): R12, R13 pass. R10, R11 wait for a real game (R12, R13)
- 2026-11-29: #admin link now opens the list of Apps Script projects instead of creating a new empty project each time (R13)
- 2026-11-29: Signing up with an email that was already confirmed connects at once (no confirmation email); the owner gets a "התחברת ממכשיר חדש" email with "זה לא אני" to disconnect it (max 3 a day). Clicking an old confirm link now says "ההרשמה כבר אושרה ✓". R13 test updated. Needs the Apps Script code pasted and published again (R13)
- 2026-11-29: Published on GitHub Pages: https://straussh220.github.io/nba-agent/ (public repo straussh220/nba-agent); link in README (R13)
- 2026-11-29: New "parquet" design (draft B): warm wood colors with plank lines, orange header bar, a stripe in the team's color on team and player cards, bigger numbers, health shown as a colored pill, gentle card animation; dark mode is "parquet in the evening" (cosmetic)
- 2026-11-29: The student ran R1–R9: all pass (R1–R9)
- 2026-11-29: Fixed roster gaps the student found: if ESPN's roster list leaves out a photo, the page tries ESPN's usual NBA photo address and then its college photo address, for rookies (initials only when ESPN really has none); a player with no number at ESPN shows "בלי מספר". R2 acceptance test updated (R2)
- 2026-11-29: Fixed "עקוב" showing "(unknown)" after a new script install: the home screen now asks the script every time, and if it doesn't know your email, shows the sign-up form again (R13)
- 2026-11-29: `MAIL_URL` updated to the new deployment that has the ESPN fix (R12, R13)
- 2026-11-29: Fixed "עקוב" failing with SyntaxError: ESPN's site.api server answers Google with an HTML page (testEspn showed it), so the Apps Script now falls back to the other ESPN server in both directions, keeps going if one part fails, and has a `testEspn` check. The site's error message now shows the reason (R12)
- 2026-11-29: `MAIL_URL` now points to the new Apps Script project with the `uid` fix (the old project's address ran the old code) (R13)
- 2026-11-29: Fixed sign-up failing ("לא הצלחנו לשלוח"): Google blocks requests with a parameter named `sid`, so the browser id is now sent as `uid` (site + Apps Script) (R13)
- 2026-11-29: The student installed the Apps Script; its Web App address is now in `MAIL_URL`, so the sign-up box shows on the home screen (PLAN 20, R13)
- 2026-11-29: Built email sign-up for every user (PLAN 16–19): one Apps Script for all users (subscribe, confirm link, unsubscribe link in every email, each player checked once per hour), sign-up box on the home screen, hidden `#admin` install screen. Tested with fake Google objects (20 checks). Not live until the student installs it (step 20) (R10–R13)
- 2026-11-29: Planned the version for every user (sign up with email, confirm, publish on GitHub Pages): new R13, PLAN steps 16–22, ARCHITECTURE section. Not built yet (R10–R13)
- 2026-11-29: Email alerts with Google Apps Script: welcome email on "עקוב", email after every game and when health changes; new R10–R12; "התראות למייל" section on the home screen (R10–R12)
- 2026-11-29: Built the NBA agent in index.html (replaces checkers): teams, roster, health, averages + efficiency, last 3 games, upcoming games, articles, follow (R1–R9). Team list built in, because ESPN's team-list address blocks browsers (R1)
- 2026-11-29: New project, NBA agent: wrote REQUIREMENTS (R1–R9), ARCHITECTURE and PLAN; added the ESPN exception to CLAUDE.md; rewrote README. (The lines below are from the old checkers project.)
- 2026-11-24: Added "🏠 Return to menu" (R12) and "🔄 Restart" (R13) buttons; left games do not count. Stricter R1 test (menu first)
- 2026-11-24: Built the full game in index.html: menu, board, moves, jumps, kings, bot (3 levels), avatars, end pop-up, undo, score, past games review (R1–R11)
- 2026-11-24: Filled REQUIREMENTS (R1–R11), ARCHITECTURE and PLAN
