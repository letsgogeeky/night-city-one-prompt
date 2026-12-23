# Night city, from one prompt

A rainy neon city you can fly through in the browser. Claude Opus 5.6 built it from a single prompt, working alone
for 75 minutes on its highest thinking setting (22 December 2026). Nobody edited the result.

- `index.html`: the whole city, exactly as the model left it. One file, about 1,800 lines. It loads three.js from a
  CDN; everything else (buildings, signs, cars, rain) is made in code.
- `prompt.txt`: the full prompt, word for word.

## Controls

Leave it alone and it flies a five-minute tour. Drag to steer, pinch to change speed, let go and it returns to the route.

## What the model said is missing

No sound. People and cars look simple up close. It was never tried on a real phone during the run.

One run of one prompt: a story, not a benchmark.
