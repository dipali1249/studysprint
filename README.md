# StudySprint — Smart Study Planner

A browser-based study tracker for the **IAIB 2026** screening round. Log study sessions, see where
your hours actually go, spot the subject you are weakest at or neglecting, and track progress towards
a weekly study-hours goal.

**No login. No server. No tracking.** Everything is saved in your own browser.

- **Live app:** https://dipali1249.github.io/studysprint/ *(works once GitHub Pages is enabled — see Run it)*
- **Repository:** https://github.com/dipali1249/studysprint
- **Demo video (2–3 min):** `<!-- add your unlisted YouTube / Drive link here -->`

---

## The problem it solves

Students often do not know where their study time goes, which subjects receive the least attention, or
which subjects need more revision. StudySprint turns a plain daily log into three kinds of feedback:

1. **Where the time went** — totals for the last 7 days, per-subject chart, day-by-day chart.
2. **What is being neglected** — date-based alerts such as *"You haven't studied Science for 4 days.
   Time to revise it!"* that disappear as soon as a recent Science session is added.
3. **What is weak** — the weakest subject, chosen by the lowest average confidence rating, with a
   revision suggestion.

---

## Features (mapped to the six mandatory requirements)

| # | Requirement | How StudySprint does it |
|---|---|---|
| **F1** | Add an entry with validation | Form with Date, Subject, optional Topic, Minutes and Confidence 1–5. Rejects blank fields, non-numeric or negative minutes, minutes above 1440, future dates, dates before 2000 and a missing confidence. Each field gets its own inline error message and focus. |
| **F2** | Saved history, newest first | All records are listed newest first (date, then time added). Stored in `localStorage` under the key `studysprint.v1`, so entries survive a refresh, a reopen and a phone restart. No account, no backend. |
| **F3** | Edit and delete | Pencil / bin buttons on every row. Editing opens the same form pre-filled; after saving, every total, chart, progress bar and alert is recalculated and redrawn immediately. Deletes ask for confirmation. |
| **F4** | Filter or search | Filter by subject, by a From/To date range, and free-text search across subject and topic — all three combine, with a live match count and total minutes. |
| **F5** | Goal and dashboard | A weekly target in hours (default 10, editable 1–80) drives a progress bar with percentage and "time left", plus KPI cards, a per-subject bar chart and a 7-day column chart. |
| **F6** | Smart alerts | On the Dashboard (top two, most serious first) and in full on the **Review** tab, with a live count badge on the tab. Six alert rules, all recomputed from live data: (1) each subject not studied for ≥3 days, with the number of days and last date; (2) how far you are from this week's target, or confirmation that you passed it; (3) weakest subject by average confidence; (4) nothing logged today / an inactivity gap in days; (5) study streak; (6) exam countdown. Alerts 1, 2, 4 and 6 change the moment a session is added, edited or deleted. |

### Navigation

Seven tabs, in this order: **Home · Review · Exam · Syllabus · Log · History · Settings** — all of them
fit a 360px phone without scrolling.

The **Home** tab is the dashboard and keeps a two-item alert summary (most serious first) with a *See all
alerts* button. **Review** is one tab for everything you should act on: the full alert list on top and
the study coach tips below it, with a red count badge on the tab so nothing important is missed.

### Syllabus and coverage (Syllabus tab)

You set the syllabus once; your sessions then tick it off.

- **Set the syllabus** — add a subject and a topic or chapter, or paste a whole list at once (one topic
  per line). Duplicates in the same subject are refused with a message.
- **Tick topics while you log** — pick a subject in the Log form and that subject's syllabus topics
  appear as rows with two checkboxes: **Covered** (studied it in this session) and **Revised** (went over
  it again). Both are optional.
- **Coverage** — four KPIs (topics, covered, revised, revision due) and a green progress bar per subject
  showing "3 / 4" covered.
- **Status is derived from your sessions, never stored twice** — a topic reads *Not started*, *Covered ·
  9 Dec* (the first session that ticked it), or *Revised 2× · 11 Dec* (each Revised tick counts). Edit or
  delete a session and the topic status follows immediately.
- **Revision due** — topics covered 14 or more days ago with no revision since, oldest first, so the app
  tells you what to go back to.
- **Delete a topic** — asks first, and strips that topic's ticks from your saved sessions.

### Exam scores (Exam tab)

Log the marks you actually get, per subject, and watch the trend:

- **Add a score** — exam date, subject, optional exam name (e.g. "Unit test 2"), marks obtained and
  *out of*. Validation rejects a blank date or subject, a future date, non-numeric marks, a total of
  zero or less, a total above 1000, and marks higher than the total.
- **Per-subject performance** — average score as a percentage, colour-banded green (≥75%), amber
  (50–74%) and red (<50%), so a weak subject is obvious at a glance.
