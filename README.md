# Happy new year card

A new year greeting card that runs in any browser, phone included.

Fireworks made of text characters burst over a cable-stayed bridge and reflect in the river. After the show, the sparks gather to spell "Happy new year", signed "- Leo". Tap the sky to launch more fireworks, and use the replay button to play it again.

## Run it

It's one file with no build step. Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000 on your computer, or your computer's local IP on your phone.

## How it works

- Everything is drawn on a `<canvas>`. Each spark is a glyph (`* + x · | o`) rendered once into a small sprite atlas per colour, then stamped with `drawImage` and additive blending.
- Particles have drag and gravity. Golden rain and willow shells leave trails of `|` glyphs that cool from cream to red.
- The bridge, city lights and stars are drawn once to an offscreen layer and redrawn only on resize.
- The river is the sky copied in thin, flipped strips with a sine offset, so it ripples.
- "Happy new year" is drawn to a hidden canvas, sampled every few pixels, and each point becomes a glyph that bursts out from the centre and eases into place.
- Touch devices cap the particle count at 6,500 to keep it smooth.

## Host it

To share a public link, turn on GitHub Pages for this repo (Settings > Pages > deploy from the `main` branch, root folder). Pages on a private repo needs a paid GitHub plan, or make the repo public first.
