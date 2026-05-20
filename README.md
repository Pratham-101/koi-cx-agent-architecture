# KOI CX Agent — Solution Architecture

Interactive solution architecture reference for the KOI CX Agent platform.

**Live site:** _(add your Vercel URL after deploy)_

## Project structure

| File | Purpose |
|------|---------|
| `index.html` | Architecture reference (served at site root) |
| `vercel.json` | Vercel static hosting config |

## 1. Push to GitHub

From this folder:

```bash
cd ~/Desktop/koi-cx-agent-architecture

# One-time: log in to GitHub (opens browser)
gh auth login

# Create repo and push (public; change to --private if needed)
gh repo create koi-cx-agent-architecture --public --source=. --remote=origin --push
```

**Without GitHub CLI:** create an empty repo at [github.com/new](https://github.com/new) named `koi-cx-agent-architecture`, then:

```bash
git remote add origin https://github.com/YOUR_USERNAME/koi-cx-agent-architecture.git
git push -u origin main
```

## 2. Deploy on Vercel

1. Go to [vercel.com/new](https://vercel.com/new)
2. Sign in with **GitHub**
3. **Import** the `koi-cx-agent-architecture` repository
4. Leave defaults (Framework: Other, no build command)
5. Click **Deploy**

Vercel will serve `index.html` at your production URL (e.g. `https://koi-cx-agent-architecture.vercel.app`).

## Local preview

```bash
python3 -m http.server 8080
# Open http://localhost:8080
```
