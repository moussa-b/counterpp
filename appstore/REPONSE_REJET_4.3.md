# Réponse au rejet 4.3 / 4.2.6 (brouillon)

À coller dans la réponse à App Review (limite : 4000 caractères). Texte brut,
sans mise en forme. Il ne reste qu'à remplacer `[[ton nom]]`.

---

Hello,

Thank you for the review. I believe Counter++ meets guidelines 4.3(a), 4.3(b) and 4.2.6, so I am replying instead of resubmitting.

1. What the app does
Counter++ is a memorization aid based on repetition. People learn poems or quotes by heart by repeating them a set number of times. The hard part is tracking dozens of items over weeks: how often each was repeated, which reached their target, and how regular the work was. Each item is a counter with its own target, step, color and note, with progress shown toward the target. Counters are grouped in folders and can be reordered. Every count is saved with its date, giving statistics per counter and per folder by day, week, month or year, as a chart and a table. The screen stays awake while counting. Data stays on the device, with JSON export/import and optional sync through a backend I also wrote. No account needed.

2. Intended users
People who memorize by repetition over long periods: students learning poems, quotes or other texts, and anyone repeating many distinct items toward a target. It was built for members of my family, who use it daily. It has been on Google Play since July 26, 2025, with 1,000+ downloads: https://play.google.com/store/apps/details?id=com.bdzapps.counter.counter

3. Gap it fills
Tally counters count one thing and keep no history. They answer "how many so far?", not "how much did I work on this poem this month?", "which items are below target?" or "was I regular?". Counter++ is built around those questions. Habit trackers track yes/no habits, not hundreds of repetitions of distinct items.

4. Beta testing
I started the app in May 2024. For over a year before any public release, members of my family used it daily as the beta. It was released on Google Play in July 2025; the iOS build is the same Flutter codebase. Changes from that use:
- chart and table could disagree for a counter: fixed
- JSON export/import, so data survives a phone change
- screen kept awake during long counting sessions
- counter value not correctly reset or kept: fixed
- first-launch tutorial, as new users missed folders and statistics
- optional sync and data recovery, to restore data on a new device
- error reporting and an in-app log screen to diagnose reported problems, then a data export fix
- text overflow (tutorial buttons in French) and a startup crash: fixed
- font bundled in the app, so it displays correctly offline

5. Standalone or suite
Counter++ is a standalone product.

6. Could it be part of another app
No.

7. Code shared with my other apps
No. The only thing in common with another app on my account is the Flutter framework itself. No app code, module or asset is shared. I wrote Counter++ from scratch starting in May 2024.

8. Code shared with third-party apps
No. It uses only standard open-source packages (Flutter, Riverpod, sqflite, fl_chart). No template, app builder or white-label SDK. All the app logic, database schema, statistics, sync and UI are my own work.

9. Created for a third party
No. I am the sole developer and own the concept, content and branding. The idea came from family members who needed help memorizing; nobody provided content or branding or commissioned the app.

Thank you for taking another look.

[[ton nom]]
