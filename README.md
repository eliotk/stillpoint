# Stillpoint

A tiny single-file mindfulness web app. Strike a meditation bell, then focus
entirely on the sound as it slowly dissipates. When the last trace of the tone
has faded into silence, strike again. The ring length is random each time, so
there's no clock to lean on — only your attention.

## Run

Just open `index.html` in any modern browser. No build step, no dependencies.

```
open index.html
```

(Click or press the spacebar to strike the bell. Audio starts on first click,
per browser autoplay rules.)

## How it works

The bell is synthesized live with the Web Audio API — a set of inharmonic
partials (the way real struck metal rings) layered with a brief strike
transient, all under one long exponential decay so the sound fades naturally.
After the second strike it gently reveals how long the bell actually rang and
how close your guess was.