- **Score trend** — a line chart of your last 8 exams, oldest to newest: a blue line with a filled
  point per exam, horizontal gridlines, numbered y-axis ticks and dates along the x-axis. Hovering a
  point shows the subject, exam name, marks and percentage. It is inline SVG drawn at the container's
  real pixel width (so text stays crisp), redrawn on resize and when the tab opens.
- **KPIs** — exams logged, average score, best subject, and the subject that needs work.
- **Saved scores** — newest first, each with its percentage pill and edit/delete buttons; charts, KPIs
  and the Home graph update immediately.
- **On Home** — an *Exam performance* card shows the same score line chart, compact, captioned
  "average 76% across 9 exams", with a button that opens the Exam tab.

### Bonus features

- **Focus timer** — a 25-minute Pomodoro that pre-fills the log form when it finishes.
- **Study streak** — consecutive days with at least one session.
- **Exam countdown clock** — sits at the top of the Home tab, directly above the weekly progress bar. Set
  an exam date **and start time** in Settings and the dashboard shows a
  live `days : hours : minutes : seconds` clock ticking down to it, with the date and a plain-English
  summary ("2 days, 16 hours to go"). The boxes turn red inside the last 24 hours; once the exam has
  started they hold at `00` and say so instead of counting into negative numbers. It also appears as a
  date-based alert alongside the others.
- **Syllabus tracking** — set your topics per subject, tick them off as sessions cover or revise them,
  and see coverage plus a revision-due list. See the section above.
- **Exam scores and performance graphs** — per-subject averages and a score trend, on the Exam tab and
  on Home. See the section above.
- **Study coach** — the lower half of the **Review** tab: rule-based suggestions built from your own
  numbers (hours still needed and how to split them, which subject to revise next, which subject is
  under-served, session-length advice). A transparent set of rules, not an AI model.

---

## Definitions used

- **"This week"** = the last 7 days including today and the 6 days before it, exactly as the problem
  statement defines it. The date range is printed above the progress bar.
- **Weakest subject** = lowest average confidence in the last 7 days (all-time if the week is empty);
  ties are broken by fewer minutes studied.
- **Study streak** = consecutive days ending today (or yesterday, if today is still unlogged) with at
  least one session.
- **Covered** = a topic has been ticked Covered (or Revised) in at least one session; the date shown is
  the earliest such session. **Revised** = the number of sessions that ticked that topic as Revised.
- **Score percentage** = marks obtained ÷ total marks × 100. Subject averages are the mean of that
  subject's percentages, so a 44/50 and an 88/100 count the same.
- **Sample data** — 11 fictional sessions (Maths, Science, English, History, Computer Science) load on
  first run so the dashboard is never empty. No real personal data is used anywhere. Settings →
  *Delete all sessions* clears them, and *Load sample data* brings them back.

---

## Tech

Plain **HTML + CSS + JavaScript** in one self-contained file. No framework, no build step, no CDN, no
network calls, no API keys or secrets in the repository.

- Storage: `window.localStorage` (single JSON object holding study sessions, exam scores, the syllabus,
  the weekly goal and the exam date/time).
- Charts: hand-built CSS bars — no chart library, so nothing to download on a slow phone.
- Responsive: one column on a phone, four KPI cards and side-by-side fields from 820px up; every tap
  target is at least 40px; tested at 360×800 and 1280×900.
- Accessibility: labelled inputs, `aria-invalid` on failed fields, `aria-pressed` on the confidence
  buttons, `aria-live` on the alert list, visible focus rings.

### Tools, libraries and AI tools used

| Tool | Used for |
|---|---|
| Sarvam AI assistant | Generated the application code and README from the problem statement; the code was then reviewed and tested |
| Google Chrome / Chromium (headless) | Manual and automated testing at desktop and phone sizes |
| Puppeteer Core (testing only) | Scripted the 37 browser checks below; not part of the shipped app |
| No runtime libraries | The app loads zero third-party scripts, fonts or styles |

### Files

```
index.html    the whole app (HTML + CSS + JS, no dependencies)
README.md     this file
screenshot-dashboard-desktop.png
screenshot-dashboard-mobile.png
screenshot-log-mobile.png
screenshot-history-mobile.png
screenshot-review-desktop.png
screenshot-review-mobile.png
screenshot-exam-desktop.png
screenshot-exam-mobile.png
screenshot-syllabus-desktop.png
screenshot-syllabus-mobile.png
```

---

## Run it

1. Open `index.html` in any modern browser — double-clicking the file works, no server needed.
2. Or publish it: create a public GitHub repository, push these files, then **Settings → Pages →
   Deploy from branch → main / root**. The app is then live at
   `https://<username>.github.io/<repo>/`.

Test the live link in a private/incognito window to confirm it opens without a login.

---

## Screenshots

