# WorkStatus — Working Web App Package

This folder contains everything you need to run and share **WorkStatus** as a working web app on any phone or laptop—no complicated setup required.

## What's Inside
- `index.html` — The complete working web app (all 5 screens + Raise a Blocker modal + auto-saving in the browser via `localStorage` + Reset Demo Data button).
- `manifest.json` — Lets users install it to their phone home screen like an app.
- `package.json` — Optional helper if a developer wants to run it with a local server.

## Option 1: Share a Live Link in 2 Minutes (Easiest — Netlify Drop)
1. Unzip `workstatus_app.zip` on your computer.
2. Go to **https://app.netlify.com/drop** in your browser.
3. Drag and drop the **`workstatus_app` folder** onto the page.
4. Copy the live link Netlify gives you and share it with anyone—it works on desktop and mobile!

## Option 2: Free Permanent Portfolio Link (GitHub Pages)
1. Create a free account on **https://github.com** and create a new **public** repository (e.g., `workstatus`).
2. Upload `index.html` and `manifest.json` into the repository.
3. Open **Settings → Pages**.
4. Under **Source**, choose **Deploy from a branch** → select `main` and `/ (root)` → click **Save**.
5. After ~1 minute, GitHub gives you a permanent link (`https://<your-username>.github.io/workstatus/`).

## Option 3: Open Locally on Your Laptop
- Just double-click `index.html` to open it in Chrome, Edge, Safari, or Firefox.
- Your changes (new blockers, status updates, replies, stars) save automatically in your browser. Click the small circular **Reset** icon next to Rohan Mehta's name in the sidebar anytime to restore the sample data.

## Important Note About Multi-User Sync
- Out of the box, changes save **per device/browser** using `localStorage`, which is ideal for demos, case studies, and personal testing.
- When you are ready for **real-time syncing across a whole team** (so an employee's Urgent blocker instantly pings the manager's phone), connect `state.items` inside `index.html` to a free real-time database like **Firebase Firestore** or **Supabase** (plus push notifications or a Slack webhook).
