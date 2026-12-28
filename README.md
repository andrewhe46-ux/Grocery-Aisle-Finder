# Aisle Finder

A single, zero-install web page that takes your grocery list and sorts it into the
**order you'll walk your Wegmans** — using the store's own map — then gives you
copy-ready text to paste into **Apple Notes**.

Also supports **Tops** and **Target** in Orchard Park, using aisles you save yourself
(see below).

No accounts, no server, no installs — it's one HTML file (`index.html`).

## How to use it (computer)

1. **Double-click `index.html`** to open it in your browser (Chrome, Edge,
   Firefox, or Safari all work).
2. **Pick your store** — search by city, store name, or ZIP (e.g. `Pittsford`, `Fairfax`,
   `14618`) and click it. It's remembered for next time.
3. **Paste your grocery list**, one item per line, and click **Look up aisles**.
4. Items appear **grouped and sorted in walking order** — the sequence you'd
   naturally walk your store (entrance → produce → the perimeter departments →
   the numbered aisles → registers), taken from that store's own map. Perishables
   show their department (Produce, Dairy, Bakery, Meat, etc.) instead of a
   numbered aisle. Prefer plain numeric order? Flip the **Walking route / Aisle
   number** toggle above the results.
5. Click **Copy to clipboard**, then paste into a new note in Apple Notes.
   - **Checklist** format = one item per line in aisle order — in Notes, select all and
     tap the checklist button to turn each line into a checkbox to tick off as you shop.
   - **Grouped** format = aisle headings with items listed under each.

## Tops and Target (Orchard Park)

These two don't have a live lookup. You save each item's aisle once and it's remembered:

1. Pick **Tops Southwestern Blvd** or **Target Orchard Park** and look up your list.
2. For anything under **Aisle not saved yet**, tap **Find ↗** to open that item on the
   store's own site. At Tops, choose **In-Store** and the 3201 Southwestern Blvd store the first time;
   at Target, make sure Orchard Park is the selected store.
3. Tap **Set aisle** and type what it shows (`4` at Tops, `G21` at Target, or `Produce`).

Lists sort by aisle number, since there's no walking-route map for these stores.
**Reset saved aisles** erases what you've entered for that store. Saved aisles stay on the
device and browser where you entered them.

Why not automatic? Both sites' terms prohibit automated collection (checked 2026-12-21), so
the page only links to them and never fetches from them.

## Use on your iPhone (Home Screen app)

iPhones can't run a local `.html` file directly (Safari only shows a static preview), so put
the file on a **free static host** once, then add it to your Home Screen — it then behaves
like a real app. Nothing runs constantly; it's just a web page.

The file contains only Wegmans' already-public search key (no passwords or personal data), so
hosting it exposes nothing sensitive.

**One-time setup (on your computer):**

*Option A — GitHub Pages (free, permanent):*
1. Create a free account at <https://github.com> → **New repository** (e.g. `aisle-finder`),
   make it Public.
2. **Add file → Upload files** → drag in `index.html` → **Commit**.
3. **Settings → Pages** → under "Branch" pick `main` / `/ (root)` → **Save**.
4. After a minute your app is live at `https://<your-username>.github.io/aisle-finder/`.

*Option B — Netlify Drop (free, no command line):*
1. Go to <https://app.netlify.com/drop> and drag your project folder onto the page.
2. It returns a URL like `https://<random-name>.netlify.app/`. Sign up (free) to keep it.

**On your iPhone:**
1. Open the URL in **Safari**.
2. Tap the **Share** button → **Add to Home Screen**.
3. Launch it from the new icon — it opens full-screen. Pick your store once (it's remembered),
   build your list, **Copy to clipboard**, then paste into Apple Notes.

## Out-of-stock warnings (Wegmans only)

If Wegmans flags a product at your store, its row shows **May not be available**, usually with
a similar product that is available. Tap **Use this** to switch to it. The warning and the
suggestion are included in the text you copy to Apple Notes.

- It's the same flag wegmans.com shows (compared for five West Seneca items on 2026-12-28).
  In the data, the store is in a product's `soldAtStores` but not its `availableStores`.
- It's re-read on every lookup, even for saved items. If that check fails, the status line says so.
- It isn't a shelf count, so an item with no warning can still be sold out.
- Tops and Target have no automatic check; use **Find ↗** to look on their sites.

## Fixing a wrong match

Searches use Wegmans' own product search, so a generic word can occasionally match an
oddly specific product (e.g. "eggs" matching a hard-boiled egg topper, or "chocolate chips"
matching cookies because the baking bag is actually called "chocolate **morsels**"). Three
ways to fix it, and your fix is **saved per store**:

- **Match dropdown** on each row — pick the right product from the (up to 20) alternatives;
  each option shows its aisle, and the aisle updates automatically when you pick.
- **Search…** button — re-search Wegmans for that item using a different name (e.g. type
  "chocolate morsels" or "creamy peanut butter"), then pick from the fresh results. Useful
  when the product you want is named differently from what you typed.
- **Set aisle** button — type the aisle (e.g. `11A`) or a department (e.g. `Produce`) by hand.

**Reset saved aisles** re-looks-up everything fresh for the current store.

## How it works (and maintenance)

The page calls Wegmans' live product search (Algolia) directly from your browser and reads
the per-store `planogram` data, which contains the aisle/side/section/shelf for each product
at each store. Everything (the 114-store directory and the search keys) is baked into the
single HTML file.

**Walking-route order** comes from Wegmans' store API (`https://www.wegmans.com/api/stores`),
which publishes an `aislePositionMapping` for every store: a mapping from each aisle or
department label to its position along that store's walking route. It's genuinely per-store
(107 distinct layouts across the 114 stores), and its labels match the planogram's aisle
labels exactly. The page fetches it when you pick a store, caches it in `localStorage`, and
refreshes it weekly (or when you hit **Reset saved aisles**). If the fetch ever fails, the
list quietly falls back to aisle-number order.

Because this rides on Wegmans' own public website data rather than an official API, two
things could change over time:

- **Search stops returning results.** Wegmans may rotate the public search key. Open the
  `<script>` block near the top of `index.html` and update the `ALGOLIA` object
  (`appId` / `apiKey` / `index`). The current values are taken from `wegmans.com`'s own
  in-browser search.
- **A new store opens / numbers change.** The store list is the `STORES` array in the same
  file; it comes from `https://www.wegmans.com/api/stores`.

Your store choice and saved aisle corrections live in your browser's `localStorage`, so they
persist between visits on the same browser.

## Optional: run it via a local server

You can also serve it locally (e.g. for the in-app preview) with Python:

```
python -m http.server 8765
```

then open <http://localhost:8765/>. This is optional — double-clicking the file works the
same way.
