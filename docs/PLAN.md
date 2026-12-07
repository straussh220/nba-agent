# Build plan
Every step names its requirement. Claude ticks a box when the step is built; you run the tests.

- [x] 1. A new `index.html` (Hebrew, right to left) with three empty screens and the `#` address handling (R1, R2, R3)
- [x] 2. Home: a grid of 30 teams, plus loading and error messages (R1)
- [x] 3. Team screen: the roster with photo, number, position and an injury tag (R2)
- [x] 4. Player screen: the health card with status, injury, return date, days left and the last update (R3)
- [x] 5. Season averages card, with the efficiency rating (R4)
- [x] 6. Last 3 games table (R5)
- [x] 7. Upcoming games card, in Israel time (R6)
- [x] 8. Articles card (R7)
- [x] 9. "עקוב" button and "השחקנים שלי" on the home screen, saved in localStorage (R8)
- [x] 10. Phone layout check and fixes (R9)
- [x] 11. Apps Script code (inside index.html): hourly check, injury email, after-game email (R10, R11)
- [x] 12. Welcome email when you follow a player, including when the next update will come (R12)
- [x] 13. "התראות למייל" section on the home screen: copy code, steps, connect, send to all (R10–R12)
- [x] 14. "עקוב" / "הפסק לעקוב" tells the Apps Script (R12)
- [x] 15. ~~You install the single-user Apps Script~~ cancelled: replaced by steps 16–22 below

## Version for every user: sign up with email (approved 2026-11-29; steps 16–21 done)
Goal: a user only types their email and confirms; no code, no setup. The student installs ONE Apps Script once, from a dedicated Gmail account, and publishes the site on GitHub Pages.

- [x] 16. Apps Script for many users: per user (email, secret id from their browser, confirmed?, players); actions subscribe / follow / unfollow (email + secret id), email links confirm / unsubscribe (small Hebrew HTML page); hourly check fetches each player once and emails all their followers; one confirmation email per address per day; sender name "סוכן NBA". Keep the existing email builders in `gasCode` (R10–R13)
- [x] 17. Site: "התראות למייל" becomes one email field + "הירשם" + "בדוק את המייל ואשר"; save email + secret id in localStorage; `renderFollow` sends them; sentence "המייל שלך משמש רק להתראות, ותוכל להפסיק בכל רגע" (R12, R13)
- [x] 18. Move install steps + "העתק קוד" to a hidden `#admin` screen (R13)
- [x] 19. Test in the browser with fake Google objects: 2 users, confirm, both follow the same player (checked once, 2 emails), unconfirmed user gets nothing, unsubscribe, wrong secret id rejected (R10–R13)
- [x] 20. Student: create a Gmail account for the agent, open `#admin`, install, give Claude the Web App URL; Claude writes it into `index.html` (R13)
- [x] 21. Publish on GitHub Pages (with the GitHub connector), put the link in README.md (R13) → https://straussh220.github.io/nba-agent/
- [ ] 22. Student: sign up from the link with a personal email, confirm, follow a player, run R10–R13, send to a friend (R10–R13) — R12, R13 pass; R10, R11 wait for a real game / injury change

## AI step in every run (approved 2026-12-07; steps 23–27 done)
Why: the TA said every run must include a step where an AI model works; code written by Claude Code counts as fixed code, not AI.

- [x] 23. CLAUDE.md: approved exception for Google Gemini (free tier) and a second Apps Script; the key lives only in its Script Properties (`GEMINI_KEY`), never in index.html, git or the chat (R14)
- [x] 24. New, separate AI Apps Script (the email script is not touched), code in a hidden block `aiCode` in index.html: gets the ESPN text + ESPN status, asks Gemini for JSON `{status, summaryHe}`, keeps answers 6 hours for the same text, stops after 300 calls a day (R14)
- [x] 25. Check in plain code before showing anything: valid JSON, status from the closed list, summary up to 300 characters, every number in the summary appears in the ESPN text. Fails → "הסיכום לא זמין" (R14)
- [x] 26. Player screen: "🤖 סיכום AI" box in the health card, "ה-AI קורא את העדכון..." while waiting, and "⚠ ה-AI קרא בטקסט: ..." when its status differs from ESPN's tag (R14)
- [x] 27. Test in the browser with a fake Gemini: good answer, garbage answer, a made-up number, no answer, status different from ESPN (R14)
- [x] 28. Student: create a free Gemini key (Google AI Studio), make the new Apps Script, paste the code, put the key in Script Properties, deploy, give Claude the address (about 15 min) (R14)
- [ ] 29. Claude writes the address into index.html and publishes; student runs R14 on a fit, an injured and a questionable player and takes the 3 runs' screenshots again (R14)

Limits to remember: a free Gmail sends about 100 emails a day from Apps Script, for all users together.

After each step: tick it here, add a line to CHANGELOG.md, and say which test to run.
