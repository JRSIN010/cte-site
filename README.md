# Conspiracy Theories Explained — website

Start with **GO-LIVE-GUIDE.html** (open it in your browser).

- `content/` your words and settings (the only folder you need to edit). Home page words, menu and button labels are in `content/home.json` and `content/other-pages.json`
- `content/clips.json` your TikTok and Instagram clips for the Videos page. Paste a clip's link and a short title; newest at the top
- `content/bonuses.json` the reader bonus pages (/bonus/<book>/), one per book, each tied to its own Kit form
- `content/toolkit.json` the Researcher's Toolkit page (/researchers-toolkit/, in the menu), tied to its Kit form
- `content/_redirects` old links that now point to new pages (Cloudflare reads this)
- `content/_archive/` kept files the site no longer builds pages from
- `images/` book covers and the share image
- `downloads/` the free PDFs (the Researcher's Toolkit)
- `dist/` the finished website — this is what goes online
- `preview/` a one-file copy for looking at the site offline
- `build.js` rebuilds `dist/` from `content/`. Run: `node build.js`

Host settings: build command `node build.js`, output folder `dist`.
