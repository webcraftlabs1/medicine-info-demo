# MediInfo — Medicine Information Demo Website

A demo medicine information website built by **Usman Nasir**.
It has 3 pages in one file:

1. **Home** — hero, search, categories, popular medicines, health tips
2. **Medicines** — search + category filters, 14 medicine cards
3. **Medicine Details** — uses, how to use, side effects, warnings, storage, related medicines

No login, no payment, no ordering. It is only for medicine information.

> This website is for information only and is not a substitute for medical advice. Always consult a doctor.

## Files

- `index.html` — the full website (HTML + CSS + JavaScript in one file)
- `README.md` — this file

## How to put it live (GitHub + Vercel)

### Step 1: Upload to GitHub

1. Go to [github.com](https://github.com) and log in.
2. Click the **+** button (top right) → **New repository**.
3. Repository name: `medicine-info-demo`
4. Keep it **Public**. Do **not** tick "Add a README file".
5. Click **Create repository**.
6. On the next page, click **uploading an existing file**.
7. Drag and drop `index.html` and `README.md` from this folder.
8. Click **Commit changes**.

### Step 2: Deploy on Vercel

1. Go to [vercel.com](https://vercel.com) and log in (account: `webcraftlabs1`).
2. Click **Add New…** → **Project**.
3. Find `medicine-info-demo` in your GitHub repositories and click **Import**.
4. Do not change any settings. Framework Preset can stay **Other**.
5. Click **Deploy**.
6. Wait about 30 seconds. Vercel will give you a live link like:
   `https://medicine-info-demo.vercel.app`

That is your live link. Send it to the client.

### Step 3: Update the website later

1. Edit `index.html` on GitHub (open the file → pencil icon → make changes → **Commit changes**), or upload a new version of the file.
2. Vercel will automatically deploy the new version in about 30 seconds.
3. The live link stays the same.

## Notes

- The website works on mobile, tablet and desktop.
- To add a new medicine, copy one medicine block in the `MEDICINES` list inside `index.html` and change the name, category and details.
- Built by Usman Nasir — https://www.fiverr.com/webcraftlabs1
