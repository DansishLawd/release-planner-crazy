# Rollout Calendar (Static, Plug & Play)

A Notion-style rollout planner for indie labels. **No login. No server.** Data is saved locally in your browser via IndexedDB. Default view is **Calendar**, with **Board** and **Timeline** views built in. Export to **.ics** or **CSV** anytime.

## What’s inside
- `index.html` – the app
- `styles.css` – minimalist dark theme
- `app.js` – logic, templates, IndexedDB (simple database)
- `README.md` – this file

## Quick start
### Option A — Open locally (fastest)
1. Unzip the folder.
2. Double-click `index.html` to open in your browser.

> Note: Some browsers restrict database access for `file://` pages. If tasks don’t save, use Option B or run a tiny local server:  
> **macOS/Linux:** `python3 -m http.server` then visit http://localhost:8000  
> **Node:** `npx serve` then open the shown URL

### Option B — Deploy on Vercel (recommended)
1. Create a new empty GitHub repo.
2. Upload the **contents of the unzipped folder** (do not nest the files in another directory).
3. Go to **vercel.com → New Project → Import from GitHub** and pick your repo.
4. Vercel will deploy it automatically. You’ll get a live URL with HTTPS.

> This app is 100% static (no server, no build step). Vercel is free for this use.

## Using the app
- **Create a project**: Click **New Project**, choose **Single / EP / Album**, set your **Release Date**. It auto-generates the ideal tasks on a professional timeline.
- **Calendar** (default): Navigate months, click a task to edit. Week labels (W-3, W+2, etc.) show context relative to release.
- **Board**: Kanban columns (**To Do / In Progress / Done**). Click **Advance** to move a task across.
- **Timeline**: Compact, chronological list grouped by weeks.
- **Filters**: Top right – filter by **Status**, **Category**, or **Search**.
- **Export**: Use **Export .ics** (for Google/Apple/Outlook Calendar) or **Export CSV**.
- **Backup/Restore**: **Backup JSON** saves everything to a file. **Import Backup** restores it.

## Optional notes
- Data is stored per-browser in IndexedDB. To use across devices, export a backup and import on the other device, or export the `.ics` to keep calendars in sync.
- Want multi-user real-time? We can later plug in Supabase or Firebase, but this version stays zero-setup.

## Support
If anything looks off (layout, calendar math, exports), ping me with a screenshot and I’ll ship a fix.
