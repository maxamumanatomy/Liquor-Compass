# Liquor Compass

A phone web app with a compass that points to the nearest liquor store and shows how far away it is: in miles, switching to feet under 1,000 ft.

## How it works

- **Location only while open.** It asks for your location when you tap Start. It stops tracking when you switch apps, lock the phone or close the tab. Web apps can't track you in the background.
- **Compass.** It uses your phone's compass (on iPhone, you'll also get a motion and orientation prompt). Without a compass, the top of the dial is north.
- **Stores.** Liquor stores (`shop=alcohol` / `shop=wine`) come from OpenStreetMap through the free Overpass API. It searches about 2 miles out first, then up to about 30 miles. It searches again after you've moved about half a mile.
- Tap any store in the "Nearby" list to point at it instead. Tap **Directions** to open turn-by-turn directions in Apple Maps or Google Maps.

## Run it on GitHub Pages

1. Repo → **Settings → Pages**
2. Source: **Deploy from a branch** → `main` / `(root)` → Save
3. Open `https://<username>.github.io/<repo>/` on your phone, then use **Add to Home Screen** to get an app icon.

Location needs HTTPS, which GitHub Pages provides.

## Limitations

- Store data is only as complete as OpenStreetMap, so a store that's missing from the map won't show up.
- The compass can be thrown off by metal or magnets nearby. If the arrow drifts, move the phone in a figure-8.
