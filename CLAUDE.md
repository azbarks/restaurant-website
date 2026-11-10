# Restaurant Notes Website — Claude Context

Static marketing / support site for the Restaurant Notes iOS app (source: `../Restaurant-Notes`).
Same structure as the BookIt site (`../bookit_website`) — plain HTML + one shared `style.css`,
no build step, no JavaScript. Intended for GitHub Pages; the URL depends on the repo name
(folder is `restaurant-website` → https://azbarks.github.io/restaurant-website). Not published yet.

## Pages
- `index.html` — hero (phone mockup of the Restaurants tab), trust bar, feature grid, how-it-works, iCloud band
- `help.html` — full guide with a sidebar of sections; keep in sync with the app's behavior
- `privacy.html` — App Store privacy-policy URL
- `support.html` — App Store support URL (email azbarks@gmail.com)
- `style.css` — tokens + nav/footer/buttons. Colors from the app icon: deep teal `#014042`
  (nav, icon background), cream `#FCF0DC`, bookmark orange `#E4693F` (darkened to `#C2502A`
  for readable links/buttons). Bitter (headings) + Source Sans 3. Light + dark. Token names
  (`--ember`, `--flame`) kept from the GrillIt/BookIt stylesheet so page styles copy across.
- `images/` — `icon.png` (256), `favicon.png` (64), `apple-touch-icon.png` (180), resized from
  `../Restaurant-Notes/restaurant_icon.png`

## At release (TODO)
- `index.html` `#download`: swap the "Coming soon" badge for the real App Store button
  (commented template is right there) and change the hero tag.
- Add a "Visit Website" / "Help" link in the app's Settings tab once the site is live.

## Keep accurate
- **iPhone only, iOS 17.6 or later** (app deployment target, build 12+). The trust bar on
  `index.html` says so — change it if the target moves.
- **Privacy page must match the app.** No servers, no analytics. Permissions: camera (dish photos),
  location when in use (distances, nearest sort, "near me" search — on-device only). Library photos
  via PhotosPicker (no permission). Network: Apple Maps search (MapKit `MKLocalSearch`) and
  Directions handing off to Apple or Google Maps. If the app adds a network call or permission,
  update `privacy.html` and the App Store privacy labels.
- Help describes: the five tabs (Restaurants / Want to Go / Dishes / Map / Settings), 1–10 ratings
  and badge colors (1–4 red, 5–6 orange, 7–8 green, 9–10 deep green), order again, filters that stack
  + Clear Filters, Restaurants sorts (Recently Visited / Best Rated / Name / Nearest), Want to Go moving
  itself on the first visit, repeat dishes (×N, Had It Again, "Had here before" chips, hide from the
  Dishes tab, swipe between dishes), visits and undated past favorites, search rules + synonyms,
  Areas → Regions → Cities and a Home per area, Directions choice, JSON backup
  (`yyyy-MM-dd_HHmm_RestaurantNotes_Backup.json`, photos included, merge-only import).
