# VibesHackClub
# Pulse

**The planet, right now.** Pulse is a live dashboard of Earth that needs no setup and no input. Open it and you get an animated 3D globe showing:

- earthquakes from the last 24 hours
- where the International Space Station is right now
- the day/night line moving across the planet
- the weather where you are

It's a single HTML file with no build step, no API keys and no backend.

---

## Features

**Live globe**
- A 3D Earth with land drawn as glowing dots, plus an atmosphere and a starfield
- Free 360° rotation: drag in any direction, including over the poles, and the globe keeps a little momentum when you let go
- Scroll or pinch to zoom
- After a few seconds without input, the globe starts slowly spinning on its own
- An opening camera swoop when the page loads

**Earthquakes (USGS)**
- Every M2.5+ quake from the last 24 hours, shown as pulsing rings colored by magnitude
- A count, the largest event, and a chart of how many quakes fall in each magnitude range
- A "Most recent" list. Select a quake to fly the globe to it.
- Each quake's card shows its depth, time, an estimate of the energy released (as tons of TNT), and a link to the USGS event page

**International Space Station**
- Its live position, worked out in the browser from orbital data
- Its orbit path, with the past part fading out and the upcoming part ahead of it
- A dashed circle on the ground marking where the ISS is above the horizon
- Speed, altitude, latitude/longitude, whether it's in sunlight or Earth's shadow, and its orbit number

**Day and night**
- A glowing line between day and night (the terminator) that moves in real time
- The point where the sun is directly overhead, and the sun's declination (how far north or south of the equator it is)

**Your local weather**
- Finds your approximate location automatically, with no permission prompt
- Shows temperature, feels-like temperature, conditions, high/low, humidity, wind, and sunrise/sunset times
- Uses °F for US visitors and °C everywhere else, and you can switch with one click
- Puts a "YOU" marker on the globe

**Search any place**
- Type an address, landmark, city, country or coordinates (for example `48.86, 2.35`)
- Pulse drops a glowing pin, flies to it, and opens a card showing:
  - local time, and whether it's day, twilight or night there
  - live weather, wind, UV index, elevation, and sunrise/sunset times
  - daylight hours, plus population when that's known
  - the nearest recent earthquake, how far the ISS is, and how far the place is from you
  - where you'd come out if you dug straight through the Earth
  - links to Wikipedia and OpenStreetMap

---

## Running it

Pulse is one file: `index.html`.

**Locally:** double-click `index.html` to open it in Chrome, Edge, Firefox or Safari. That's it.

**Online:** any static host works. For example:

| Host | How |
|---|---|
| **Netlify Drop** | Drag the folder onto [app.netlify.com/drop](https://app.netlify.com/drop) |
| **GitHub Pages** | Push `index.html` to a repo, then go to Settings → Pages → deploy from the `main` branch |
| **Vercel** | `npx vercel` in the project folder |

You need a browser with **WebGL**, which every modern desktop and phone browser has. If the globe doesn't appear, turn on hardware acceleration in your browser settings.

---

## Controls

| Action | Desktop | Phone |
|---|---|---|
| Rotate the globe | Click and drag | Drag with one finger |
| Zoom | Scroll wheel | Pinch |
| See details | Click a quake, the ISS, your marker or a search pin | Tap it |
| Close a card | `Esc` or ✕ | ✕ |
| Search | Type, then `Enter` or pick a result (↑ ↓ to move through results) | Type and tap a result |

---

## Data sources

All of these are free and need no API key.

| Data | Source | Refreshes |
|---|---|---|
| Earthquakes | [USGS Earthquake Hazards Program](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php), feed of M2.5+ quakes from the past day | Every 2 minutes |
| ISS orbital data | [TLE API](https://tle.ivanstanojevic.me/) (NORAD ID 25544) | On load |
| ISS position | Calculated in the browser with the SGP4 orbit model ([satellite.js](https://github.com/shashwatak/satellite-js)) | Every frame |
| Your location | [ipapi.co](https://ipapi.co), with [GeoJS](https://www.geojs.io) and [ipwho.is](https://ipwho.is) as backups | On load |
| Weather | [Open-Meteo](https://open-meteo.com) | Every 10 minutes |
| Address search | [Nominatim / OpenStreetMap](https://nominatim.org) | As you type (with a short delay) |
| Sun position | Calculated in the browser from standard solar formulas | Every second |
| Country shapes | [world-atlas](https://github.com/topojson/world-atlas), built into the file | — |

### If a feed can't be reached

Pulse keeps working when a data source is down or blocked:

- **Earthquakes:** falls back to a stored snapshot, and the panel says it's a snapshot.
- **ISS:** uses orbital data built into the file. Those positions stay accurate for about two weeks.
- **Weather:** shows a short note explaining it's unavailable.
- **Search:** still finds countries and coordinates without a connection.

The chips in the top bar show each feed's status:

- 🟢 live
- 🔵 calculated
- 🟡 snapshot
- ⚪ offline

---

## Built with

- [three.js](https://threejs.org) r147: 3D rendering, with custom shaders for the earth, the day/night line and the atmosphere
- `TrackballControls`: free 360° rotation
- [satellite.js](https://github.com/shashwatak/satellite-js) 5.0.0: ISS orbit calculations
- [topojson-client](https://github.com/topojson/topojson-client) 3.1.0: decoding the country shapes
- Fonts: [Michroma](https://fonts.google.com/specimen/Michroma), [IBM Plex Sans](https://fonts.google.com/specimen/IBM+Plex+Sans) and [IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono)

The libraries load from the jsDelivr CDN, and everything else is in `index.html`.

---

## Customizing

Everything is in `index.html`. Some easy changes:

| To change | Look for |
|---|---|
| Colors | The CSS variables in `:root` at the top (`--signal`, `--dawn`, `--q1`–`--q4`) |
| Quake magnitude cutoff | `2.5_day.geojson` in `loadQuakes()`. Swap it for `4.5_day`, `significant_day` or `all_hour`. |
| Auto-spin speed | `dt*0.07` in the animation loop |
| How high the ISS appears above the globe | `ISS_SCALE` (the real altitude is too small to see, so it's exaggerated) |
| Refresh rates | The `setInterval` calls at the bottom of the script |

---

## Privacy

- Your location comes from your IP address, so it's accurate to about your city. Pulse never asks for GPS.
- Nothing is sent to a server owned by Pulse. There isn't one.
- The only thing saved is your °C/°F choice, kept in your own browser's local storage.

---

## Credits

Earthquake data courtesy of the U.S. Geological Survey. Weather data by Open-Meteo.com (CC BY 4.0). Map and search data © OpenStreetMap contributors (ODbL). Country shapes from Natural Earth through world-atlas.
