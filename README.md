# Epic Market & Grill — website

Single-page, mobile-first site for Epic Market & Grill (25350 Pleasant Valley Rd STE 100, Chantilly, VA 20152).

## Run it
No build step. Open `index.html` in a browser, or deploy the folder as a static site (Vercel, Netlify, GitHub Pages).

## Edit content
Everything editable lives in the `<script>` at the bottom of `index.html`:
- `CONFIG` — phone, hours, `ORDER_URL`, `UBER_EATS_URL`, `GOOGLE_REVIEWS_URL`, map embed
- `M` — menu items (only real prices; leave `p` out if unknown)
- `STORIES` / `QUOTES` — reviews (only the reviewer's exact words go in quotation marks)
- `ES` — Spanish UI strings

## Photos
Drop dish photos in `images/` (e.g. `images/burrito.jpg`) — slot names match each menu item's `id`.

## To confirm before launch
- Hours (Mon–Fri 7–5, Sat 7–4 currently set)
- Online ordering link (old epicmarketandgrill.com store belongs to the previous owners)
- Catering form endpoint (e.g. Formspree)
