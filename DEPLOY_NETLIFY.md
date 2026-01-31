# Deploy IIAP Mock Exam to Netlify

## Option A: Deploy from Git (recommended)

1. **Push your project to GitHub** (if not already):
   - Create a repo, e.g. `iiap-mock-exam`
   - From the `IIAP Mock Exam` folder:
     ```bash
     git init
     git add index.html netlify.toml
     git commit -m "PCTC Mock Exam - ready for Netlify"
     git remote add origin https://github.com/YOUR_USERNAME/iiap-mock-exam.git
     git push -u origin main
     ```

2. **Connect to Netlify:**
   - Go to [app.netlify.com](https://app.netlify.com) and sign in
   - Click **Add new site** → **Import an existing project**
   - Choose **GitHub** and authorize Netlify
   - Select the repo (e.g. `iiap-mock-exam`)
   - **Build settings** (should be read from `netlify.toml`):
     - Base directory: leave empty (or set to the folder that contains `index.html` if the repo root is above it)
     - Build command: *(leave empty – no build)*
     - Publish directory: `.` (current directory)
   - Click **Deploy site**

3. Your site will be live at `https://random-name-12345.netlify.app`. You can set a custom domain in **Site settings** → **Domain management**.

---

## Option B: Drag-and-drop (no Git)

1. Go to [app.netlify.com](https://app.netlify.com) → **Add new site** → **Deploy manually**
2. Drag the **IIAP Mock Exam** folder (the one that contains `index.html` and `netlify.toml`) into the drop zone
3. Netlify will deploy; your site URL will appear when it’s done

---

## Notes

- **Publish directory:** `.` – Netlify serves `index.html` from the root of what you publish.
- **No build:** The app is a single HTML file with CDN scripts; no `npm run build` is used.
- **Redirects:** `netlify.toml` sends all routes to `index.html` so the app works on refresh.
