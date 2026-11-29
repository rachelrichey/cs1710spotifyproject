# Sadder, Not Slower

**CS 1710 final project, Prototype V1.** An interactive, scroll-driven data story about how the mood of popular music changed:

> Since the 1960s, popular music has gotten steadily sadder, but not slower. Today's typical hit is a sad song you can dance to.

Built from 114,000 Spotify tracks (114 genres) with release dates (web-scraped from Wikipedia, MusicBrainz and Deezer) and artist gender (mostly Wikidata) added by our team.
Team: Bahar Moradi, Cate Buchan, Rachel Richey, Miles Schwab.

**Live site:** https://rachelrichey.github.io/cs1710spotifyproject/

![hero](https://raw.githubusercontent.com/rachelrichey/cs1710spotifyproject/main/docs/screenshots/01-hero.jpg)

## Run it

You need [Node 18+](https://nodejs.org). In the project folder:

```bash
npm install
npm run dev        # http://localhost:5173, hot reload
npm test           # data checks + full-page render + interaction tests
npm run build      # production build into dist/
npm run preview    # serve the production build locally
```

The processed data already lives in `public/data/`, so the site runs without Python.
You only need Python to *rebuild* the data (see below).

## The story (storyboard to code)

| # | Chapter | Storyboard frame | Component |
|---|---------|------------------|-----------|
| 1 | Two hits, fifty years apart | Hook | `charts/SongCards.jsx` |
| 2 | How do you measure a song's mood? | Background and problem (sketch 10) | `charts/MoodMap.jsx`, `charts/MeasureKey.jsx` (score key) |
| 3 | Hits got sadder, decade by decade | Rising insight 1 | `charts/SadShareLine.jsx` |
| 4 | Newer music sounds sadder within most genres, too. | Rising insight 2 | `charts/GenreDumbbell.jsx` |
| 5 | The happy side is emptying out | Opportunity | `charts/MoodTimeMap.jsx` |
| 6 | Today's hit is a sad song you can dance to | Main message (sketch 7) | `charts/HitRadar.jsx` |
| 7 | What this means for listeners and artists | Recommendations | `charts/TakeawayCards.jsx` |
| 8 | Where does your music land? | Call to action | `charts/SongFinder.jsx` |
| 9 | What does each genre sound like? | Novel view (sketch 11) | `charts/GenreBurst.jsx` |
| 10 | Behind the data | Method | `sections/DataSection.jsx` |

Chapter text and scroll steps live in `src/sections/StorySections.jsx`. Every number in the text is computed from the data, never typed in.

## Changes from feedback

**Chapter 6 radar: relative scale (Milestone 8).** Feedback said the decade-to-decade differences were too subtle on the absolute 0–1 scale. Speechiness was the worst case: every decade sat near the centre.

- **Relative to max (default):** each axis is divided by its highest decade, so that decade sits at 100% and the others show their share of it. For example, a decade with half the peak speechiness lands at 50%. Axes still start at 0, not at the lowest decade, which avoids the exaggeration flagged in Milestone 6.
- **Absolute 0–1:** a toggle under the decade chips switches back to the raw scores, so readers can see the true size of the change.
- **Scale note:** a note under the chart says the shifts are real but modest. It names the biggest 1960s to 2020–22 change on any axis, computed from the data.
- **Readouts:** in relative mode, hovering an axis shows the raw score, its percentage, and what 100% equals. Ring labels read 25%–100%, and the change labels are in percentage points.

Code: `src/charts/HitRadar.jsx` (scaling, toggle) and `MainChapter` in `src/sections/StorySections.jsx` (the note).

## Libraries

**Website** (versions in `package.json`)

| Library | What we use it for |
|---|---|
| [React 18](https://react.dev) (`react`, `react-dom`) | Components, state, scroll-driven chapters |
| [D3](https://d3js.org) modules: `d3-scale`, `d3-shape`, `d3-delaunay`, `d3-format`, `d3-interpolate` | Scales, lines and areas, nearest-point hover, number formatting, colour ramps. React renders the SVG; D3 does the maths. |
| [Figtree](https://fontsource.org/fonts/figtree) (`@fontsource-variable/figtree`) | The site's typeface, bundled so it works offline |
| [Vite 5](https://vitejs.dev) + `@vitejs/plugin-react` | Dev server and production build |
| [Vitest](https://vitest.dev) + `jsdom` | Tests (`npm test`) |

**Data pipeline** (versions in `pipeline/requirements.txt`)

| Library | What we use it for |
|---|---|
| Python 3 | Runs the two pipeline scripts |
| [pandas](https://pandas.pydata.org) | Cleaning, filtering and aggregating the tracks |
| [NumPy](https://numpy.org) | Numeric helpers used by the aggregation |

The site is static files plus the JSON in `public/data/`. The one outside service is [Spotify's embed player](https://developer.spotify.com/documentation/embeds) (`src/lib/spotify.js`), which the chapter 1 song cards load to play previews. It needs no account or API key; if it fails to load, the rest of the site still works.

## Data pipeline

```
data/raw/spotify_tracks_with_dates_gender.csv      (not in git, ~50 MB)
        |  pipeline/clean_data.py
        v
data/processed/tracks_clean.csv                    (not in git)
        |  pipeline/build_story_data.py
        v
public/data/*.json                                 (in git, ~4 MB)
        |  fetch() in src/lib/data.js
        v
React + D3 charts
```

To rebuild the data:

```bash
pip install -r pipeline/requirements.txt
# put the raw CSV in data/raw/ (ask the team for the shared copy)
npm run data
npm test            # fails loudly if a headline number drifted from the process book
```

Details, definitions and known problems: [docs/DATA_PIPELINE.md](https://github.com/rachelrichey/cs1710spotifyproject/blob/main/docs/DATA_PIPELINE.md).

## Project layout

```
pipeline/            Python: clean + aggregate the data
public/data/         JSON the site loads (generated, committed so the site just runs)
src/
  App.jsx            loads all data, lays out the chapters
  chapters.js        chapter ids, titles, colours (nav + player bar read this)
  components/        Scrolly (sticky chart + steps), Chapter, Nav, PlayerBar, Tooltip
  charts/            one file per visualization
  sections/          Hero, chapter text, data section
  lib/               data loading, hooks, formatting + colour scales, Spotify embed player
  styles/            global.css (design tokens), charts.css
  __tests__/         vitest
docs/                pipeline notes, contributing guide, process-book notes, screenshots
```

## Deploy

**GitHub Pages (automatic):** push to `main`, then in the repo go to *Settings > Pages* and set *Source* to **GitHub Actions**.
The workflow in `.github/workflows/deploy.yml` (Node 20) runs `npm test`, builds and publishes, usually in under a minute. If a deploy fails, open the repo's Actions tab and read the log; the live site keeps the last good version.

**Anywhere else:** `npm run build`, then upload the `dist/` folder to Netlify Drop, Vercel, or any static host. Paths are relative, so it works from a sub-folder too.

## Contributing

See [docs/CONTRIBUTING.md](https://github.com/rachelrichey/cs1710spotifyproject/blob/main/docs/CONTRIBUTING.md).
