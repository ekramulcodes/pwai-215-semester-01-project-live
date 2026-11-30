# ক্লাস ১.৭ : Git, GitHub ও Vercel-এ ডিপ্লয়মেন্ট

| | |
|---|---|
| **You will type** | `.gitignore` (3 lines), `README.md` (~12 lines), `vercel.json` (4 lines), 3 hidden fields on the form – plus **terminal commands** |
| **Start from** | `class-06-components-animations/project` |
| **End result** | `class-07-git-deploy/project` + a **live website** |
| **Before class** | Students create a free GitHub account, install Git, and sign up at vercel.com with GitHub |
| **Time plan** | 15 min theory · 35 min Git · 15 min GitHub · 30 min deploy · 10 min homework |

---

## Part A – Theory (15 min)

```
Git    = a "save game" system on YOUR computer (history of every change)
GitHub = a website that stores your Git project online (backup + portfolio + teamwork)
Vercel = takes your GitHub project and makes it a live website (free)
```

The 3 areas of Git (draw it):
```
Working folder  --git add-->  Staging area  --git commit-->  History  --git push-->  GitHub
(you edit)                    (ready to save)                (saved)                  (online)
```

## Part B – Git on your computer (35 min)

### Step 1 · One-time setup
```bash
git --version
```
```bash
git config --global user.name "Your Name"
```
```bash
git config --global user.email "you@example.com"
```
> Use the **same email** as your GitHub account – that's how GitHub knows the commits are yours.

### Step 2 · `.gitignore` – what Git must NOT save
```
.DS_Store
.env
.vercel
```

| Line | Explain |
|------|---------|
| `.DS_Store` | Junk file Mac creates. |
| `.env` | Secret keys/passwords (we'll use these in later semesters). Secrets must never go on GitHub. |
| `.vercel` | A settings folder Vercel may create on your computer. Not needed on GitHub. |

### Step 3 · First commit
```bash
git init
```
```bash
git status
```
```bash
git add .
```
```bash
git commit -m "feat: first version of my portfolio"
```

| Command | Explain |
|---------|---------|
| `git init` | Start tracking this folder (creates a hidden `.git` folder). Run **once** per project. |
| `git status` | "What changed?" – run it all the time. Red = not staged, green = staged. |
| `git add .` | Stage **all** changes (`.` = current folder). |
| `git commit -m "..."` | Save a snapshot with a message. |

### Step 4 · Make a change, commit again (live demo of the daily loop)
Change the hero text → save →
```bash
git status
```
```bash
git diff
```
```bash
git add .
```
```bash
git commit -m "fix: update hero text"
```
```bash
git log --oneline
```
- `git diff` = show exactly which lines changed. `git log --oneline` = list of all saves.

**Commit message rule:** `type: what you did` → `feat:` new thing · `fix:` correction · `style:` design · `docs:` README

## Part C – GitHub (15 min)
1. GitHub → **New repository** → name `portfolio` → Public → **don't** tick "Add README" → Create.
2. Copy the commands GitHub shows:
```bash
git branch -M main
```
```bash
git remote add origin https://github.com/YOUR-USERNAME/portfolio.git
```
```bash
git push -u origin main
```

| Command | Explain |
|---------|---------|
| `git branch -M main` | Name the main branch `main`. |
| `git remote add origin URL` | Connect this folder to the GitHub repo. `origin` = nickname for that URL. |
| `git push -u origin main` | Upload. `-u` remembers it – next time just `git push`. |

Refresh GitHub → your code is online. Show the README is displayed on the repo page.

### Branch + Pull Request (if time, 10 min)
```bash
git switch -c feature/new-section
```
```bash
git push -u origin feature/new-section
```
On GitHub → **Compare & pull request** → Merge. Then:
```bash
git switch main
```
```bash
git pull
```
> Say: "Teams never work directly on `main`. Clients love seeing clean PRs."

## Part D – Deploy on Vercel (30 min)

### Step 1 · `vercel.json` in the project root
```json
{
  "outputDirectory": "public",
  "cleanUrls": true
}
```

| Line | Explain |
|------|---------|
| `outputDirectory` | Only the `public` folder goes online – not `docs`, `README.md` or other working files. Our site is plain HTML, so Vercel has nothing to "build": it just publishes the files. |
| `cleanUrls` | `/contact.html` is shown as `/contact` – shorter, professional URLs. Old links still work. |

### Step 2 · Import the project
1. vercel.com → **Sign up with GitHub** (Hobby plan = free).
2. **Add New… → Project** → find your `portfolio` repo → **Import**.
3. Vercel reads `vercel.json`, so leave all settings as they are → **Deploy**.
4. After ~30 seconds you get a live URL like `portfolio-abc123.vercel.app`.
5. **Settings → Domains** → edit the domain to `yourname.vercel.app` (if the name is free).

### Step 3 · Contact form with Web3Forms
Vercel only hosts files – it has no built-in form inbox. We use **Web3Forms** (free, no JavaScript):
it receives the form and **emails** every message to you.

1. web3forms.com → sign in with your email → **Create Form**:
   - **Form Name:** e.g. `Portfolio contact`
   - **Website URL:** your Vercel domain **without** `https://`, e.g. `yourname.vercel.app`
     (that's why we deploy **before** this step). Testing on your own computer only? Type `localhost`.
   - Click **Create Form** → copy the **access key** shown in the next step.
2. Change the start of the form in `contact.html`:

```html
      <form action="https://api.web3forms.com/submit" method="POST" class="card space-y-8 lg:col-span-2">
        <input type="hidden" name="access_key" value="YOUR-WEB3FORMS-ACCESS-KEY">
        <input type="hidden" name="subject" value="New project request from my portfolio">
        <input type="hidden" name="redirect" value="https://your-site.vercel.app/thank-you.html">
```

| Code | Explain |
|------|---------|
| `action="https://api.web3forms.com/submit"` | The form data now goes to Web3Forms instead of our own page. |
| `type="hidden"` | Sent with the form, but the visitor doesn't see it. |
| `access_key` | Tells Web3Forms which email to send to. This key is **meant** to be in the HTML – it can only send to your email, so it's safe to push to GitHub. |
| `subject` | Subject line of the email you receive. |
| `redirect` | After sending, the visitor goes to **our** thank-you page. Must be the **full live URL**. |

3. Commit + push → open the live site → submit the form → check your email inbox. 🎉

> All our HTML5 validation (`required`, `pattern`, …) still works: the browser checks the form **before** it is sent.

### Automatic deploys
Change something → `git add . && git commit -m "..." && git push` → Vercel publishes the new version automatically → refresh the live
site after ~30 seconds. Every push also gets its own **preview URL** (see the Vercel dashboard → Deployments).
**This is the professional workflow.**

## Common mistakes
- Live site shows "404" everywhere → `vercel.json` missing or `outputDirectory` is wrong (must be `public`)
- Live site has no styles → the Tailwind CDN `<script>` line is missing or misspelled in `<head>`
- Vercel deployment fails → open the deployment's **Logs**; usually a typo (a missing comma or quote) in `vercel.json`
- Form sends but no email → wrong `access_key`, or check the spam folder
- On Windows, `echo "# title" >> README.md` writes UTF-16 and breaks the README on GitHub → create files in VS Code instead
- `git push` asks for a password → GitHub needs a **personal access token** or GitHub Desktop / VS Code sign-in
- Commit messages like "update", "asdf" ❌

## Homework
1. At least **5 more commits** with good messages.
2. Live URL added to `README.md` and to your GitHub profile.
3. Submit the live link + GitHub link in the class group.
