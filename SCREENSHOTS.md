# Screenshots — to be taken in a browser before submitting

This VM has no browser, so `screenshots/` is empty and `main.ts` stops after writing
`board.json`, `data.js` and `dashboard/`, with the names of the three shots it needs.
Take them in a real browser (Chrome, Chromium, Firefox or Safari) and drop the files
into `screenshots/`, then run `main.ts` again to get `dossier.json`.

## How to take them

1. Run the entry once so `out/` exists:
   `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input token-radar-01-kit/input/snapshot.json`
   (It exits 1 on the missing screenshots; that is expected. `out/board.json`,
   `out/data.js` and `out/dashboard/` are already written.)
2. Open `out/dashboard/index.html` in the browser. The page reads `out/data.js`
   beside it; it needs no server and no network.
3. Set the browser window to 1440 x 900 or similar, so each shot's long side is at
   most 1440 px and its short side at least 800 px. Save each shot as PNG or JPEG,
   at most 512 KiB (aim for 300–350 KiB each; three at the cap exceed the dossier).

## The three shots

| File | What to show | How to get it |
| --- | --- | --- |
| `1-board.png` | The ranked board | Open the dashboard with no filter. The top-5 spotlight and the board table should be visible. |
| `2-detail.png` | A protocol's detail view | Click the top row (rank 1) to open its detail panel, showing the implied-value breakdown and the 7-step farm plan. |
| `3-filtered.png` | A filtered view | Set Category to `Dexs` (or use the URL `#category=Dexs`) so the board shows the filtered rows and the filter controls are visible. |

File names must be letters, digits and `. _ -` only, 1 to 128 characters, and the
first by name (`1-board.png`) is the entry's cover image.

## After the shots

Run `main.ts` again with the same output directory. It copies the three images into
`out/screenshots/` and writes `out/dossier.json`. Check the run prints all five
outputs and exits 0 before submitting.
