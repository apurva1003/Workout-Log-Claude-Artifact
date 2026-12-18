# Firebase setup (cloud sync)

The app works without any of this. Cloud sync only switches on once you paste a Firebase config into `index.html`. Until then it behaves exactly as the browser-only version.

Everything below fits the free **Spark** plan. No credit card needed.

## What gets stored where

| Firestore path | What | Size |
|---|---|---|
| `users/{uid}/workouts/{id}` | one doc per logged workout | ~1–1.5 KB each |
| `users/{uid}/data/library` | exercise library + favourites | ~80 KB |
| `users/{uid}/data/routines` | routines | small |
| `users/{uid}/data/profile` | settings, body log, places, rest days, quote | small |
| `users/{uid}/data/session` | the workout currently in progress | small |

Each person only ever sees their own `users/{their uid}` data.

## Free-tier numbers (Spark)

- 50,000 reads/day, 20,000 writes/day, 1 GiB stored
- Opening the app reads every workout once. 600 workouts means about 600 reads per open. 20 opens a day is about 12,000 reads (24% of the quota).
- Writes are only the changes you make (a few per workout, ~100/day at the very most).
- A single Firestore document is capped at 1 MB. The library doc is about 80 KB, so there is plenty of headroom.

## Steps

1. **Create the project.** Go to <https://console.firebase.google.com>, Add project, give it a name, turn **Google Analytics off**.
2. **Register a web app.** Project overview, the `</>` icon, give it a nickname. Skip Firebase Hosting (this app is served by GitHub Pages). Copy the `firebaseConfig` values shown.
3. **Paste the config** into the `firebaseConfig` block near the top of the script in `index.html`. These values are public by design. The security comes from the Firestore rules in step 6.
4. **Turn on sign-in.** Build, Authentication, Get started, Sign-in method, enable **Email/Password**.
5. **Create the accounts.** Authentication, Users, Add user. Create one for yourself and one per person you want to allow. There is no sign-up screen in the app on purpose.
6. **Create the database.** Build, Firestore Database, Create database, **production mode**, pick a nearby region (for example `asia-south1` for India). Then open the **Rules** tab, paste the contents of `firestore.rules`, replace the example emails with the emails you created in step 5, and **Publish**.
7. **Authorize your site.** Authentication, Settings, Authorized domains, Add domain: `apurva1003.github.io`.
8. **Publish the app.** Serve the updated `index.html` from GitHub Pages. Open it, go to Settings, Cloud sync, Sign in.

## Optional: lock the API key to your site

Google Cloud Console, APIs and Services, Credentials, open the browser key for this project, Application restrictions, **Websites**, add `https://apurva1003.github.io/*`. Leave localhost out unless you test locally.

## Using it

- **Storage mode** (Settings, Cloud sync):
  - *Browser + Firebase* (default): every change is saved to both places.
  - *Firebase only*: the browser copy is no longer used. You must be signed in. Switch only when you trust the sync.
  - *Browser only*: cloud sync is off.
- **First sign-in:** if the cloud is empty the app offers to upload this device's data. If the cloud already has data and this device has workouts the cloud lacks, it asks whether to merge them in, discard them, or pause.
- **Conflicts:** the cloud wins. A workout edited on two devices at once keeps the cloud version.
- **Restoring a JSON backup** while signed in asks **Merge** (adds missing items, deletes nothing) or **Replace** (the cloud becomes exactly the file).
- **Offline:** changes are queued and sent when you are back online.

## Troubleshooting

- *"Access denied"*: the signed-in email is not in the `allowed()` list in the published rules.
- *Sign-in works but nothing loads*: check that the Firestore database exists and the rules are published.
- *"Couldn't load Firebase"*: you are offline, or a blocker is stopping `gstatic.com`.
