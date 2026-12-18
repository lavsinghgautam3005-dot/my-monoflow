# MONOFLOW — Your Life Workspace

MONOFLOW is a personal life-management workspace rebuilt from the earlier Protocol OS prototype. It brings daily agenda planning, tasks, calendar, habits, academics, goals, focus sessions, simple expense tracking and an AI assistant into one responsive installable web app.

## Run locally

Serve this folder over HTTP (do not open `index.html` with `file://`):

```bash
python -m http.server 8000
```

Open <http://localhost:8000>. The app shell can be installed as a PWA after it has been opened over HTTP/HTTPS once.

## Main areas

- **Today:** must-finish tasks, daily priorities, schedule, habit check-in, upcoming deadlines and progress at a glance. Unfinished overdue tasks remain visible until completed or rescheduled.
- **Tasks:** due dates, priorities, categories, academic task types, estimates, notes and must-finish flag.
- **Calendar:** local time blocks plus read-only Google Calendar imports.
- **Habits:** daily check-ins and real seven-day history; no artificial life score or hard-coded behaviour claims.
- **Academics:** subjects and academic tasks (assignments, exams and study sessions).
- **Goals:** goals and manually maintained milestones.
- **Focus:** simple 25-minute focus / 5-minute break timer with logged sessions.
- **Finance:** manual expense log and a monthly budget.
- **Weekly review:** factual totals for tasks, habits, focus time, expenses and open/overdue work.
- **AI assistant:** Gemini or OpenAI provider selection; workspace-aware Q&A and a proposed day plan that must be approved before items are added.

## AI providers

Open **Settings → AI provider**, choose Gemini or OpenAI, enter a model ID and paste an API key. The key is kept in page memory only and is cleared when the page reloads. Current defaults are `gemini-3.8-flash` and `gpt-6.3-astra`; model availability can change, so the model field is editable.

The browser calls the provider APIs directly in this personal-use build. That is convenient for local testing but **not safe for a public multi-user app**: keys are available to the running page and potentially browser extensions. Before sharing or publishing the app for others, put AI calls behind a backend with server-side secrets, quotas and access controls. Never commit an unrestricted key to GitHub.

## Google Calendar, Tasks and private Drive backup

1. Create a Google OAuth 2.0 Web application client ID in Google Cloud.
2. Enable **Google Calendar API**, **Google Tasks API** and **Google Drive API**.
3. Add the exact app origin (for local use, e.g. `http://localhost:8000`) to Authorized JavaScript origins.
4. Enter the client ID in **Settings → Google Calendar & Tasks** and connect.

Calendar events are imported read-only for the selected day. Google Tasks are imported from the default task list; checking a Google task in MONOFLOW updates its completion state. OAuth access tokens are held in memory and need to be renewed after reload.

The same OAuth connection also requests Google's non-sensitive `drive.appdata` scope. Use **Settings → Private cloud copy** to save the whole MONOFLOW workspace into the app's hidden Google Drive application-data folder, then restore that copy on another device logged into the same Google account. This is a **manual backup/restore**, not automatic live synchronization; restoring replaces that browser's current workspace. Export a local backup before restoring.

## Data and device portability

MONOFLOW stores its active workspace in this browser's `localStorage`. Use **Settings → Export JSON backup** to back up or transfer your tasks, habits, goals, events, subjects, focus sessions and expenses. Import replaces the current workspace after confirmation. Existing Protocol OS local data is migrated on first load where possible.

This version does **not** have a MONOFLOW account, server database or automatic cross-device synchronization. Google Calendar/Tasks integration does not synchronize MONOFLOW's own private records automatically. The Google Drive app-data backup provides a manual way to transfer the complete workspace between devices.

## Offline behaviour

The service worker caches the app shell for offline startup. Google Fonts, the Google sign-in script and AI/Google API integrations require an internet connection. Offline edits remain in this browser until you export or save a Google Drive copy.

## Scope and safety

Finance entries are manually entered and are not bank-connected. The app is a personal organizer, not a secure vault, medical tool or financial-advice service. Export backups regularly and do not store passwords or highly sensitive information here.
