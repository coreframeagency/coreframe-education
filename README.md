# COREFRAME Education Systems — sales page

One page, two proposals (tabs at the top):
- **IELTS / General English**: the exam platform. Problems → fixes, live screens, real results, batch report, packages.
- **Cambridge & Edexcel**: Markly. A working lesson (5 tabs), visual learning demo, question types, pilot.

No build step. It's plain HTML.

## Files
| File | What it is |
|---|---|
| `index.html` | the whole page (styles + script inside) |
| `img/` | class photos, live screenshots, official results (names hidden) |
| `brand/` | COREFRAME logos (white + dark) and a 512px app icon |
| `favicon.ico`, `favicon-32.png`, `apple-touch-icon.png` | browser tab + phone home-screen icons |
| `og-image.png` | the 1200×630 preview card shown when the link is shared |

## Put it live on GitHub Pages
1. Create a new repo and upload everything in this folder (keep the folder structure).
2. Repo → **Settings → Pages** → Source: **Deploy from a branch** → `main` / `root` → Save.
3. Wait about a minute. Your link is `https://<your-username>.github.io/<repo-name>/`.
4. Open `index.html`, find `SITE_URL` (it appears 3 times) and replace it with that link (no slash at the end). Commit.
   This makes the preview image show up on WhatsApp/Facebook.

Links that open a tab directly: `.../#ielts` and `.../#markly`.

## Change things
- **Phone number:** search `072 154 2069`.
- **Prices:** in the `const P=[...]` list near the bottom of `index.html`. They're blurred until someone taps "Show prices", but anyone can see them in the page source.
- **Batch results:** the `const B=[...]` list.
