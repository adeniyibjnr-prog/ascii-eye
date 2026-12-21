# 👁 ascii eye

an eyeball. made of text. that watches you.

no images, no libraries, no frameworks. just one html file, a canvas, and an unhealthy amount of `Math.sin()`.

**[▶ see it live](https://adeniyibjnr-prog.github.io/ascii-eye/)** (move your mouse, it's watching)

## what it does

- follows your cursor around the screen (respectfully... mostly)
- blinks every few seconds like a normal, well adjusted eyeball
- bloodshot veins, because it hasn't slept since 2019
- pupil slowly breathes in and out. nobody asked for this. it's staying
- random glitches like an old VHS tape your uncle refuses to throw away

## controls

| key | does |
|-----|------|
| move mouse | it looks at you |
| `space` | blink |
| `g` | glitch it on purpose |
| `f` | fullscreen (maximum creepiness) |

## run it yourself

1. download `index.html`
2. double click it
3. that's it. that's the whole setup. i promise

## how it works (the short version)

the screen is split into a 140 × 48 grid of characters. for every cell, some maths decides whether it's eyelid, white of the eye, a vein, iris, pupil or empty space. then it picks a character based on how bright that spot should be:

```
 .:-=+*#%@
dark ---> bright
```

do that 60 times a second and boom, eyeball.

## tweak it

open `index.html` and look at the top of the script:

```js
const COLS = 140;      // more = sharper eye, slower laptop
const ROWS = 48;
const EYE_SIZE = 0.44; // how big the eye is
```

---

made by **niyi** · [@cyz_niy1](https://instagram.com/cyz_niy1)

if this eye followed you, you have been perceived. have a nice day
