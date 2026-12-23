# Choosing and using Strata tools

Use this guide to choose a command, understand its inputs and effects, or check
the environment. For a command's complete current flags, use its `--help`.

## Contents

- [Setup and command help](#setup-and-command-help)
- [Scene tools](#scene-tools)
- [Local preview](#local-preview)
- [Media tools](#media-tools)
- [Inspection and project tools](#inspection-and-project-tools)
- [Account and installation tools](#account-and-installation-tools)

## Setup and command help

```bash
strata version
strata help
strata generate --help
strata render --help
```

Check for an existing installation before installing or updating anything.
The standalone CLI includes its Node runtime and codec. Many video/audio
preparation tools also need `ffmpeg` and `ffprobe` on PATH. Commands report a
missing dependency; install only what the chosen operation needs.

`--help` does not generate media, read credentials, or spend cloud budget.
`--json` requests structured output. Errors go to stderr. With `--json`, `compile`
and `validate` also list their warnings in the JSON's `warnings` array; read it,
because `"ok": true` only means the scene compiled. The main error codes
are 1 for invalid input/compile failure, 2 for a missing file, 3 for authentication,
and 4 for a render timeout; inspect the actual message as well.

Relative output paths follow the command's working directory. Give an explicit
output path when there could be ambiguity, and read the path returned by the
command. Avoid replacing an input with an output accidentally.

### If strata is not found

This skill is only instructions, so loading it does not put the program here.
Some agent environments, such as a Linux sandbox, are separate from the user's
computer: a copy installed there, and its saved login, cannot be used from here.
Fix this yourself, then continue with the request.

1. Check, and note the system:

   ```bash
   command -v strata || ls ~/.local/bin/strata
   uname -sm
   ```

2. Install it for this environment, and tell the user in one line that you are
   doing so. The installer verifies the download's checksum.

   ```bash
   curl -fsSL https://raw.githubusercontent.com/Idomoo-RnD/strata-cli/main/install.sh -o /tmp/strata-install.sh
   STRATA_SKILL=skip STRATA_AUTH=skip bash /tmp/strata-install.sh </dev/null
   export PATH="$HOME/.local/bin:$PATH"
   strata --version
   ```

   Trust `strata --version`, not the installer's exit code: on Alpine the installer
   finishes normally but the binary cannot run (`required file not found`), because
   the Linux builds need glibc. Use a glibc system there. If your shell does not
   keep `PATH` between commands, repeat the export or call `~/.local/bin/strata`.
   Check again in a new session.
3. If a permission or safety check stops the install, do not look for a way around
   it. Ask the user to approve it, naming what it installs and from where, then run
   the same commands. Or ask them to put the build for this system
   (`strata_linux_amd64` or `strata_linux_arm64`, from
   [the releases page](https://github.com/Idomoo-RnD/strata-cli/releases/latest)) in
   a folder you can read, and copy it out, because a shared folder can refuse to run
   programs:

   ```bash
   mkdir -p ~/.local/bin && install -m 755 <folder>/strata_linux_amd64 ~/.local/bin/strata
   strata engine install   # optional; without it matte and separate run slower
   ```

4. Log in only when the work needs the cloud. Scene editing, `validate`, `compile`
   and `preview` need no login, so start on those while waiting. Run
   `strata auth status`; if it exits 3 with "Not authenticated", ask the user to set
   `IDOMOO_ACCOUNT_ID` and `IDOMOO_SECRET_KEY`. Without a terminal, `strata auth login`
   needs `--account` and `--token`. Never print the secret key. Commands share one
   sign-in, renewed before it ends, so running several at once is fine.
5. Read a network failure as a network failure. `network error (EAI_AGAIN)`,
   `fetch failed` and `Could not resolve host` mean the environment blocks the
   address, even when the line reads "Credentials … were rejected: fetch failed":
   do not ask for a new key. Keep working locally and ask the user to allow what the
   work needs:

   | Work | Addresses |
   |---|---|
   | Install, update | `raw.githubusercontent.com`, `github.com`, `release-assets.githubusercontent.com` |
   | Login, render | `usa-api.idomoo.com` |
   | Generate media | `api-ai.idomoo.com` |
   | Public upload | `r5obbm6h71.execute-api.us-east-1.amazonaws.com`, `s3.amazonaws.com`, `t.idomoo.com` |
   | First `matte` or `separate` (model download) | `github.com`, `release-assets.githubusercontent.com`; also `cdn.jsdelivr.net` without the native engine |

*measured:* in clean Ubuntu 24.04 and 22.04 x86_64 containers, as a user with no
terminal, these commands installed the binary and native engine (51 s on 24.04).
With the network removed, `validate` and `preview` still ran, and `auth status` and
`auth login` printed the failure quoted in step 5. A binary in a `noexec` folder
failed with `Permission denied` (exit 126) and ran once copied. The arm64 build was
not tried this way.

## Scene tools

Commands in the tables omit the `strata` prefix for readability.

| Command | Use it for | Input → output | Effects and limits |
|---|---|---|---|
| `init scene.json` | Start a compact scene | Defaults → scene JSON | Local file creation |
| `add --list` / `add <block> scene.json` | Discover or insert reusable groups | Block → scene layers/comps | Local; insertion changes the scene and makes names unique |
| `math <kind> scene.json …` | 3D objects (`box`, `card`, `cylinder`), `light`, `noise`, `scatter`, `follow` | Scene plus `--name` (objects) or `--layer` (motion), and the kind's flags → one short block | Local; written only if the scene still compiles; `math --list`, `math <kind> --help` lists every input |
| `particles <preset> scene.json --name N …` | Sparks, embers, snow, rain, confetti, smoke, bubbles, stars, dust, comet, assemble | Scene, a name, and flags overriding the preset → one `particles` layer | Local; written only if the scene still compiles; `particles --list`, `particles <preset> --help` lists every input |
| `physics <kind> scene.json …` | `world`, `body`, `hang`, `attach`, `kick`, `blast`, `wind`, `shatter`, `jelly` | Scene plus `--layer` (body kinds) or `--t` (events), and the kind's flags → the `physics` block or a layer's `body` | Local; re-simulated every compile; `physics --list`, `physics <kind> --help` lists every input |
| `chart bars --data data.json --box x,y,w,h` | Build exact data graphics | Numeric data → animated layers | Local; line/donut have different inputs; geometry is created at author time |
| `validate scene.json` | Check syntax and asset problems | Scene → errors and warnings | Local; passing is not visual proof |
| `glyphs font.ttf "copy"` | Check a font against exact copy | Font/text → missing characters | Local; `glyphs scene.json` checks the scene |
| `preview scene.json --at 0.5,2,4.5` | Iterate a look on real frames before rendering | Scene/IDM → PNG or contact sheet | Local, no upload, max 720p; close to the cloud, not the final proof ([Local preview](#local-preview)) |
| `studio scene.json` | Let a person edit layout visually | Scene → saved guide JSON | Local browser server; interactive, so use when user participation helps |
| `compile scene.json -o out.idm` | Make an Idomoo scene file | Compact JSON/assets → IDM | Local; embeds assets and records scene history; alias `build` |
| `render scene.json --workspace <id> --session-id <id> -o out.mp4` | Produce the video; its frames are the real rendered check | Scene/IDM → MP4, poster JPG, and URLs | Cloud; sent as a Lucas Pro render with the session id (`0000000000` without one); uploads each version into a workspace folder, renders, and spends budget ([where scenes are uploaded](delivery.md#where-scenes-are-uploaded)) |

Use [scenes.md](scenes.md) for authoring and [delivery.md](delivery.md) for
preflight and final checks.

## Local preview

`strata preview scene.json --at 2.4` draws a frame on this machine: text, media,
JET, blend modes, masks, effects, 3D cameras and motion blur, with no upload and
no budget. Several times (`--at 0.5,2,4.5`) tile into one contact sheet.
`--strip --from 1 --to 10 --every 1` lays up to 10 frames into one 1920x1080
film strip to read the motion across a shot; `--strip` alone spans the whole
scene in 10 frames.
`--audio` adds the scene's own audio to the strip: each frame shares a numbered
cell with the audio of its time slice (loudness with beat ticks, where each sound
layer starts, a spectrogram), an overview names every sound on one time axis,
and the output lists each sound with its start time. `--pages` splits it into
pages a model sees at full size: an overview, then two frames per page. Use it
to check sound against picture before a render. *measured:* on a 9-layer scene
the preview mix matched the cloud render's audio, loudness envelope r 0.999 at
zero lag and level within 0.03 dB.
`--wire` lays the layout boxes, mask outlines and safe lines over the pixels;
`--grid` adds the 12 columns. It reads a scene JSON or an `.idm` (`--wire` needs
the JSON). Frames are capped at 1280x720; `--comp name` draws one sub-comp.

*measured:* against cloud renders, 378 frames at full size differed by a mean of
2.2 and at most 4.9 on the 0–255 scale; 13 frames of 1080p scenes drawn at the
720p cap, mean 3.7, max 5.6. A frame took a median 0.4 s (90th percentile 7 s,
with heavy blur or long media).

### Check and look in one pass

- `strata validate scene.json --at 2.4,5,12` runs every check and draws those
  frames from the same compile; `preview --validate` does the same from the
  preview side.
- `--no-shaders` (alias `--draft`) on `validate` and `preview` checks structure, timing, text positions and warnings
  without baking shader or fx layers that are not cached yet. Those layers are
  left out of the frames, and the output names them. A bake that is already
  cached is still used. `render` and `compile` always bake.
- `--timings` prints where the time went: compile, schema,
  checks, encoding, fetching remote media, drawing, and each bake with its frames, size, workers and cache hit
  or miss. `--json` always includes it as `"timings"`.

*measured:* validating a 640x360, 48-frame scene with an unbaked `rays` shader
took 26.8 s (25.5 s of it the bake) and 1.7 s with `--no-shaders` (source
checkout).

Its warnings name what the engine draws differently from the scene: the
[styled-span](scenes.md#styled-spans) treatments that do not render, media and comp
colour tint (ignored), and an [animated solid colour](scenes.md#animation) (held at
its static colour). Use preview to iterate; confirm the final with `render` and `review`, which also cover motion,
audio and the cloud exporter.

## Media tools

| Command | Use it for | Input → output | Effects and limits |
|---|---|---|---|
| `generate image` | Create a still from a prompt/references | Text/images → image | Cloud; local image references and URLs supported |
| `edit image` | Revise an existing image | Source/change → image | Cloud; inspect unintended changes too |
| `generate video` | Create footage or a performance | Prompt/frames/references → clip | Cloud; input modes cannot all be combined |
| `generate fastvideo` | Quick image-to-video, with `--model` to pick the engine (e.g. `heygen-video-1`) | One image URL/motion prompt → clip | Cloud; different capabilities from `generate video` |
| `generate avatar` | Animate a presenter from one image and speech | Image URL/audio URL → talking clip | Cloud; the source image controls framing |
| `generate voices` | Find a narration voice | Optional search → voice IDs | Cloud |
| `generate narration` | Produce speech from exact text | Script/voice ID → audio | Cloud; inspect actual duration and pronunciation |
| `generate music` | Produce a music bed or sound effect | Prompt/duration → audio | Cloud; inspect usable length and ending |
| `captions` | Transcribe speech with segment timing | Audio/video → cues/SRT | Cloud; some inputs require public re-hosting |
| `upload` | Publish an approved input that needs a URL | File → hosted URL | Public, permanent hosting; see the media policy; alias `host` |
| `sketch` | Create a visual reference for generation | Pen spec → PNG; camera plan → MP4 | Local; animatic encoding needs ffmpeg |
| `matte` | Extract a person or character from footage | Video → transparent JET | Local inference; first use may download model/runtime |
| `jet` | Encode transparent video | RGBA frames/keyed video → JET | Local; video decoding needs ffmpeg |
| `path` | Create a rendered path overlay | SVG → JET | Local; use scene mask strokes for exact solid-color line work |
| `track` | Follow a point or planar surface | Video → position/corner-pin data | Local; ffmpeg; inspect drift and occlusion |
| `beats` | Measure onsets and audio envelopes | Audio → analysis JSON | Local; ffmpeg; not speech alignment |
| `retime` | Apply a speed change/ramp | Video/ramp → video | Local; ffmpeg; changes picture/audio timing |
| `grade` | Grade or color-match footage | Video/look/reference → video | Local; ffmpeg; inspect the resulting colors |

All `generate` rows are subcommands of one parent command. Start with the relevant
section of [media.md](media.md), especially for
[talking actors](media.md#talking-actors-and-dialogue) and
[JET overlays](media.md#transparent-video-and-jet).
Direct trim/join/crop/mix operations use ffmpeg; Strata does not provide a
separate command for every editing operation.

## Inspection and project tools

| Command | Use it for | Input → output | Effects and limits |
|---|---|---|---|
| `inspect` | Understand or extract an existing IDM | IDM → baked VASCO/assets | Local; extraction writes files |
| `repack` | Encode edited baked VASCO | VASCO/assets → IDM | Local; not the compact scene authoring path |
| `schema` | Inspect valid raw VASCO properties | Codec → schema JSON | Local; compact shortcuts are separate |
| `review` | Find timing, motion, legibility, or audio issues | MP4/optional scene → report and frame strips | Local; ffmpeg; evidence needs interpretation |
| `deconstruct` | Analyze a reference clip | MP4 → measured diagnostic data | Local; ffmpeg; measurements are not universal style targets |
| `brief init` | Keep requirements and decisions across work | Request/preferences → brief file | Local; optional planning aid; `--force` overwrites |
| `route` | Look up references for a brief | Brief/phase/features → paths | Local; paths refer to that CLI version's bundled documentation |
| `prefs list/set/unset` | Reuse recurring project preferences | Key/value → stored preference | Local; writes under the Strata home on set/unset |
| `recipe list/save/use` | Reuse approved project decisions | Project → reusable recipe/project files | Local; inspect help for arguments; not an approval transfer |
| `versions scene.json` | Inspect recorded scene history | Scene → version list | Local |
| `revert scene.json --to 1 -o restored.json` | Recover an earlier scene | Version → scene file | Local; `-o` keeps the current file separate |

Use the links in this skill for its references. It is not necessary to run
`route` at every phase or read every matching genre. Stored preferences avoid
repeat questions but do not grant new publication or spending permission.

For an existing `.idm`, first determine whether its original scene JSON is
available. Editing the source keeps its keyframes and authoring structure;
unpacked VASCO contains baked values. See
[round trips](advanced.md#existing-idm-files-and-raw-vasco).

## Account and installation tools

| Command | Purpose | What it changes |
|---|---|---|
| `auth status/login` | Check or configure Idomoo access | Login writes credentials; status can contact the service |
| `workspace list/folders` | Find the workspace and folder scenes are uploaded into | Read-only |
| `scene upload file` | Upload a scene into a workspace folder without rendering; prints its scene id | Cloud; same destination and cache as `render` |
| `library list/create` | Find or create a render destination (each library has a workspace) | Cloud; use the user's selected destination |
| `skill install/refresh` | Install the CLI's bundled skill | Rewrites managed agent skill folders and prunes old content |
| `update` | Update an installed standalone binary | Network; replaces executable and refreshes installed skills |
| `uninstall` | Remove the CLI installation | Destructive installation cleanup |
| `version` | Print the CLI version | Read-only |
| `help` | Print usage | Read-only |

These commands are available when the task needs them; creating a video is not
an instruction to change the user's installation. Where `strata` is missing, see
[If strata is not found](#if-strata-is-not-found). Keep project notes outside a
managed installed skill directory.

The upload destination can come from `--workspace` or `STRATA_WORKSPACE`, an
explicit `--library`, project `.idm-library`, or a recorded preference. Reuse
the existing choice. If none exists, resolve it before a cloud render.
