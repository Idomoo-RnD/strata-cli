# Variable fonts

A variable font holds a whole family in one file: weight, width, slant and any
axis its designer added, such as a year that melts the letters, a 3D tilt or a
morph. A scene can set those axes and animate them per letter. Use this when the
type itself should move: a word that swells, letters that lean or melt, a board
that flips its dots.

## Contents

- [Find a font's axes](#find-a-fonts-axes)
- [Set axes](#set-axes)
- [Animate axes per letter](#animate-axes-per-letter)
  - [Several animators on the same letters](#several-animators-on-the-same-letters)
- [Build from the examples](#build-from-the-examples)
- [Limits](#limits)

## Find a font's axes

```bash
strata glyphs ./RecursiveVF.ttf          # axes, ranges, defaults, named instances
strata glyphs ./RecursiveVF.ttf --json
```

A tag is four characters and case-sensitive: standard axes are lowercase
(`wght`, `wdth`, `slnt`, `ital`, `opsz`), a designer's own are uppercase
(`GRAD`, `XTRA`, `CASL`, `YEAR`, `MORF`). Values are in the font's own units, the
numbers `strata glyphs` prints. A named instance (Bold Condensed, Mono Casual) is
just a set of axis values. Variable fonts on Google Fonts are OFL-licensed `.ttf`
files whose file name lists the axes, such as `RobotoFlex[GRAD,…,wdth,wght].ttf`.

`validate` warns when an axis is not in the font (with the right case when only
the case is wrong), when a value is outside the font's range (the renderer clamps
it), and when the font is not variable (the axes do nothing).

## Set axes

`font_axes` goes on the layer, on a style, or on an animator. An axis left out
keeps the font's default.

```json
{"type":"text","name":"greeting","text":"Hello Dana, one font file","font":"./RobotoFlex.ttf",
 "size":50,"box":[40,200,1200,70],"align":"center middle",
 "font_axes":{"wght":250,"opsz":50},
 "styles":[{"start":6,"length":4,"size":50,"color":"#FFC830","font_axes":{"wght":1000,"wdth":151}}]}
```

A style lists only the axes it changes; the rest stay the layer's. The renderer
ignores `font_axes` on a style, so the compiler draws them through a text
animator over the same characters, placed before the scene's own animators, and
prints a note. *measured:* 2026-12-08 on US: the style's colour drew and its
weight did not; the same axes in an animator drew "Dana" heavy and wide.

## Animate axes per letter

An animator's `font_axes` is a target that its ranges blend toward. Animate the
target with `"font_axes.<tag>"` keyframes; the compiler lists the axis in
`font_axes` from the first keyframe when it is missing. `per_letter` turns one
animator into one per character, each over its own letter, with its keyframes
delayed by `stagger` seconds:

```json
{"type":"text","name":"wave","text":"VARIABLE","font":"./RobotoFlex.ttf","size":130,
 "box":[40,20,1200,170],"align":"center middle","font_axes":{"wght":100,"wdth":25,"opsz":144},
 "animators":[{"per_letter":{"stagger":0.08,"order":"forward"},
   "animate":{
     "font_axes.wght":[{"t":0.2,"v":100},{"t":1.0,"v":1000,"ease":"outCubic"},
                       {"t":2.4,"v":300,"ease":"inOutSine"},{"t":3.6,"v":1000,"ease":"inOutSine"}],
     "font_axes.wdth":[{"t":0.2,"v":25},{"t":1.0,"v":151,"ease":"outCubic"}]}}]}
```

- `order`: `forward` (default), `reverse`, `center` (middle letters first),
  `edges` (outer letters first) or `random` with a `seed`.
- A `per_letter` animator takes any animator property (`opacity`, `position`,
  `scale`, `color`, `character_offset`) and makes its own ranges, so it takes no
  `ranges`. Spaces count as letters; line breaks do not.
- The letters are counted from the authored text. For a placeholder whose value
  changes length, use one animator with a single range over the whole text
  (`start` 0, `end` 1) instead.

*measured:* 2026-12-08 on US: a per-letter `wght`+`wdth` wave, a `YROT` tilt
from the centre and a `YEAR` melt with a 0.3 s stagger all drew as authored.

### Several animators on the same letters

Where two animators cover the same letters, the later one's `font_axes`
replace the earlier one's, while `position` adds and `scale` multiplies. So
keep every axis a letter needs in one animator, and layer motion on top in
others. Animator `scale` is a factor, `[sx, sy, 1]`, grown from the baseline;
it does not move the neighbours, so a letter scaled up grows into the next one.
Animate `tracking` with it, or keep the scale small.

To give each letter its own values (a wobble where no two letters match), write
one animator per letter: letter `i` of `N` takes a `square` range from `i/N` to
`(i+1)/N`, counting spaces but not line breaks:

```json
"animators": [
  {"font_axes": {"MORF": 12}, "ranges": [{"based_on": "characters", "shape": "square", "start": 0, "end": 0.25}]},
  {"font_axes": {"MORF": 48}, "ranges": [{"based_on": "characters", "shape": "square", "start": 0.25, "end": 0.5}]}
]
```

*measured:* 2026-12-09 on US, "HHHHHH" in Roboto Flex: `wght` 900 over the
word and then 400 over its right half drew the right half at 400 (stems 10 px
against 20 px); with the order reversed every letter drew at 900. Two −30 px
`position` offsets lifted the right half 60 px, and two 1.3 scales drew it 1.68
times as tall, with its letters overlapping.

## Build from the examples

Each row is how one of vasco's example scenes moves its type. Every one of them
animates letter by letter, and most pair the axis with ordinary motion on the
same animator (`position`, `opacity`, `scale`) for the entrance.

| Pattern | Font and axes | How |
|---|---|---|
| Swell in | Roboto Flex `wght` 100→1000, `wdth` 25→151 | `per_letter`, stagger ~0.1 s, with `position`, `scale` and `opacity` on the same animator |
| Overshoot and settle | Big Shoulders `wght` 100→790→700 | three keyframes per letter: past the target, then back; each line of a list starts ~0.25 s after the one above |
| Pulse through a word | Roboto Flex `wght` 200→900→200, `wdth` 75→125→75 | `per_letter`, stagger ~0.08 s: a heavy wave runs across and leaves the word as it was |
| Count-up that gets heavier | Roboto Flex `wght` 100→750, plus `character_offset` | one animator per digit: `character_offset` spins it to its value while `wght` rises; commas and units in their own layer |
| Letters as data | Climate Crisis `YEAR` 1979→2050 | `per_letter`, stagger ~0.1 s, beside a year counter running over the same seconds |
| Neon sign tilting | Tilt Neon `XROT` ±22 | the same swing on every letter at once, on three stacked copies (glass, bloom with a blur, tube) |
| Departure board | Handjet `ELSH` 0→16 | per letter, starts scattered over a few frames (`order` `random`), with `character_offset` scrambling the glyphs until they settle |
| Code turning casual | Recursive `MONO` 1→0, `CASL` 0→1, `wght` 300→700, `slnt` 0→−15 | `per_letter`, stagger ~0.12 s, all four axes on one animator, plus a little `rotation` |
| Comic wobble | Kablammo `MORF` 0…60 | one animator per letter, each with its own looping keyframes so no two letters match |

*measured:* 2026-12-08 on US: the eight vasco example scenes behind this table
rendered with every one of these axes drawing (`YEAR`, `XROT`, `ELSH`,
`MONO`/`CASL`/`slnt`, `MORF`, `wght`/`wdth`).

## Limits

- `strata preview` draws the font's default instance with a note; render to
  see the axes.
- A font file is embedded in the `.idm`; a variable font with many axes is
  large (Roboto Flex 1.8 MB, Climate Crisis 3.6 MB).
- A text `background_rect` is refused: the production renderer does not draw
  it. Put a solid with a `radius` mask behind the text instead. *measured:*
  2026-12-08 on US: no rectangle drew (0 of 1 renders).
