# Burnac fleet management

A web app for tracking the Burnac fleet: repairs, safety inspections, PMB, mechanics, unit info, decal work and supplier costs. It replaces the *Fleet Management.xlsm* workbook.

- **Hosting:** GitHub Pages (free), straight from this repo.
- **Data:** Google Firebase (free tier). Everything saves as soon as you make a change, and everyone sees updates live.
- **Access:** one shared team password. Behind the scenes it signs in to a single Firebase team account. The password is checked by Firebase and is never stored in this repo.

## One-time setup (about 15 minutes)

### 1. Create the Firebase project
1. Go to <https://console.firebase.google.com> and click **Create a project**. Name it something like `burnac-fleet`. Google Analytics isn't needed.
2. In the project, open **Build › Firestore Database** and click **Create database**. Pick the location **northamerica-northeast2 (Toronto)** or the nearest one, and choose **production mode**.
3. Open **Build › Authentication**, click **Get started**, and enable:
   - **Google**
   - **Email/Password** (optional, for people without a Google account)

### 2. Connect this website to Firebase
1. In **Project settings** (the gear icon) › **General**, scroll down to **Your apps** and click the **Web** icon (`</>`). Register an app called `fleet-web`. Firebase Hosting isn't needed.
2. Firebase then shows a `firebaseConfig` block. Copy its six values into **`firebase-config.js`** in this repo, replacing the `PASTE_…` placeholders, and commit the change.

### 3. Lock it down to your team
1. In **Firestore Database › Rules**, paste in **`firestore.rules`** and click **Publish**.
2. In **Authentication › Sign-in method**, make sure **Email/Password** is enabled.
3. In **Authentication › Users**, click **Add user**:
   - Email: `team@burnac-fleet.app` (must match `FLEET_TEAM_EMAIL` in `firebase-config.js`)
   - Password: the team password (6 characters or more)
4. In **Firestore Database › Data**, create the document `config/access` with an array field `emails` that contains `team@burnac-fleet.app`.

**To change the team password:** Authentication › Users › team@burnac-fleet.app › ⋮ › Reset password, or delete the user and add it again with the new password. Everyone then has to sign in again with the new password.

### 4. Turn on the website
1. In this repo on GitHub, go to **Settings › Pages**. Set **Source** to *Deploy from a branch*, branch **main**, folder **/ (root)**, and save.
2. After a minute, the site is live at `https://<org>.github.io/<repo>/`.
3. Back in Firebase, go to **Authentication › Settings › Authorized domains** and add `<org>.github.io`.

### 5. Load the fleet data (once)
Open the site and enter the team password. The database starts empty, so the site shows a **Load starting data** button. Press it once to import the 85 units and cost tables from `data/seed.json`.

## Day-to-day use
- **Report a problem** (top right): log an issue on a unit.
- **Fixed** on the Repairs tab: puts a unit back to active.
- **Done today** on the Safety or PMB tab: resets that unit's date to today.
- Click any unit number to edit all its details. Every change can be undone from the bar at the bottom of the screen.
- **Backup** (top bar, or the bottom of the page on phones): download a full backup (.json) or a spreadsheet for Excel (.csv), or restore from a backup file. A restore downloads a safety copy of the current data first.
- **Undo** (top bar, or Ctrl+Z): steps back through your last 30 changes on this device, deleted units included.
- **☾ / ☀** switches between dark and light mode.

## Files
| File | What it is |
|---|---|
| `index.html` | The whole app |
| `firebase-config.js` | Your Firebase project settings (fill in during setup) |
| `firestore.rules` | Security rules: only listed emails can read or write |
| `data/seed.json` | Starting data, used once by the **Load starting data** button |

## Notes
- The Firebase settings in `firebase-config.js` aren't secret. Google expects them to be public. The security rules are what protect the data.
- `data/seed.json` holds a copy of the fleet data as of setup, and it's public if this repo is public. Once the data is loaded you can delete that file, or make the repo private (GitHub Pages on a private repo needs a paid GitHub plan).
