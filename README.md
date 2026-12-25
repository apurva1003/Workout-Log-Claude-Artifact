# Kasrat

A personal workout tracker that runs entirely in your browser. It is a single `index.html` file with no server, no sign-up and no external libraries. Your data stays on your device.

**Live app:** https://apurva1003.github.io/Workout-Log-Claude-Artifact/ (once GitHub Pages is enabled for this repo)

---

## Quick start

1. **Open the app** at the link above, or download `index.html` and open it in any modern browser (Chrome, Edge, Safari, Firefox). It works on phones too. Add it to your home screen for an app-like feel.
2. **Pick a routine.** On **Home**, tap **▶ Start routine**. Three starter routines (Push, Pull, Legs) are already there. Or tap **⚡ Ad-hoc** to start an empty workout and add exercises as you go.
3. **Log your sets.** For each set enter the weight and reps (or minutes and seconds for timed exercises), then tap **○** to mark it done (✅). Tap **＋ Set** to add a set.
4. **Finish.** Tap **Finish workout**, pick how you feel (😣 to 😄), add an optional comment and tap **Save workout**. You get a summary of the muscles you worked.
5. **Make it yours.** In **Routines**, create routines with your own exercises, target sets and reps. In **Settings**, choose kg or lb, theme, accent color and week start day.
6. **Back up your data.** Go to **Settings → Backup JSON** and keep the file somewhere safe. The app reminds you if your last backup is more than 7 days old.

> **Important:** Data is saved in your browser's local storage. Clearing site data, using private browsing, or switching to another device or browser means starting empty. Use **Backup JSON** and **Restore** to move or protect your data.

---

## Features

The app has six tabs: **Home**, **Exercises**, **Routines**, **Analysis**, **History** and **Settings**.

### 🏠 Home dashboard

- **Start routine:** opens your routines, with the one scheduled for today on top. **Resume** continues a workout in progress, and **✕ Cancel** discards it.
- **Rest day:** marks today as a rest day.
- **Animated figure:** drawn in your accent colour.
  - After a workout, it flexes each muscle group you trained today, one by one, from most sets to fewest. It turns around for back, traps, triceps, glutes and hamstrings.
  - With no workout logged today, it sits and meditates.
  - **⏸ Pause / ▶ Play animation** under the figure turns the movement off or on, and each device remembers its own choice. Until you choose, it holds still poses if the device has Reduce Motion turned on (common on iPhone).
- **Motivational quote:** a line you write yourself, shown at the top.
- **Backup alert:** a red **Backup needed now** card with a **Create backup** button when your last backup is more than 7 days old.
- **Streak tracker:** your current and best streak of consecutive workout days. Rest days keep the streak alive but are not counted in it.
- **Calendar:**
  - 🟩 Green = workout done, 🟪 purple = rest day, 🟥 red = missed day. Missed days count only from when you started using the app.
  - Each day shows an emoji for how you felt after the workout.
  - Tap a day to see its workouts: name, place, time, duration, feeling, muscles and comments. The small **Show more ▾** link expands to every exercise, set and sets-per-muscle bar. The edit and delete icons sit at the top right of each workout, and delete asks you to confirm.
  - **Edit** and **Delete** each workout from here, with **Cancel** and **Undo** for deletes.
  - **＋ Log workout here** adds a workout for that past date, and **Mark as rest day** marks it as rest.
- **This week** (with **Last wk**, **2 wks ago** and **3 wks ago** buttons to look back over the past 4 weeks, Monday to Sunday or your chosen week start):
  - The date range and number of workouts in the selected week.
  - A front-and-back body diagram shaded by how much each muscle was trained that week.
  - A bar per muscle, sorted from most sets to fewest, filling toward your weekly target. The dark part of each bar is primary sets and the light part is secondary sets.
  - **Left to hit** lists the muscles not trained yet this week, or "None 🎉". For past weeks it shows **Missed** instead.

### 🏋️ Exercises (exercise library)

- **＋ New Exercise** at the top creates your own exercise: name, type (reps or timed), equipment, primary and secondary muscles (optional) and form cues.

- **257 built-in exercises**, covering:
  - **Equipment:** barbell, dumbbell, kettlebell, machine, Smith machine, cable, band and bodyweight.
  - **Single-side and both-side variants:** for example single-arm, single-leg, both hands.
  - **Cardio and conditioning:** spin, recumbent and air bikes, outdoor cycling, rowing, SkiErg, stair climber, agility ladder drills and treadmill.
  - **CrossFit-style movements:** wall ball, box jump, GHD, toes-to-bar, thrusters and power cleans.
  - **Timed warm-ups, mobility drills, cool-downs and stretches.**
