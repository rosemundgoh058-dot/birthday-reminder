# Customer Birthday Reminder — phone & PC app

An installable web app (PWA). Once it is online at an `https://` address, you install it from the browser onto your phone and PC. It then opens like a normal app, with its own icon, and works offline.

## What's in this folder

| File | Purpose |
|---|---|
| `index.html` | The app |
| `manifest.webmanifest` | App name, icon and colours (makes it installable) |
| `sw.js` | Offline support |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` | App icons |

Upload **all** of these files together. The app does not work as an installable app if you open `index.html` directly from your computer: it must be served from an `https://` address.

## Step 1 — Put it online (free, one time, about 10 minutes)

### Option A: Netlify Drop (easiest, no coding)
1. Go to https://app.netlify.com/drop and create a free account.
2. Drag this whole `birthday-reminder-pwa` folder onto the page.
3. Netlify gives you an address like `https://something.netlify.app`. That is your app's address.
4. Optional: in Site settings, rename it, e.g. `https://my-birthdays.netlify.app`.

### Option B: GitHub Pages
1. Create a free GitHub account and a new **public** repository, e.g. `birthday-reminder`.
2. Click **Add file → Upload files**, drag in every file from this folder, then **Commit**.
3. Go to **Settings → Pages**, set *Source* to **Deploy from a branch**, branch **main**, folder **/ (root)**, and **Save**.
4. After a minute your address is `https://<your-username>.github.io/birthday-reminder/`.

**Privacy:** the app's code becomes public, but **no customer data and no API key are in these files**. Your customer list and OpenAI key are saved only on each device where you use the app. A stranger who opens the address sees an empty app.

## Step 2 — Install it

| Device | How |
|---|---|
| **Android** (Chrome) | Open your app address → tap **Install app** at the top of the app (or Chrome menu ⋮ → **Install app / Add to Home screen**). |
| **iPhone / iPad** | Open the address in **Safari** → tap **Share** → **Add to Home Screen**. |
| **Windows PC** (Edge or Chrome) | Open the address → click **Install app** at the top of the app, or the install icon in the address bar. It appears in the Start menu. |
| **Mac** (Chrome/Edge, or Safari → File → Add to Dock) | Same as Windows. |

## Step 3 — First-time setup on each device
1. **Settings → Sign messages and cards as:** your company name.
2. **Settings → OpenAI API key** (optional, only for importing PDF or photo lists): paste your key and press **Save settings**. Excel and CSV import do not need it.
3. **Import list** to load your customers.

## Good to know
- **Each device has its own list.** The phone and PC don't sync. Import the same Excel file on each, or use **All customers → Copy list as CSV** to move or back up a list.
- **Offline:** after the first open, the app, Excel import and PDF export work without internet. PDF or photo import (OpenAI) and sending by WhatsApp or email need internet.
- **Updates:** if you change `index.html`, upload it again (Netlify: drag the folder again; GitHub: upload the file again). Installed apps pick up the new version the next time they open online.
- **Clearing browser data** for the site deletes that device's list. Keep a CSV backup.
