# Clyde Kebab & Grill — website concepts

Three self-contained website concepts for **Clyde Kebab & Grill** (Clyde, VIC 3978, south-east Melbourne). The restaurant is **takeaway & delivery only** (no dine-in); all copy and CTAs reflect that.
Each folder is a complete static site: plain HTML / CSS / JS, no build step, no dependencies.

| Folder | Concept | Feel | Stand-out interactions |
|---|---|---|---|
| `01-street-bold/` | **Street Bold** | Bright cream + flame orange + charcoal. Chunky poster type, sticker badges, polaroid gallery. Fun, casual, takeaway energy. | Tabbed menu with stagger-in cards, spinning sticker, count-up stats, deals grid, floating call button |
| `02-fresh-modern/` | **Fresh Modern** | Light, airy, rounded. Sage green + terracotta. Clean, order-focused, "fresh food" positioning. | Full menu with sticky category rail + scrollspy + **live search**, **"Build your box"** price calculator, bento "why us" grid, swipeable reviews, mobile sticky order bar |
| `03-ember-reactive/` | **Ember Reactive** | Midnight navy + ember gradient. Cinematic, premium, motion-heavy. | **Mouse-reactive ember particle canvas**, custom cursor + magnetic buttons, letter-by-letter hero reveal, **scroll-pinned "how we cook" story**, scroll-velocity text band, **3D tilt cards** with shine, **horizontal scroll gallery**, **click-to-add order tray** with bouncing total, scroll progress bar |

All three are fully responsive and respect `prefers-reduced-motion`.

**`01-street-bold-final/` is the version the client chose.** It's a copy of `01-street-bold/` with the real content from site 02: the real menu (items 1–49 plus meal deals, from the November 2026 menu) with dish photos, the in-store menu boards (tap to enlarge), real deals, the real phone number and address, the "100% Halal" messaging, a grand opening promo that switches itself off after Sunday 22 Nov 2026, and two-column layouts on phones. Like `02-fresh-modern/`, the folder holds only website files so it can be uploaded over SFTP as is. `01-street-bold/` stays as the original concept.

## Deploy to Netlify (drag & drop)

1. Go to <https://app.netlify.com/drop>
2. Drag **one folder** (e.g. `03-ember-reactive`) onto the page.
3. Done, Netlify gives you a live URL in a few seconds.

Each folder has `index.html` at its root, which is all Netlify Drop needs.

## Deploy to Cloudflare (Workers static assets)

Folders 01 and 03 have a `wrangler.jsonc` (Worker name + custom domain). `02-fresh-modern/` keeps its config in `deploy/02-fresh-modern/wrangler.jsonc` so the site folder holds only website files (it's uploaded to the client's host over SFTP). With `wrangler` logged in:

```bash
cd 03-ember-reactive && npx wrangler deploy
cd deploy/02-fresh-modern && npx wrangler deploy
```

| Folder | Worker | Live URL |
|---|---|---|
| `01-street-bold/` | `res01-clyde-kebab` | https://res01.corvale.com.au |
| `02-fresh-modern/` | `res02-clyde-kebab` | https://res02.corvale.com.au |
| `03-ember-reactive/` | `res03-clyde-kebab` | https://res03.corvale.com.au |

In 01 and 03, `.assetsignore` keeps `wrangler.jsonc` and Netlify state out of the published files.

## Editing content

- **Menu:** every site reads from `menu-data.js` in its folder. Change names, prices, descriptions and tags there; the page re-renders automatically. Tags: `v` vegetarian, `gf` gluten free, `hot` spicy, `fav` popular.
- **Address, phone, hours:** search `index.html` for `Berwick-Cranbourne`, the phone number (`5917 0677` in `01-street-bold-final` and site 02, placeholder `5990 0000` elsewhere) and the hours table.
- **"Opening soon" banner** (site 02): delete the `soon-banner` div in `index.html`, the marked `.soon-banner` block in `styles.css`, and set `--banner: 0px`.
- **Grand opening promo** (`01-street-bold-final`): 20% to 50% off on Sunday 22 Nov 2026, 11:00am till close. It shows as a scrolling banner at the top, an offer pill in the hero, a floating badge and a pop-up (once per visit, reopened from the banner or badge). Everything marked `data-promo` hides itself at the `end` time in `window.PROMO` (in the `<head>` of `index.html`, Melbourne time), so nothing needs removing by hand. Preview the phases with `?promo=soon`, `?promo=live` or `?promo=over` on the URL.
- **Holiday closure notice** (`01-street-bold-final`): a top bar and a note above the hours table, for 28 Dec 2026 to 3 Jan 2027. Both hide themselves at the `end` time in `window.CLOSURE` (in the `<head>` of `index.html`, Melbourne time). To reuse it, change `end` and the two `data-closure` texts. Preview with `?closure=on` or `?closure=off`. The matching social images and captions are in `socials/new-year-2026/`.
- **Photos:** sites 01 and 03 hot-link placeholder photos from Unsplash. Replace the `<img src="...">` URLs with the restaurant's own photos (drop them in an `images/` folder inside the site folder and reference them relatively). `01-street-bold-final` and site 02 already use the restaurant's own photos from their `images/` folders.

## Placeholder content to confirm with the client

- `01-street-bold-final` and site 02 have the real address (Shop 9, 280 Berwick-Cranbourne Road, Clyde VIC 3978) and phone number ((03) 5917 0677); their opening hours are still placeholders. Sites 01 and 03 use placeholder address, phone and hours.
- Menu items and prices are a realistic starting point, not the real menu, **except in `01-street-bold-final/` and `02-fresh-modern/`**, which use the real menu transcribed from the client's menu boards. `01-street-bold-final/` has the November 2026 menu (items 1–49 plus meal deals) from `docs and materials/Clyde Menu Nov 2026.pdf`; `02-fresh-modern/` still has the older menu (items 1–45) from `docs and materials/menu-page-*.jpg`. In `01-street-bold-final/` every photo (`images/dishes/`, `images/photos/`, `images/og-menu.jpg`) is cut from the November 2026 boards, which are in `images/boards/`; nothing from the outdated window posters or old boards is used. Site 02's photos are cut from the old boards and the window artwork.
- Reviews: sites 01 and 03 use placeholder reviews. `01-street-bold-final` and site 02 have no reviews, just a "Leave a review on Google" button linking to the restaurant's Google Business Profile.
- The "Halal" badge (site 1) is a placeholder, confirm before going live. `01-street-bold-final` and site 02 state "100% Halal" (hero badge, green band under the hero, menu note, footer) as confirmed by the owner.
- Social links point to `#`.
- Delivery partner buttons (Uber Eats / DoorDash / Menulog) point to `#`, replace with the restaurant's real store links, or remove the ones they don't use.

## Local preview

Any static server works, e.g.

```bash
python3 -m http.server 8765
```

then open `http://localhost:8765/01-street-bold/` (or `02-…`, `03-…`).
