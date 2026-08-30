# Deploying The Chore Board to your own domain

This version of the app is rebuilt to run as a normal standalone website —
it no longer depends on Claude's built-in storage. Instead, the shared board
data (people, chores, assignments) lives in **Firebase Firestore**, a free
real-time database. Personal info (your name, your board code) is saved in
your browser's `localStorage`.

You do **not** need to know how to code to do this. It's copy/paste and
clicking buttons. It'll take about 15–20 minutes the first time.

---

## Step 1 — Create a free Firebase project (~5 min)

1. Go to https://console.firebase.google.com and sign in with any Google account.
2. Click **"Add project"**, give it any name (e.g. "chore-board"), and finish
   the setup wizard (you can skip Google Analytics — click "Not right now" if asked).
3. Once inside your new project, in the left sidebar click **Build → Firestore Database**.
4. Click **"Create database"**.
   - Choose any location close to you.
   - Choose **"Start in test mode"** (we'll tighten this in Step 4).
5. In the left sidebar, click the **gear icon → Project settings**.
6. Scroll down to **"Your apps"** and click the **`</>`  (Web)** icon to register a new web app.
   - Give it any nickname (e.g. "chore-board-web"). You do **not** need Firebase Hosting — skip that checkbox.
7. Firebase will show you a code block that looks like this:

   ```js
   const firebaseConfig = {
     apiKey: "AIza...",
     authDomain: "chore-board-xxxxx.firebaseapp.com",
     projectId: "chore-board-xxxxx",
     storageBucket: "chore-board-xxxxx.appspot.com",
     messagingSenderId: "123456789",
     appId: "1:123456789:web:abcdef123456"
   };
   ```

   **Copy this whole object.** This is not a secret password — it's fine that
   it lives in public website code. Firebase protects your data via the
   security rules from Step 4, not by hiding this config.

## Step 2 — Paste your config into the app (~1 min)

1. Open `index.html` (the file in this folder) in any text editor.
2. Find this block near the top of the `<script>` section:

   ```js
   const firebaseConfig = {
     apiKey: "PASTE_YOUR_API_KEY",
     authDomain: "PASTE_YOUR_PROJECT.firebaseapp.com",
     ...
   };
   ```

3. Replace it entirely with the object you copied from Firebase in Step 1.
4. Save the file.

## Step 3 — Put the code on GitHub (~5 min)

Vercel deploys from a GitHub repository, so the code needs to live there first.

1. Go to https://github.com and sign in (or create a free account).
2. Click the **"+"** in the top right → **"New repository"**.
3. Name it anything (e.g. `chore-board`), keep it Public or Private (either
   works), and click **"Create repository"**.
4. On the next page, click **"uploading an existing file"**.
5. Drag in `index.html` (and this `README.md` if you want) and click
   **"Commit changes"**.

## Step 4 — Lock down your database (~3 min)

Test mode (from Step 1) leaves your database wide open to anyone on the
internet indefinitely — fine for testing, not for real use. Let's restrict it
so only this app's board documents can be read/written:

1. Back in Firebase, go to **Firestore Database → Rules**.
2. Replace the contents with:

   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /boards/{boardId} {
         allow read, write: if true;
       }
     }
   }
   ```

3. Click **Publish**.

   **Honest caveat:** this still means *anyone who knows or guesses a board
   code* can read/write that board — same trust model as before (the code is
   the only lock, like a shared Wi-Fi password). That's appropriate for a
   family chore chart. If you ever want real per-user logins instead, that's
   a bigger project involving Firebase Authentication — let me know if you
   want to go there later.

## Step 5 — Deploy on Vercel (~5 min)

1. Go to https://vercel.com and sign up (the "Continue with GitHub" option is easiest).
2. Click **"Add New… → Project"**.
3. Find and **Import** the GitHub repo you made in Step 3.
4. Vercel will auto-detect it as a static site — you don't need to change any
   build settings. Click **"Deploy"**.
5. After a minute, Vercel gives you a live URL like
   `chore-board-yourname.vercel.app`. Open it and confirm the app loads and
   works (try creating a board, adding a person and a chore).

## Step 6 — Connect your purchased domain (~5 min, plus DNS wait time)

1. In your Vercel project, go to **Settings → Domains**.
2. Type in your domain (e.g. `ourchorechart.com`) and click **Add**.
3. Vercel will show you either:
   - A **CNAME** record to add, or
   - Two **A** records to add (if using the root domain, e.g. `ourchorechart.com` with no `www`).
4. Go to wherever you bought the domain (GoDaddy, Namecheap, Google Domains,
   etc.), find the **DNS settings** for that domain, and add exactly the
   record(s) Vercel showed you.
5. This can take anywhere from a few minutes to a few hours to activate
   (DNS propagation). Vercel's Domains page will show a green checkmark once
   it's live.

Once that checkmark appears, your custom domain is the live app — send that
link to your family instead of the `.vercel.app` one.

---

## What changed from the Claude-artifact version

- **Storage:** `window.storage` (Claude-only) → Firebase Firestore (shared
  data) + `localStorage` (your name/board code on your own device).
- **Syncing:** instead of checking for updates every 4 seconds, changes now
  push to everyone instantly via Firestore's real-time listener — so it's
  actually snappier than before.
- **Everything else** (board codes, admin roles, mobile day view, chore
  templates) works exactly the same as the version you were using in Claude.

## If something's not working

- **App loads but nothing saves:** double-check the `firebaseConfig` values
  in `index.html` were pasted in exactly, with no leftover `PASTE_YOUR_...`
  placeholders.
- **"Permission denied" errors in the browser console:** check Step 4 — your
  Firestore rules may still be in test mode's default (which *expires* after
  30 days, after which everything stops working until you set real rules).
- **Domain not connecting:** DNS changes can take a few hours; Vercel's
  Domains page will tell you what's wrong if anything's misconfigured.
