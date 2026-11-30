# Heather's Kitchen

A private, single-file recipe and dinner-planning app for Heather and Troy. It finds real, well-reviewed dinner recipes from the web, builds grocery lists, plans the week, and saves favorites — all from one `index.html` file hosted on GitHub Pages.

- **Live app:** https://troykeur-creator.github.io
- **Who it's for:** just the two of us — no accounts, no server, no sign-up.
- **What it costs to run:** a few cents per recipe search (your own Anthropic API key).

---

## What it is (and how it works)

Everything lives in one file: `index.html`. It's a React app that runs entirely in the browser — there's no backend to maintain. It talks directly to the Anthropic API to search the web for genuinely top-rated recipes, then formats them into clean recipe cards.

| Area | How it works |
|---|---|
| **Framework** | React 18 via in-browser Babel (no build step) |
| **Recipe search** | Anthropic API with server-side web search, called directly from the browser |
| **Your data** | Saved in the browser's `localStorage` — per device, never uploaded anywhere |
| **Photos** | Drawn illustrations by default; imported recipes use the photo you snap |
| **Hosting** | GitHub Pages (static) |

Because it's one static file, there's nothing to deploy beyond committing the file. There's also no database — favorites, preferences, and your meal plan are stored on each device separately.

---

## First-time setup (one time)

1. Create a GitHub repo and commit this `index.html` as the repository's main file.
2. In the repo, go to **Settings → Pages** and enable GitHub Pages from the main branch.
3. Open the published URL, tap the **gear icon (Tune)**, and paste your Anthropic API key (it starts with `sk-ant-`).
4. That's it. The key is stored only in your browser.

> **Security — important:** This page is **public**. Anyone can view its source. Never paste a real API key into `index.html` itself — the `ANTHROPIC_API_KEY` constant is intentionally left empty and must stay that way. The key belongs in the Tune panel only, where it stays on your device. Use a key you can cap and rotate from the Anthropic console.

---

## Configuration (Tune panel)

Everything is adjustable in-app via the gear icon. No code edits needed for normal use.

**Account**
- **Anthropic API key (required)** — your `sk-ant-…` key, stored on-device.
- **Recipe model** — the Anthropic model name used for searches. If Anthropic ever retires a model and you see a 404, enter a current model name here and save. (There's a link to Anthropic's model list right in the panel.)

**Taste & kitchen**
- Go-to veggies, sites to search, minimum star rating, how you cook (methods), max prep time, max total cook time, spice level, beef doneness, cuisines you love, occasion, servings, avoid/dislikes, and free-text notes for the chef.

**Sharing & connections**
- Heather's phone/email and a second person's contact for sharing plans.
- **AnyList bridge URL (optional)** — one-tap push of the grocery list into a shared AnyList, if you deploy the small Node bridge.
- **Image proxy URL (optional)** and **Pexels API key (optional)** — for real source photos instead of illustrations.

---

## Updating the app

To ship a new version of `index.html`:

1. On the repo, open `index.html` and click the pencil (**Edit**).
2. Select all, paste in the new file, and **Commit**.
3. GitHub Pages redeploys automatically in a minute or two.

Your saved key, favorites, and preferences are untouched by an update — they live in the browser, not in the file.

---

## Recent changes

**2026-11-29**
- **Search can no longer hang.** Every call to the Anthropic API now runs through a `fetchWithTimeout` helper that aborts a stalled request instead of spinning forever (recipe search 75s per turn with a 150s overall budget; grocery list and photo import 60s each). A timeout shows a friendly "that took too long — tap Refresh" message.
- **Closed an API-key leak risk.** The `ANTHROPIC_API_KEY` source constant is now empty, and the old "you can hard-code a key here" note was replaced with a security warning, since the page is publicly hosted. Keys go in Tune only.

**Earlier**
- Simplified settings to only the cuts and veggies we actually use; removed the spice inventory (we keep a full spice rack).
- Meal planner reduced to dinners only.
- Added staged progress UI during recipe search (progress bar + elapsed clock).
- Main page redesigned with seasonal/holiday theming; accent colors follow the season.
- Made the recipe model configurable and future-proof against model retirement.
- Removed the daily affirmation; added a quiet "meals cooked" footer.

---

## Notes for future edits

- The file is ~3,700 lines; it's validated with a TypeScript transpile check plus scans for duplicate declarations, undefined components, and unused imports before each release.
- The `esc()` helper escapes all recipe text before it's injected into recipe-card HTML, so recipe content can't inject markup.
- Config is shared with leaf components via mutable globals (`MODEL_CFG`, `IMG_CFG`, `THEME`) set on each render, which avoids prop-drilling.
