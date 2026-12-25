# Rise of Hiphop

How hip-hop travelled from the Bronx to South Asia, and what eight local scenes made of it, drawn as records you can read.

**[Open the story](https://rise-of-hiphop.vercel.app)**, or read [how it was designed](https://www.kuldes.com/project/rise-of-hiphop).

![Record-shaped charts of the eight scenes, one after another: Bombay, Punjabi, Delhi, Urdu, Pune, Goa, Ahmedabad and Koshur.](docs/images/scenes.gif)

The first half is a scroll story: four chapters on a world map, from a 1973 party in the Bronx to rap in Punjabi, Urdu and Bombay slang. The second half covers eight scenes, with 29 artists and 111 releases.

| | |
| --- | --- |
| ![The opening screen, with a drawn record and a label reading 1973 Bronx](docs/images/opening.webp) | ![A world map with lines from New York and California to Punjab, Karachi and Bombay](docs/images/map.webp) |

## How to read a disc

- **Time runs counterclockwise.** Every artist in a scene shares the same clock, and the years are marked on the inner ring.
- **Each black ring is an artist.** It begins at a documented release, which isn't always the start of a career.
- **Each coloured band is a release**: yellow for an album, blue for an EP, pink for a mixtape. A band's position is its date. Its width is only there to make it easy to click.

Choose an artist to isolate their ring, or a band to see the release. The same data is also available as a plain list.

## Run it

You need Node.js 20.19 or 22.12 and later.

```bash
npm install
npm run dev
```

Open http://127.0.0.1:4321. `npm run build` writes a static site to `dist`. `npm run check` and `npm test` check the types, the data and the chart geometry.

## Where things are

| Path | |
| --- | --- |
| `src/lib/data/` | The story text, and one file of artists and releases for each scene |
| `src/lib/charts/` | The maths behind the discs: dates to angles, and spacing between releases |
| `src/lib/components/RadialDisc.svelte` | Draws a disc |
| `src/lib/components/ScrollJourney.svelte`, `WorldSpreadMap.svelte` | The scroll story and its map |
| `src/lib/maps/` | Country outlines, from Natural Earth |
| `docs/` | Research notes and the source of every release, portrait and photo |

Built with Svelte 5, TypeScript and Vite. The charts and maps are hand-written SVG, with no chart library.

## About the data

This is a selection, not a census. It covers albums, EPs and mixtapes released up to the end of 2024, and leaves out singles and guest appearances. Dates follow the linked catalogue edition, and exceptions are explained in [the collection notes](docs/scene-collection.md).

Found a mistake or a missing source? [Open an issue](https://github.com/Kuldeep-psd/rise-of-hiphop/issues).

## Licence

The code is [MIT](LICENSE), copyright Kuldeep Singh. **The images and the title lettering are not covered by it.** Album covers and most artist portraits belong to their labels, artists and photographers, and appear here for commentary and identification. [CREDITS.md](CREDITS.md) lists what belongs to whom.

If something here is yours and you'd like it changed or removed, please open an issue.

Made by [Kuldeep Singh](https://kuldes.com).
