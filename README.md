# tithitoday.rishinkalra.com

Website for **Tithi Today: Hindu Calendar** (iPhone; Android in testing). Served by GitHub Pages from `docs/`.
Plain HTML and CSS, no build step, no analytics, cookies or tracking.

- `docs/index.html` is the home page. The Moon in the hero is picked in the browser from the mean lunar month,
  using the app's own 30 NASA Moon pictures (`docs/img/moon/`, one per tithi).
- Screenshots in `docs/img/` come from the app's 1.2 captures (`paanchang/design/appstore/raw-1.2/en/`).
- Help and Privacy link to the pages the App Store listing already uses
  (`rishinkalra.github.io/windowside-content/tithitoday/`), so there is one copy of each.
- Colours follow the app's Sky palette (`paanchang/lib/ui/sky.dart`). Anek is served from `docs/fonts/` as a
  Latin-only subset; the language names fall back to the system font.

When Tithi Today is live on Google Play, replace "Android is in testing" in the hero and add a Google Play button next
to the App Store one.