- **Search with three filters**, usable alone or together:
  - **Name:** the "Search exercise by name" box. Every word typed must appear.
  - **Muscle:** chosen from a list of 12 groups, or "No target muscle".
  - **Equipment:** chosen from a list.
  - Up to 50 scrollable results, with a count of how many matched.
- **Favourites:** tap ☆ to star an exercise. Favourites appear first in the Exercises tab, and first in other search lists when no filter is set.
- **Exercise page:** tap an exercise name anywhere in the app (routines, live workout, search lists, history, dashboard, analysis) to open it. Closing it takes you back to where you were. In search lists, tap **＋** or the rest of the row to add the exercise.
  - A front and back body diagram highlighting primary muscles (dark) and secondary muscles (light).
  - Primary and secondary muscles, equipment, and whether it is timed.
  - **📈 Show progress** opens a box with:
    - A line chart of volume over the last 30 workouts that included this exercise, with first, latest and best values. Tap the chart to see any workout. Exercises without weight show total reps, and timed ones show total time.
    - **Last 10 sessions:** a bar graph of volume per session, with the date, sets and total reps under each bar.
    - **First logged session:** date, sets, reps, volume and every set of the first time you did it.
  - **How to do it:** step-by-step form cues.
- **Add or edit exercises:**
  - Name, type (sets × reps or timed) and equipment.
  - Tap muscles once for primary, twice for secondary, a third time to turn off. Muscles are optional, for things like warm-ups.
  - Write form steps, one per line.

### 📋 Routines

- **Create reusable routines:**
  - Give it a name and, optionally, a weekday.
  - Add exercises using the same search filters.
  - **＋ New** next to the search box creates a brand-new exercise without leaving the routine. It's saved to your library and added to the routine.
  - Set target sets and reps (or minutes:seconds for timed exercises) for each exercise.
- **Supersets and trisets:** give exercises the same group letter (A–D) and they run back to back.
- **Drag to reorder:** use the ⠿ handle.
- **Live muscle summary:** while you build a routine it shows the muscles targeted and how many sets each gets. Primary sets are dark, secondary sets are light, and a secondary set counts as ½. Each routine card also shows chips such as "Chest · 6 sets".
- **Routine card buttons:** ▶ **Start** at the bottom, and icon buttons at the top right: edit (notepad and pencil), share (three connected dots) and delete (bin).
- **Share a routine:** the share icon gives you plain text to copy and send to anyone.
- **Import a routine:**
  - Go to **⬇ Import**, paste the shared text, preview it, then add it.
  - The text is checked before anything is loaded: format version, a checksum to catch edited or cut-off text, and limits on names, sets, reps, muscles and equipment. Errors are explained in plain language.
  - Exercises you don't have are added to your library.
- **⚡ Ad-hoc workout:**
  - Starts an empty workout immediately. Add exercises one by one as you log.
  - When you finish, you can save it as a routine.

### ▶ During a workout

- **Logging sets:** weight and reps for each set, or a min:sec time for timed exercises. Timed sets also have a ⏱ stopwatch.
- **Progressive overload hints:** shows what you did last time and suggests a target. If you hit the target reps on every set, it suggests adding 2.5 kg (5 lb). If not, it says to keep the weight and hit the reps. Timed exercises get +5 s.
- **Your last weight:** pre-filled for each exercise.
- **Live muscles worked:** a body diagram and primary/secondary bars that update each time you tick a set. You can hide it.
- **Place:** Gym (default), Home, Park, Lake, Society gym, or **＋ Place** to add your own.
- **Changing exercises mid-workout:**
  - Add an exercise with the same search filters.
  - **＋ New** creates a brand-new exercise on the spot.
  - 🗑 removes an exercise added by mistake. It asks first if you've ticked any of its sets.
  - Drag to reorder.
- **Per-exercise comments:** a comment box on each exercise.
- **Form:** opens the exercise page with form cues and history.
- **Finish:** pick your post-workout feeling (Very bad → Very good) and add a comment on the whole workout.
- **Elapsed timer:** a clock showing how long you've been working out.
- **Cancel:** discards the workout without saving.

### ✅ History

- **Date range:**
  - Shows the **last 7 days** by default.
  - Presets: **Last 3 days**, **Last 7 days**, **Last month**.
  - **Custom** takes a from and to date, limited to one month.
