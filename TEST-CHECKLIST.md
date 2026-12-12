# Roll Call – Test Checklist

## Before testing
1. Extract the ZIP file.
2. Open a terminal in the extracted folder.
3. Run `python -m http.server 8000` (Python must be installed).
4. Open `http://localhost:8000` in Chrome or Edge.

## Test cases
- [ ] Enter subject, date, and student names (one per line).
- [ ] Confirm duplicate names trigger a warning; blank lines are ignored.
- [ ] Set a mix of P, A, L, E and verify attendance totals.
- [ ] During recitation, mark a student P or L and verify they become eligible; mark a student A or E and verify they are excluded.
- [ ] Test Mark all P and Mark all A.
- [ ] Confirm a session cannot start if nobody is P or L; verify a Late-only roster can start.
- [ ] Confirm P and L students appear in the shuffled queue while A and E are excluded.
- [ ] Click Shuffle List several times and inspect the full order each time.
- [ ] Start without manually shuffling; verify an automatic shuffle.
- [ ] Verify grade buttons show no point values.
- [ ] Test Correct, Tried, and Unable and verify each increments attempts and turns exactly once.
- [ ] Verify Correct=1, Tried=0.5, Unable=0 points in the Excel export.
- [ ] Verify the next student appears only after grading.
- [ ] Finish a round and start a new round with a fresh shuffle.
- [ ] Grade through both the randomizer and roster controls; verify the same point mapping and turn tracking.
- [ ] Undo either kind of grade and verify points, attempts, turns, and randomizer state revert.
- [ ] Search for a student in the roster.
- [ ] Open and close the INFO panel from both screens; confirm each shows screen-specific guidance.
- [ ] Search for a student in Edit attendance; verify matching marks remain editable and no-match feedback appears.
- [ ] Reshuffle during the random draw and during an active turn; verify the button stays visible, the current turn is preserved, and remaining eligible students stay in the queue.
- [ ] Confirm Reshuffle list and Undo last action share the same row.
- [ ] Export Excel and open it; check subject/date, all students, P/A/L/E, and accumulated points.
- [ ] Refresh the page; session data should be lost by design (memory-only).
- [ ] Load once, then switch browser offline and reload to test app-shell caching.

## Important
Session data is held in memory only and is lost on refresh or close. Export before leaving. Service Worker caching requires localhost or HTTPS; it does not cache student records.
