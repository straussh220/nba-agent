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
- [ ] 15. You install the Apps Script and run tests R10–R12 (R10–R12)

After each step: tick it here, add a line to CHANGELOG.md, and say which test to run.