| Dashboard (desktop) | Dashboard (phone) |
|---|---|
| ![Dashboard on desktop](screenshot-dashboard-desktop.png) | ![Dashboard on a phone](screenshot-dashboard-mobile.png) |

| Log form (phone) | History with filters (phone) |
|---|---|
| ![Log form](screenshot-log-mobile.png) | ![History](screenshot-history-mobile.png) |

| Review — alerts and coach (desktop) | Review (phone) |
|---|---|
| ![Review tab](screenshot-review-desktop.png) | ![Review tab on a phone](screenshot-review-mobile.png) |

| Exam scores (desktop) | Exam scores (phone) |
|---|---|
| ![Exam tab](screenshot-exam-desktop.png) | ![Exam tab on a phone](screenshot-exam-mobile.png) |

| Syllabus (desktop) | Syllabus (phone) |
|---|---|
| ![Syllabus tab](screenshot-syllabus-desktop.png) | ![Syllabus tab on a phone](screenshot-syllabus-mobile.png) |

---

## Tested behaviour

Checked in headless Chromium against a served copy of `index.html`, 120 assertions, no console errors:

- Seeded week total `4h 55m`, goal `10h`, streak `7 days`, weakest subject `Science`, progress `49%`.
- Empty submit flags all four required fields; future date, negative minutes and a pre-2000 date are
  each rejected with their own message.
- Adding a 90-minute session moves the week total to `6h 25m`; adding a Science session today removes
  the "haven't studied Science" alert.
- Data survives a reload (13 sessions in `localStorage`).
- Editing 90 → 60 minutes updates the week total to `6h 25m` and switches to the history view.
- Search for "maths" returns 3 rows; a From-date filter returns 4; clearing restores 13.
- Deleting the session restores the earlier totals; 12 rows remain.
- Changing the goal to 6h recalculates the progress bar and the shortfall alert ("35 minutes short").
- The header wordmark sits beside the book logo (checked by element geometry) and the old tagline is
  gone from the DOM.
- Home card order is Exam countdown › Progress this week › Smart alerts (checked by DOM position).
- Exam countdown: empty state before a date is set; with an exam 3 days away at 09:30 it reads
  `02 : 16 : 23 : 49`, matching the real time remaining within 0.5 s, and the seconds tick each second.
  Date and time survive a reload; a past exam shows `00` and "Your exam started on…" rather than a
  negative countdown; four boxes fit on a 360px phone with no overflow.
- No horizontal overflow at 360×800, all seven tabs fit without scrolling, syllabus checkboxes in 36px
  tap targets, every control is ≥40px tall.
- Tab order is Home › Review › Exam › Syllabus › Log › History › Settings, the section order in the
  document matches it, and the app opens on Home with the dashboard visible.
- Syllabus tab sits fifth, after Exam. The sample data loads 16 topics over 5 subjects; the sample
  sessions tick 11 of them off and 2 are marked Revised. Maths reads 3 / 4 covered. A duplicate topic is
  refused; adding one topic then two in bulk takes the count to 19. Logging a session with Trigonometry
  ticked Covered flips it to "Covered · <date>" and covered to 12; a second session ticked Revised makes
  it "Revised 1×"; deleting that session reverts it to Covered; deleting the Statistics topic drops the
  count to 18, and the syllabus survives a reload.
- Exam tab sits third, after Review. The sample data loads 9 fictional exam scores: average 76%, best
  Computer Science (88%), needs work History (42%), 5 bars in the subject chart, 8 points on the trend
  line.
  Adding Physics 45/50 moves the average to 77%; editing it to 25/50 gives 73%; deleting it restores
  76%. Marks above the total, a zero total and a future date are each rejected; scores survive a reload.
  High scores render green (`rgb(15,138,77)`) and low scores red (`rgb(185,28,28)`) — checked from the
  computed style, not just the class name. The trend line is checked as a `rgb(47,79,179)` polyline with
  2.6px stroke, 5 gridlines, numbered y ticks (30…100) and date labels; the SVG's viewBox width equals
  its drawn width, so nothing is squashed. Home shows the same line chart.
- Review tab lists every alert (5–6 with an exam date set) and the coach tips; the Dashboard shows the 2
  most serious; the tab badge equals the full count; "See all alerts" opens Review. The removed
  "What drives these alerts" and "This week at a glance" cards are gone from the DOM, and so are the old
  Alerts and Coach tabs.

---

## Notes for the reviewer

- All data is fictional and lives only in the reviewer's browser. Clearing site data resets the app.
- Export/Import JSON in Settings moves your study sessions, exam scores, syllabus, goal and exam
  date/time between devices without an account. Settings has separate "Delete all sessions" and "Delete all exam scores"
  buttons.
- If a browser blocks local storage (some private windows), the app shows a warning banner instead of
  failing silently.
- Build stamp: `v1.9 · build 13 Dec 2026`, shown in the footer of the app.
