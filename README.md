# ⚽ SportZone — Live Sports Streaming

A professional live sports streaming site powered by Bingstream playlist.

## 📁 Files

```
sportzone/
├── index.html          ← Main website
├── playlist.json       ← Auto-updated channel data
├── _headers            ← Cloudflare Pages headers
└── .github/
    └── workflows/
        └── update-playlist.yml  ← Auto-update every 2 hours
```

---

## 🚀 Deploy on Cloudflare Pages (Step by Step)

### Step 1 — GitHub Repository বানাও

1. [github.com](https://github.com) এ লগইন করো
2. **New Repository** ক্লিক করো
3. নাম দাও: `sportzone` (বা যা চাও)
4. **Public** রাখো
5. **Create repository** ক্লিক করো

### Step 2 — Files Upload করো

GitHub repository তে গিয়ে:
- `index.html` upload করো
- `playlist.json` upload করো
- `_headers` upload করো
- `.github/workflows/update-playlist.yml` — এটার জন্য:
  - Repository তে **Actions** tab এ যাও
  - অথবা manually `.github/workflows/` folder বানিয়ে file upload করো

### Step 3 — Cloudflare Pages Connect করো

1. [pages.cloudflare.com](https://pages.cloudflare.com) এ যাও
2. **Create a project** → **Connect to Git**
3. GitHub account connect করো
4. তোমার `sportzone` repository select করো
5. Settings:
   - **Framework preset:** `None`
   - **Build command:** _(খালি রাখো)_
   - **Build output directory:** `/` (বা খালি)
6. **Save and Deploy** ক্লিক করো

### Step 4 — Auto-Update Setup (GitHub Actions)

GitHub repository তে:
1. **Settings** → **Actions** → **General**
2. **Workflow permissions** → **Read and write permissions** enable করো
3. **Save**

এখন প্রতি ২ ঘণ্টায় playlist.json auto-update হবে এবং Cloudflare Pages auto-redeploy করবে।

---

## ✅ Done!

তোমার সাইট live হবে:
`https://sportzone.pages.dev` (বা তোমার chosen নাম)

Custom domain যোগ করতে চাইলে Cloudflare Pages → Custom domains এ যাও।

---

## 📡 Credit

Playlist data: [@srhady](https://github.com/srhady/bingstream)
For personal & educational use only.
