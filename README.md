# AI Tools Channel – Idea Tracker

A one-page tracker for your video ideas. It scores each idea, builds the weekly message you send to Claude, plans your posting days, and tracks views, clicks and earnings. It works on your phone too.

You can use it in two ways:

- **Browser only (0 minutes of setup):** open the page and start adding ideas. Ideas are saved in that browser only.
- **Saved to Google Sheets (about 15 minutes, once):** every idea is saved to your Google Sheet, so you can see it from any device and nothing gets lost.

---

## Part 1 – Put the page on GitHub Pages (5 minutes)

1. Sign in at [github.com](https://github.com) (create a free account if needed).
2. Click **+** (top right) → **New repository**. Name it `idea-tracker`, choose **Public**, tick **Add a README file**, click **Create repository**.
3. Click **Add file → Upload files**. Upload **index.html** only. Click **Commit changes**.
4. Go to **Settings → Pages**. Under *Branch*, choose **main** and **/ (root)**, then **Save**.
5. After 1–2 minutes your page is live at `https://YOUR-USERNAME.github.io/idea-tracker/`. Bookmark it on your phone.

Only `index.html` goes to GitHub. Your Sheet's address and access code never go in that file; you type them into the page's Settings, and they stay in your browser.

---

## Part 2 – Connect your Google Sheet (10 minutes)

1. Go to [sheets.new](https://sheets.new) to create a new Google Sheet. Name it **AI Tools Ideas**.
2. In the Sheet: **Extensions → Apps Script**.
3. Delete everything in the editor and paste the whole contents of **Code.gs**.
4. Near the top, find this line and put your own access code between the quotes (any word or number you'll remember, no spaces), for example:
   `const ACCESS_CODE = 'kunal2027';`
   Click the **Save** icon.
5. Click **Deploy → New deployment**. Click the gear next to *Select type* → **Web app**.
   - Execute as: **Me**
   - Who has access: **Anyone**
   - Click **Deploy**. Google asks for permission: **Authorize access → choose your account → Advanced → Go to project (unsafe) → Allow**. This warning appears for every personal script; it only lets the script use this Sheet.
   - Copy the **Web app URL** (it ends in `/exec`).
6. Open your tracker → **Settings**. Paste the **Web app URL** and type your **access code** → **Save**. The badge at the top turns green: **Synced with Sheet**.

Do the same in Settings on every device you use (phone, laptop). The URL and code stay the same; nothing expires or changes.

Any ideas you added before connecting are copied to the Sheet automatically. The Sheet gets two tabs: **Ideas** and **Posts**.

**Why "Anyone" is safe here:** the script refuses every request without your access code. Don't share the code. To change it, edit the line in Code.gs, then Deploy → Manage deployments → pencil icon → Version: **New version** → Deploy, and type the new code in Settings.

**Updating to a new Code.gs (for example, to get the Files tab):** paste the new Code.gs, keep your `ACCESS_CODE` line, Save, then Deploy → Manage deployments → pencil icon → Version: **New version** → Deploy. Google asks for permission again because the script now also saves files to your Drive: Authorize access → your account → Advanced → Go to project (unsafe) → Allow. The URL stays the same.

**If you change Code.gs later:** Deploy → Manage deployments → pencil icon → Version: **New version** → Deploy. The URL stays the same.

---

## First thing to do

Open **Settings → Add holiday calendar (13 Dec – 3 Jan)**. It adds 22 holiday-season videos, each already dated, so your Schedule tab is full until 3 January. Then go to **Send to Claude**, tick the first 7, and copy the message.

## How to use it each week

| Tab | What you do there |
| --- | --- |
| **Find ideas** | Your Sunday checklist (40 min): which websites to open, what counts as "trending" on each, how to check the money side, the 2-minute test, and the scoring guide. Ticks reset every week. |
| **Ideas** | The purple **Today** card shows what to post today (tap **Mark as posted** when done). **+ Check a new tool** opens the checker: tick the yes/no questions and it gives the score out of 20 and the verdict (Make it / Keep for later / Skip). Set the best 5–7 to **Picked**. |
| **Send to Claude** | Tick the Picked ideas → **Copy message for Claude** → paste into your Claude chat → **Mark ticked as "Sent to Claude"**. |
| **Schedule** | **Auto-fill empty days** gives each day one video. Each day also shows that day's tasks. |
| **Timing** | The posting-time experiment. Each day shows a test time (12:30, 5:30, 7:30 or 9:30 pm in turn). **Mark as posted** logs the exact time on all three platforms; 24 hours later the post appears under "Fill in the numbers": copy views, likes, comments, shares, saves and new followers from each app. The page shows which time gets the most views, and **Copy data for Claude** sends it all to Claude for a full analysis. |
| **Files** | Upload screen clips, finished videos, logos, affiliate documents and reports. They go into an **AI Tools Channel** folder in your Google Drive, in sub-folders the tracker creates (one per video if you choose "For a specific video"). Up to 20 MB per file; upload bigger files in the Drive app into the same folder. Needs the Google Sheet connected. |
| **Results** | Every Saturday, open each posted video and fill in views, clicks, signups and earnings. Make more videos like your top 3. |

Status flow: **Idea → Picked → Sent to Claude → Video ready → Posted** (or **Dropped**).

## Troubleshooting

- **Badge says "Sheet offline – saved here":** check the URL ends in `/exec` and the access code matches. Changes are kept and sent when the connection works again.
- **"Wrong access code":** type it exactly as in the `ACCESS_CODE` line of Code.gs (capitals matter).
- **"Set your access code in Code.gs first":** you left `type-your-code-here` in Code.gs. Change it, save, and deploy a new version.
- **Page not found on GitHub:** wait 2 minutes after enabling Pages and check the file is named exactly `index.html`.
