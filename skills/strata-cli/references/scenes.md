# Authoring scene JSON

Use this guide when creating or changing a compact Strata scene. Examples below
are either complete scene objects or explicitly identified layer fragments.
Adapt their content and timing to the request.

## Contents

- [Scene and layer model](#scene-and-layer-model)
- [Edit a scene from the command line](#edit-a-scene-from-the-command-line)
- [Coordinates and anchors](#coordinates-and-anchors)
- [Text](#text)
- [Animation](#animation)
- [Groups and clipping](#groups-and-clipping)
- [Shapes, masks, and mattes](#shapes-masks-and-mattes)
- [Effects](#effects)
- [Media and audio layers](#media-and-audio-layers)
- [Examples and validation](#examples-and-validation)

## Scene and layer model

A scene defines a canvas, frame rate, duration, and bottom-to-top layer list.
This complete scene has no external assets:

```json
{
  "width": 1280,
  "height": 720,
  "fps": 25,
  "duration": 3,
  "layers": [
    {
      "type": "solid",
      "name": "background",
      "color": "#152238",
      "box": [0, 0, 1280, 720]
    },
    {
      "type": "solid",
      "name": "moving_panel",
      "color": "#DBEAFE",
      "box": [440, 260, 400, 200],
      "animate": {
        "position": [
          {"t": 0, "v": [0, 60], "ease": "outCubic"},
          {"t": 0.8, "v": [0, 0]}
        ]
      }
    }
  ]
}
```

Composition dimensions are limited to 1920 per axis, including sub-compositions.
`fps` is 1–120, default 25. `duration` is seconds; the raw alternative is
`num_of_frames`. Declare a duration on every composition.
Comp `shutter_angle` uses 0–2 (default 0.5, about 180°), with `shutter_phase`
available for blur timing. A comp's `transition` semantics are undocumented;
tagging supplies that field when needed.

| Layer key | Meaning |
|---|---|
| `type` | `solid`, `text`, `image`, `video`, `audio`, `comp`, or `camera`; `media` can infer an asset type; `shape3d` expands to a box, card, or cylinder ([advanced](advanced.md#3d-objects-and-light)); `particles` is a particle emitter ([advanced](advanced.md#particles)) |
| `name` | Unique across the entire scene, including sub-compositions |
| `start`, `duration` | Seconds; default start is zero and default layer duration reaches the comp end |
| `first_frame`, `num_of_frames` | Raw frame-based timing alternatives |
| `box` | `[x,y,width,height]`, in the containing composition |
| `position`, `anchor` | Position and pivot; see the coordinate rules below |
| `scale` | Uniform number or `[sx,sy]` / `[sx,sy,sz]` |
| `rotation` | Z degrees or `[xDegrees,yDegrees,zDegrees]` |
| `opacity`, `visible` | Opacity 0–1 and visibility boolean |
| `blend` | Compositing mode, such as `normal`, `multiply`, `screen`, or `add` |
| `animate` | Keyframe channels |
| `effects`, `mask`, `matte` | Effects and visibility constructions |
| `motion_blur` | Visual-layer blur; the compiler enables it unless explicitly disabled |

These are shared concepts, not permission to put every key on every layer type.
The schema rejects properties a particular type does not support.

Names are also matte references and personalization keys. The compiler can rename
duplicates, which changes those keys. Resolve duplicate-name warnings in the source.

Colors accept hex or normalized RGB/RGBA arrays. Layer/text-style colors discard
hex alpha; use `opacity` for transparency. Effect and animator colors retain alpha.

## Edit a scene from the command line

Change a scene's layers with `strata layer` instead of writing a script to edit
the JSON, and add layers with `strata apply` (below; there is no `layer add`).
Any layer of any type goes in exactly as written, with every key this page and
[advanced.md](advanced.md) describe:

```bash
strata init scene.json --font brand.ttf
strata layer set scene.json title '{"color":"#ff7a45","animate":{"opacity":null}}'
strata layer move scene.json title --top
strata layer rm scene.json old_badge
strata layer list scene.json
strata layer get scene.json title
strata comp add scene.json card --file card.json
```

- **Start:** `strata init` writes a background and a title that compile as
  written, in the `--font` you give or the first font file beside the scene;
  with neither, a background only.
- **Input:** a layer object or a list (the first item lowest), from `--file`, a
  `.json` path, stdin (`--file -`), or inline. Prefer a file; shells break
  inline JSON quoting.
- **Where:** a new layer goes on top unless you give `--bottom`, `--index N`,
  `--before L` or `--after L`. `--comp c` targets a sub-comp; `@N` addresses a
  layer by index (`@0` is the bottom).
- **Changing:** `set` merges objects, replaces lists and values, and deletes a
  key set to `null`; `--unset a.b` and `--whole` also exist.
- **Names** are unique across the scene: `--replace` swaps the same-named layer
  in place, and `--rename` adds the new one as `name_2`.
- **Safety:** each change is validated first. One that stops the scene compiling
  is refused, with the compile error naming each layer and key, and nothing is
  written. The output lists only the
  warnings the change added, untouched lines of the file stay as they were, and
  `strata revert` undoes an edit.

*measured:* 17 scenes, one per layer type (text, solid, image, video,
JET, media, audio, comp, camera, shape3d, particles, shader, fx_layer, physics,
repeat, matte and effects), built only with these commands from `strata init`,
plus 42 edge cases: 213 of 213 checks passed. An edit took 3–14 s, most of it
the validation.

## Apply a whole scene spec

When you generate or rebuild a scene, write the spec once and apply it, instead
of one `strata layer` call per layer:

```bash
strata apply scene.json spec.json            # a scene-shaped file: settings, "comps", "layers"
strata apply scene.json --from layers/ --dry-run
```

- **A folder spec:** `layers/_scene.json` holds the settings (width, height,
  fps, duration); each other `.json` is one layer or a list, stacked in
  file-name order (`02` before `10`, the last on top); a sub-folder is a comp,
  with its settings in `_comp.json` and its layers as files.
- **Matching is by name:** new layers and comps are added, changed ones are
  replaced whole (not merged), missing ones are removed, and the stack follows
  the spec. A section the spec leaves out stays as it is: no `"layers"` keeps
  the main layers, no `"comps"` keeps every comp. Settings given are set.
- **One check:** the result is validated once. If it does not compile, nothing
  is written. A good apply is one entry in `strata versions` and prints what was
  added, changed, removed and restacked, with only the warnings it introduced.
  `--json` gives the same lists. A missing scene file is created.

*measured:* 20 text layers took 1.2 s with one `apply` and 24.5 s with 20
one-layer edits (same result, source checkout); an unchanged spec, 0.3 s.

## Coordinates and anchors

`box` describes the layer's natural geometry. Without `anchor`, `position` acts
as an offset: `[0,40]` moves it down 40 pixels and `[0,0]` returns it.

With an `anchor`, `position` is the **absolute composition coordinate where that
anchor lands**. Its default equals the anchor, preserving the natural position.
For a centered scale/rotation plus movement, add offsets to the anchor:

```json
{
  "type": "solid",
  "name": "centered_panel",
  "color": "#FFFFFF",
  "box": [440, 260, 400, 200],
  "anchor": [640, 360],
  "animate": {
    "position": [
      {"t": 0, "v": [640, 400], "ease": "outCubic"},
      {"t": 0.8, "v": [640, 360]}
    ],
    "scale": [{"t": 0, "v": 0.9}, {"t": 0.8, "v": 1}]
  }
}
```

This is a layer fragment. An anchored animation ending at `[0,0]` would move the
pivot to the composition's top-left corner.

For 3D depth, use `position` z and a two-coordinate anchor. Camera coordinates
have their own projection rules in [advanced.md](advanced.md#camera-and-parallax).

## Text

Text requires a real font file. A family name does not embed a font.

```json
{
  "type": "text",
  "name": "headline",
  "text": "Your message",
  "font": "./font.ttf",
  "size": 80,
  "color": "#FFFFFF",
  "box": [120, 250, 1040, 140],
  "align": "center middle",
  "tracking": 0,
  "leading": 1.2,
  "shrink": true,
  "min_size": 40
}
```

This layer fragment needs a licensed `.ttf` or `.otf` covering the exact copy.
Run `strata glyphs font.ttf "Your message"` or `strata glyphs scene.json`.
Bold and italic need the corresponding font files; boolean styling flags do not
synthesize them.

Choose horizontal alignment from `left`, `center`, and `right`. In the current
renderer, vertical `top` behaves like bottom placement; `middle` centers the text.
Place bottom-aligned text by `box_y + box_height`, or use a centered box with
`middle`. Leave space for glyph extents and descenders. A local `preview` frame shows the
actual placement; a `--wire` box does not.

`shrink` fits text within its box; use `min_size` and adequate room to protect
legibility. `breakline`, `ellipsis`, `leading`, and `tracking` help control layout.
Test long and short replacement text rather than assuming fit is readable.

### Styled spans

`styles` is a list of `{start,length,...overrides}` with character-based offsets:

```json
{
  "text": "One two",
  "styles": [
    {"start": 0, "length": 4, "color": "#FFFFFF"},
    {"start": 4, "length": 3, "color": "#80B4FF"}
  ]
}
```

This is a fragment of a text layer. Characters outside every span draw in the
layer's own font, size, colour, tracking and leading, so a span can style one
word. Give each span its own `size`: without one it draws at 48. Overrides
include `font`, `size`, `color`, `tracking`, `leading`, `shift` and
[`font_axes`](variable-fonts.md). The compiler converts character offsets to
UTF-8 offsets. *measured:* 2026-12-08 on US: a span on "Dana" only, and the rest
of "Hello Dana, one font file" drew in the layer's style.

Native `underline`, `strikethrough`, and `highlight` styling does not render as
expected in this engine. Construct those treatments with separate graphics when
needed. The [marker example](../examples/marker-highlight.json) uses a solid
behind a word.

### Character and word animation

Animator properties affect the selected text units. For an ordered reveal, hide
the selected part with `opacity: 0` and sweep a soft `ramp_up` window across the
text by animating `offset` linearly:

```json
{
  "animators": [{
    "opacity": 0,
    "position": [0, 46, 0],
    "ranges": [{
      "based_on": "characters",
      "shape": "ramp_up",
      "start": 0,
      "end": 0.5,
      "animate": {
        "offset": [
          {"t": 0, "v": -0.5},
          {"t": 1.6, "v": 1}
        ]
      }
    }]
  }]
}
```

Each unit arrives over the window's width and its neighbours overlap; a wider
window (`end`) gives each unit longer. Keep the sweep linear: an ease on
`offset` or `start` hands the first units a sliver of the time, so they pop in
and stop dead. Give each unit at least 8 frames; `validate` names any that get
fewer. *measured:* revealing "LONG" with a 46 px slide, a `square` range whose
`start` swept 0→1 with `outCubic` over 1.5 s gave L, O and N 3, 4 and 5 frames,
one letter at a time; the window above gave every letter 12 frames, two moving
at once, the same in the cloud and in `strata preview`.

Leave `smoothness`, `ease_high`/`ease_low` and `units: "index"` off reveal
ranges: preview does not draw them and the cloud differs. *measured:*
`smoothness` 100 showed the whole word dim from the first frame, then snapped
it into place; `ease_high`/`ease_low` 100 made letters jump 23 px in one frame;
one animator per letter by index moved all four letters together.

This fragment belongs inside a text layer. Units include `characters`,
`characters_excluding_spaces`, `words`, and `lines`. A moving selection window
is useful for a passing effect, but leaves text outside it visible. It is not
equivalent to revealing a hidden string.

A `square` range swept by `start` (0→1, `end` 1) switches units one at a time
with hard edges, which suits an opacity-only reveal of many units; tapered
shapes (smooth, round, triangle) can partially select the first/last unit. For discrete typing, use intermediate keys with
`hold`, as in [typewriter.json](../examples/typewriter.json).

Other animator offsets include scale, rotation, tracking, skew, and color.

An animator turns and scales each letter about the middle of its baseline. To
turn it about another point, give that point as `anchor_point` (from the
baseline middle; up is negative y) and the same value as `position`. A point
`p` of the letter is drawn at `position + rotation·scale·(p − anchor_point)`,
so `anchor_point` alone moves the letter by minus itself. A number for
`rotation` or `scale` means Z degrees or the same factor on both axes. About a
third of the font size up is the middle of a capital:

```json
{"anchor_point":[0,-30,0],"position":[0,-30,0],
 "animate":{"rotation":[{"t":0,"v":-8},{"t":0.6,"v":8},{"t":1.2,"v":-8}]},
 "ranges":[{"based_on":"characters","shape":"square","start":0,"end":1}]}
```

*measured:* 2026-12-09 on US, "HH" at 90 px: `anchor_point` `[0,-40,0]` alone
drew the letters 40 px lower; with `rotation` 45 it moved them 28 px left and
28 px down; adding `position` `[0,-40,0]` turned them about a point 40 px above
the baseline. `strata preview` draws all three within 1 px of the render.
`character_offset` can cycle digits; separate currency and punctuation when an
offset would alter them. `character_value` uses a codepoint with
`character_range: "full_unicode"`.
Use normalized/percentage ranges when replacement text length varies; fixed
character indices address fixed positions, not the meaning of new words.

### Hebrew, Arabic, and mixed scripts

Keep text in logical order. The engine handles bidirectional layout; pre-reversing
a string corrupts it. The documented `rtl` flag does not fix layout problems in
the tested renderer. Check font coverage, box alignment, wrapping, and mixed
numbers/Latin text. Test actual replacement scripts in personalized scenes.

## Animation

A part that appears only for a moment belongs in its own `start`/`duration`
window, not on a whole-length layer switched by `opacity`. *measured:* twenty
growth steps as whole-clip layers switched by opacity timed out in the cloud
after more than 12 minutes; the same steps in their own windows rendered in 34 s.

`animate` channels accept arrays of `{t,v,ease}`. `t` is seconds relative to the
layer's start; `f` is the frame-based alternative. Values hold before the first
key and after the last.

An ease shapes the segment leaving a key. If absent, the next key's ease is used;
otherwise the segment is linear. `hold` keeps the current value until the next key.

| Ease form | Example |
|---|---|
| Named curve | `"outCubic"`, `"inOutSine"` |
| Cubic Bézier | `[0.34,1.56,0.64,1]` |
| Piecewise curve | `{"points":[[0,0],[0.2,0.6],[0.5,0.65],[1,1]]}` |
| Spring | `"spring(180,12)"` |

Named families include Quad, Cubic, Quart, Quint, Sine, Expo, Circ, Back, Elastic,
and Bounce with `in`, `out`, or `inOut`. Choose a curve for the intended motion;
there is no compulsory ease or overshoot amount.

Springs run in real seconds. A segment shorter than the spring's settle can end
in a snap; heed the warning, then change time or spring parameters. Bézier y
values outside 0–1 can overshoot, and arbitrary curve points need ascending x.

Scene-level `eases` can name a curve once:

```json
{
  "eases": {
    "brandEnter": [0.2, 0.9, 0.1, 1],
    "softSpring": "spring(180,12)"
  }
}
```

This fragment belongs at scene level. A key can then use `"ease":"brandEnter"`.
Avoid accidental token cycles or shadowing.

Layer channels include position, scale, rotation, anchor, opacity, color (not
on solids; see below), and visibility. Effects, mask shapes, and animator ranges have their own channels.
Booleans and strings hold rather than interpolate. Audio-driven channels are
covered in [advanced.md](advanced.md#audio-driven-motion).

An animated **solid** `color` compiles but does not render: the solid keeps its
`color` value on every frame, and `validate` says so. Cross-fade two solids with
`opacity`.

`noise` (organic drift), `scatter` (seeded copies), and `follow` (a path with
optional heading) replace hand-written keyframes for those motions; see
[procedural motion](advanced.md#procedural-motion). A layer with a `body` takes
its position and rotation from a [physics](advanced.md#physics) simulation
instead of keyframes, and a `particles` layer emits [particles](advanced.md#particles).

## Groups and clipping

Define a sub-composition under `comps` and instantiate it as a `comp` layer.
Move the instance to move the group. There is no general per-layer `parent` chain.

```json
{
  "width": 1280, "height": 720, "fps": 25, "duration": 3,
  "comps": {
    "panel": {
      "width": 400, "height": 160, "duration": 3,
      "layers": [
        {"type":"solid","name":"panel_fill","color":"#DBEAFE","box":[0,0,400,160]}
      ]
    }
  },
  "layers": [
    {"type":"comp","name":"panel_instance","comp":"panel","box":[440,280,400,160]}
  ]
}
```

A comp's canvas clips its contents. Use it as a stationary window around moving
content, or use a separate static track matte. A mask attached to the moving
layer travels with that layer. Nested groups are nested comps; every comp needs
duration and every contained layer needs a globally unique name.

`strata add --list` discovers reusable blocks; `strata add lower-third scene.json`
inserts a sub-comp and instance with unique names. Inspect its fonts, assets,
dimensions, and duration before use. Many blocks start from a 1280×720 layout;
adapt scale and placement to the target canvas.

## Shapes, masks, and mattes

There is no separate general shape-layer type. Use a `solid` masked to the shape.

| Mask form | Meaning |
|---|---|
| `{"rect":[x,y,w,h]}` | Rectangle |
| Rectangle plus `"radius":24` | Rounded rectangle; per-corner `[tl,tr,br,bl]` also works |
| `{"ellipse":[cx,cy,rx,ry]}` | Center and radii, not a bounding box |
| `{"path":[[x,y],...]}` | Polygon; `closed` defaults true |
| `{"path":"M... C... Z"}` | SVG path data |
| `{"shapes":[...]}` | Multiple shapes with their own blend/options |

Shape options include feather, inversion, opacity, expansion, and blend
(`none`, `add`, `subtract`, `intersect`, `lighten`, `darken`, `difference`).
A mask shape morphs through `animate.shape`. Each keyframe `v` is a shape object
(`{"path":"M… Z"}`, `{"rect":[…]}`, `{"path":[[x,y],…]}`), never a bare SVG string:
a bare string fails to compile with "shape.values is not iterable".

To grow a shape from nothing, start from a single point on its edge,
`{"path":"M740 0 Z"}`, and end on the full path. Keyframes whose commands match
one for one (two rects, two point lists of equal length, two raw command lists
of the same types) tween exactly as written. Keyframes that differ, such as any
SVG path at two sizes, are resampled to a shared outline of 96 or more points so
they tween. In 1.0.177 and earlier they held the first shape and then jumped: a
corner grown over frames 18–40 stayed invisible until frame 40. After a render,
check a frame in the middle of the grow, and require Strata 1.0.178 or later.

```json
"mask": {
  "path": "M740 0 Z",
  "animate": {"shape": [
    {"f": 18, "v": {"path": "M740 0 Z"}, "ease": "outCubic"},
    {"f": 40, "v": {"path": "M740 0 L788 0 C761.49 0 740 21.49 740 48 Z"}}
  ]}
}
```

Stroked lines draw on through `trim`, not `animate.shape`.

A stroked mask makes exact line work. `stroke` is pixels; `cap` is `butt` or
`round`; `trim.start`, `trim.end`, and `trim.offset` are fractions or keyframes.

```json
{
  "type": "solid",
  "name": "line",
  "color": "#FFFFFF",
  "box": [0, 0, 1280, 720],
  "mask": {
    "path": "M180 510 C400 140 800 640 1100 240",
    "stroke": 16,
    "cap": "round",
    "trim": {"end":[{"t":0,"v":0},{"t":2,"v":1}]}
  }
}
```

This is a layer fragment. Prefer this construction for exact single-color paths;
use prepared media for textured or soft multi-color artwork.

Where a stroke overlaps itself, the cloud leaves a hole in the overlap, and
`strata preview` does not show it. Split the path where it meets itself into two
shapes, the second with `"blend":"add"`. *measured:* 2026-12-09 on US: an open
loop 36 px wide whose round end lay over its own start drew a white hole there;
the same loop as two shapes joined with `add` drew solid.

`repeat` expands a layer at compile time:

```json
{
  "repeat": {
    "count": 12,
    "step": {"position":[60,0]},
    "stagger": 0.04
  }
}
```

This fragment belongs on a layer. Count is an integer from 1 to 500. Steps add
to position, rotation, scale, opacity, or anchor per copy. `stagger` delays
animation, or the layer itself when nothing is animated. `from` changes the
starting index. Inspect expanded names and timing.

For a track matte, reference a source layer in the same comp by name:
`"matte":{"type":"alpha","source":"matte_shape"}`. Supported types are `alpha`,
`alpha_inverted`, `luma`, and `luma_inverted`. The matte source can be
`"visible":false`. A text matte still needs a valid font.

## Effects

Place effects in a layer's `effects` array. Common compact forms:

```json
[
  {"type":"blur","amount":8,"dimensions":"both","repeat_edge":false},
  {"type":"shadow","color":"#000000","opacity":0.5,"angle":120,"distance":12,"size":8},
  {"type":"glow","color":"#80B4FF","opacity":0.5,"spread":0,"size":12,"range":0.5},
  {"type":"stroke","color":"#FFFFFF","size":3,"position":"inside"},
  {"type":"overlay","color":"#3464AA","blend":"color","opacity":0.3}
]
```

The four styles combine into a layer-styles effect. Style properties animate
through the effect's own `animate`, with a plain number in the property itself;
a keyframe list in the property fails validation:
`{"type":"glow","color":"#80B4FF","opacity":0.5,"size":12,"animate":{"opacity":[{"t":0,"v":0},{"t":1,"v":0.8}]}}`.
`enabled` can also animate. Shadow `knock:false` lets shadow
show under semi-transparent content. Stroke position accepts inside/center/outside.

Raw effects use `name` instead of compact `type`, with actual schema properties.
The raw layer-style name is `styles`. Its
`blending_options:{red,green,blue,opacity}` uses booleans for color channels.
Check the schema for less common blend/effect properties.

Corner pin supports `solid` and `comp` layers. Wrap text or images in a comp
before perspective-warping them. Pin order is upper-left, upper-right,
lower-left, lower-right. See [tracking](advanced.md#tracking-a-surface-or-subject).
Do not assume inner shadow, bevel, satin, or physical lighting exists.
For an authored pin, the compact effect accepts `from` and `to` arrays of four
`[x,y]` points, `crop`, and animation paths such as `to.upper_left`.

### Mesh warp

`{"type":"warp"}` bends a solid, image, video or composition layer through a
bezier patch. Every number can be keyframes:

```json
{"type":"media","name":"flag","src":"./photo.jpg","box":[80,450,400,240],"fit":"fill",
 "effects":[{"type":"warp","wave":{"amplitude":18,"length":260,"speed":0.8,"pin":"left"}}]}
```

| Key | Effect |
|---|---|
| `bend` | Arcs the top and bottom edges by this many pixels at their middle; negative bends down |
| `bulge` | Pushes all four edges out at their middle; negative pinches in |
| `wave` | A travelling wave: `amplitude` px, `length` px (default box width ÷ 1.5), `speed` waves/s (1), `pin` `left` (default), `right` or `none` |
| `points` | Any of the 12 points by name (`top_left_vertex`, `top_left_tangent`, … `left_top_tangent`) as `[x,y]` from the box's top-left, or keyframes of `[x,y]` |

To warp text, put it in a comp the size of its box and warp the composition
layer: on a text layer the warp maps the whole frame, not the text's box, so the
compiler refuses it. A warp draws only on a layer whose box starts at 0,0, so the
compiler moves a warped layer's box to 0,0 and carries the offset in its
transform and mask. `strata preview` draws the layer unwarped, with a note.
*measured:* 2026-12-08 on US: a wave on an image, a bulge on a solid and a bend
on a text comp all drew; with a raw `bezier_warp`, a solid, an image and a comp
whose box started at 60,140 drew nothing, and points on the frame's four corners
drew a text layer unchanged.

## Media and audio layers

Visual media uses local `src` files, embedded during compile:

```json
{
  "type": "video",
  "name": "footage",
  "src": "./clip.mp4",
  "box": [0, 0, 1280, 720],
  "fit": "fill",
  "start": 1,
  "duration": 4,
  "offset_frame": 24
}
```

This fragment assumes a suitable file and source coverage. `fit:"fill"` crops
to cover; `"fit"` preserves the full media inside the box. `offset_frame` is an
integer in composition frames, not seconds. `loop:true` selects looping;
`playback_mode` also supports `cut`, `loop`, and `hold`. Choose deliberately.

Conform source/scene frame rates when needed. At matched fps, require
`trim-in frames + slot frames <= available source frames`. A source that runs out
can hold its last frame. Inspect duration and streams with ffprobe rather than
using the requested generation duration as proof.

Transparent JET files also use a `video` layer:
`{"type":"video","name":"subject","src":"./subject.jet","box":[0,0,1280,720]}`.
Preparation and audio handling are in [media.md](media.md#transparent-video-and-jet).

Audio uses `src`, `start`, `duration`, and `volume` in dB:

```json
{"type":"audio","name":"narration","src":"./voice.wav","start":1,"duration":4,"volume":0}
```

This is a layer fragment. Audio volume is not an animatable channel, and audio
has no source `offset_frame`. Prepare fades, trim-ins, and ducking in the stem.
See [audio preparation](media.md#narration-music-and-audio-preparation) for the
current ducking limitation and mix workflow.

## Examples and validation

Copy an example into the project before adapting it. Text examples expect
`font.ttf` beside the copied scene; supply an appropriate licensed font.

| Example | Mechanic |
|---|---|
| [typewriter.json](../examples/typewriter.json) | Discrete reveal with intermediate hold keys |
| [flip-reveal.json](../examples/flip-reveal.json) | Selected character rotation/reveal |
| [path-reveal.json](../examples/path-reveal.json) | Mask stroke and path trim |
| [group-reveal.json](../examples/group-reveal.json) | Move a sub-comp instance |
| [camera-parallax.json](../examples/camera-parallax.json) | Camera projection and depth |
| [marker-highlight.json](../examples/marker-highlight.json) | Separate marker graphic and text |
| [box-and-card.json](../examples/box-and-card.json) | `shape3d` box and two-sided card under a sweeping light |
| [can-and-camera.json](../examples/can-and-camera.json) | Cylinders that stay correct under a moving camera |
| [procedural-motion.json](../examples/procedural-motion.json) | `follow` with a trail, looping `noise`, seeded `scatter` |
| [physics-drop.json](../examples/physics-drop.json) | Card aimed and settled with text attached; bare text letters collide as their glyphs |
| [physics-break.json](../examples/physics-break.json) | Solid and text shatter on a hit; a blast throws the shards |
| [physics-hang.json](../examples/physics-hang.json) | Tag on a cord, sign on a spring, a jelly with text riding it |
| [particles-confetti.json](../examples/particles-confetti.json) | Confetti bursting from a headline's glyphs and landing on it, as layers |
| [particles-comet.json](../examples/particles-comet.json) | A comet tail riding a path-following layer, as a cached video |
| [timing-comparison.svg](../examples/timing-comparison.svg) | Visual lesson about frame spacing |

These retain their existing proof scope: scene fixtures have offline compile
coverage; that does not prove their final rendered appearance. The marker
construction also has an existing rendered comparison. Inspect each adapted
output rather than treating a fixture as a finished design.

```bash
strata validate scene.json
strata compile scene.json --vasco -o scene.idm
strata preview scene.json --at 1 --wire
```

`--vasco` helps inspect translation into raw values. Unknown compact keys pass
through, then the strict raw schema can reject them. Properties such as `zIndex`,
layer `width`, or a top-level layer `radius` are not substitutes for the documented
forms. For a raw property absent here, inspect `strata schema` and test a small
construction. Runtime/render verification follows [delivery.md](delivery.md).
