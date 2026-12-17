# 🪆 Русский Путь — Russian Path

A single-file, offline-first, gamified app for learning **Russian from zero** —
the **33-letter alphabet**, **numbers** and **401 curated words** (A1 → B1),
built around a 20-station journey map.

## What's inside

| File | Purpose |
|------|---------|
| `index.html` | The whole app (UI + data + game engine). ~110 KB, self-contained. |
| `manifest.json` | PWA manifest → "Add to Home Screen" / installable. |
| `sw.js` | Service worker → caches everything for **full offline use**. |
| `icon.svg` | App icon (matryoshka). |

No build step, no dependencies, no backend. It runs from any static host — or
straight off the filesystem.

## Features

- **🗺️ Station journey** — 20 stations on a folk-art route map: 3 alphabet
  parts → 2 number parts → 15 word themes. Clear a station (7/10) to unlock
  the next.
- **Алфавит** — all 33 letters with name, sound hint, transliteration and an
  example word; a tappable letter grid + 3 drill stations.
- **Числа** — 0–1000 with a tap-to-learn number line, random picker and
  🎲 pronunciation; `numToRu()` spells compounds (42 → сорок два).
- **401 words** — greetings, family, colours, animals, food, home, body,
  clothes, time, verbs, adjectives, adverbs, city, travel and little words —
  each with transcription, part of speech, level and an example sentence.
- **Mini-games** — station quizzes (multiple choice + 🔊 listening),
  **Cyrillic spell pad**, **🧩 Match** and **🃏 Flashcards**.
- **HUD** — level, XP bar, hearts, 🔥 streak, 🎯 daily goal (10 answers → +15 XP)
- **🏅 10 badges** — first step, alphabet, counter, 10/50/100 words,
  7-day streak, perfect round, daily goal, speller.
- **🪆 Me tab** — stats, progress by CEFR level, badge case, recent words,
  reset.

Everything (XP, hearts, streak, badges, progress) persists in `localStorage`.

---

# 🚀 Deploy in 3 steps

## 1. Put it on GitHub

1. Create a new **empty** repository (e.g. `russian-path`) — do **not** add a README.
2. On your computer:
   ```bash
   unzip ru-netlify.zip -d russian-path
   cd russian-path
   git init
   git add .
   git commit -m "Русский Путь — offline Russian app"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/russian-path.git
   git push -u origin main
   ```

## 2. Deploy on Netlify

**Option A — drag & drop (fastest)**
1. Go to <https://app.netlify.com/drop>
2. Drag the unzipped `russian-path` folder onto the page.
3. Done — you get a live URL.

**Option B — Git integration**
1. In Netlify: **Add new site → Import an existing project → GitHub**
2. Pick your `russian-path` repo.
3. Build command: *(leave empty)* · Publish directory: `/` (root)
4. **Deploy**.

## 3. Install it on a tablet (works offline)

1. Open the site once while online.
2. Install:
   - *Android / Chrome*: menu **⋮ → Add to Home screen → Install**
   - *iPad / Safari*: Share **⬆ → Add to Home Screen**
3. Done. From now on it opens like a native app and **works with no internet
   at all** — the service worker has cached `index.html`, the manifest and the icon.

### Verify offline
Turn on Airplane Mode → tap the app icon → it should still load and play.

### Clearing the cache after an update
If you push a new version, the app updates on the next **online** visit.
If you ever see a stale version: DevTools → Application → Service Workers →
**Unregister**, or just hard-refresh once while online.

---

## Local rebuild (optional, for development)

```bash
python3 build.py        # reassembles index.html from parts/
cd test && node smoke.js   # 60 assertions
```

Source lives in `parts/` (`p1_head` … `p5_boot`), with the 1963
*Learner's Russian-English Dictionary* PDF extraction pipeline in
`extract.py` / `study.py` (`raw_entries.json` = 5,934 reference entries).

## Notes

- Progress never leaves your device: all state is in `localStorage`.
- All data is embedded directly in `index.html`, so there is no fetch on
  startup — which is why offline works perfectly.
- Content is **curated and verified**: the source dictionary is a 1963 scan
  whose Cyrillic OCR is unreliable, so the teaching list was hand-checked
  word by word (the raw extraction is kept only as a reference).