- **Workout cards:** compact cards showing name, date, place, time, duration, feeling, number of exercises and sets, volume, and muscle chips. **Show more** expands to every exercise (with its muscles), every set, the sets-per-muscle bars and comments.
- **Edit a completed workout:**
  - Change the name, date, start time, duration, place, feeling and comments.
  - Change, add or remove sets and exercises, using the search filters to add.
- **Delete:** asks you to confirm or cancel, then offers **Undo** for 8 seconds.
- **＋ Past workout:**
  - Log a workout for an earlier date, with its start time and duration.
  - Optionally **Load routine** to pre-fill the exercises.

### 📊 Analysis

- **Summary stats:** total workouts, workouts this month, total volume, average workout time and average feeling.
- **Body log:**
  - Record weight, waist, chest, arm and thigh.
  - See a trend line for any of them, with the change from first to last entry.
- **Consistency heatmap:**
  - A GitHub-style grid for the last 1, 3 or 6 months. The 1-month view shows the date in each square.
  - Each square is shaded by that day's duration and volume. Hover over one (or long-press on some phones) for details.
- **Duration and density:** for your last 12 sessions, bars show minutes per session and a line shows training density (volume ÷ minutes), with the average and best.
- **Push / Pull / Legs balance (30 days):**
  - A three-part bar with sets and percentages for each group.
  - Shows the push:pull ratio and a short note, such as "Push is well above pull".
- **Muscle balance (30 days):**
  - Sets per muscle, split into primary and secondary.
  - Lists muscles you haven't trained.
- **Charts:**
  - Workouts per week and weekly volume for the last 8 weeks.
- **Progress:** best set per session for any exercise, as estimated 1RM, or seconds for timed exercises.
- **Personal records:** your top 10 lifts.

### ⚙️ Settings

- **Weight unit:** kg or lb.
- **Weekly target sets per muscle:** default 10.
- **Theme:** Auto, Light or Dark.
- **Accent color:** orange, green, blue, pink, red, yellow, brown or purple.
- **Week starts on:** Monday or Sunday. This affects the calendar, weekly tracker, streak and weekly charts.
- **Default sets × reps:** used for new exercises.
- **Backup status:** when your last backup was made, highlighted in red after 7 days.
- **Export CSV:** one row per set, with these columns: date, time, routine, place, exercise, set, weight, reps or seconds, type, exercise comment, workout comment, feeling and duration.
- **Backup JSON and Restore:** described below.
- **Storage used:** how much browser storage is used and roughly what percentage is left, against an estimated 5 MB browser limit.
- **Reset all data:** asks you to tap twice.

---

## Your data

| What | Where |
|---|---|
| Storage | Your browser's `localStorage`, under the key `wl1`, as one JSON document |
| Sent anywhere? | No. Nothing leaves your device |
| Shared between devices? | No. Each browser keeps its own copy |

**What a backup contains:** everything the app stores.
- Workouts.
- The exercise library, including your edits, custom exercises and favourites.
- Routines, rest days, the body log and places.
- Settings and your quote.
- Any workout in progress.

Restoring a backup **replaces** everything on that device. Restore checks the file first and rejects anything that isn't a valid backup.

**Updating the app:** replacing `index.html` with a newer version keeps your data, as long as you open it at the same address. New built-in exercises and new settings are merged in without touching your own changes.

**Moving to a new device or browser:**
1. On the old one, go to **Settings → Backup JSON**.
2. On the new one, go to **Settings → Restore** and choose the file.

> On GitHub Pages, **Backup JSON** and **Export CSV** show the data as text to copy, because file downloads were built for the Claude app. Copy the text into a `.json` or `.csv` file to keep it.

---

## Hosting it yourself

1. Fork or copy this repo.
2. Go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and the `/ (root)` folder, then save.
3. Open `https://<your-username>.github.io/<repo-name>/`.

Each address keeps its own data, so a fork starts empty. All GitHub Pages projects under the same username share one origin, so don't host two apps that use the same storage key.

---

## Built with

Plain HTML, CSS and JavaScript in one file, with no frameworks or dependencies. Built with Claude.

## Cloud sync (optional, Firebase)

The app can also save your data to Firebase (email and password login) in addition to your browser. It is off until you add a Firebase config, so nothing changes if you skip it. Setup steps, Firestore rules and free-tier numbers are in [SETUP-FIREBASE.md](SETUP-FIREBASE.md).

- Storage mode in Settings: Browser + Firebase, Firebase only, or Browser only.
- Merge or Replace when restoring a JSON backup while signed in.
- Data is stored per user, so each person only sees their own workouts.
- On GitHub Pages, Backup JSON and Export CSV fall back to copyable text.
