# ai.johnandel.com redesigns

Five design concepts for [ai.johnandel.com](https://ai.johnandel.com). Each one is a single self-contained `index.html` with the same copy and the same 19 projects. Open the root `index.html` to flip between them.

| Folder | Concept |
| --- | --- |
| `v1-nautical-chart/` | The portfolio drawn as a nautical chart of a bay, with projects as numbered buoys and lighthouses. |
| `v2-orbit/` | Dark, animated orbit hero with glass hover cards and work rows that flood orange. |
| `v3-exhibition/` | Gallery show: your name as particles, a scroll-driven horizontal gallery, live generative art per project. |
| `v4-departures/` | Split-flap station board with a live clock, service codes and boarding-pass project cards. |
| `v5-toy-box/` | Physics toy box: name letters and project pills you can grab, throw, shake and float. |

## Assets

The live site serves `assets/jma_headshot.png` and `assets/prompt-gallery.mp4`. They are not in this repo yet. To deploy a version, copy its `index.html` next to an `assets/` folder holding those two files and deploy the whole folder (a Netlify drop replaces the entire site).

## Notes

- Fonts load from Google Fonts. v5 loads Matter.js from cdnjs.
- No build step. Open any `index.html` in a browser.
