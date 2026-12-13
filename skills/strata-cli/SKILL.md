---
name: strata-cli
description: Create, edit, inspect, and render video with the Strata CLI and IDM/VASCO. Use for Strata scene authoring, media generation and editing, talking actors, transparent JET video, and personalized video. Not for the separate cloud briefs API.
---

# Strata CLI

Use Strata to build video from scene JSON and media. It compiles scenes into
Idomoo `.idm` files, renders through Idomoo, and provides tools for generating,
preparing, editing, and checking assets.

## Choose the approach

Start from the requested result and the material already available. Preserve the
user's approved copy, brand, assets, and creative decisions. Resolve ordinary
choices yourself; ask when an unknown materially changes the scope, correctness,
cost, or permission needed.

- Use scene layers for precise text, graphics, layout, and data.
- Use supplied or generated media for photographed subjects, illustration,
  performances, or motion that is better carried by footage.
- Use direct media editing for a trim, join, crop, retime, grade, or audio change.
- Combine these approaches when they help the piece.

Choose the structure, style, pace, and amount of planning that fit the task.
A short edit may need no storyboard. A complex film may benefit from a brief,
reference board, shot plan, or prototype. Use these to resolve uncertainty.
Do not add a fixed number of concepts, shots, layouts, effects, or documents.

## Find the relevant guidance

Read the sections needed for the current operation. The guides are independent
references, not a reading sequence.

| Need | Reference |
|---|---|
| Choose a command, check setup, or understand local/cloud behavior | [Tools](references/tools.md) |
| `strata` is not found here, the login is missing, or the network is blocked: install it yourself | [If strata is not found](references/tools.md#if-strata-is-not-found) |
| Write or edit scene JSON, text, animation, shapes, masks, or groups | [Scenes](references/scenes.md) |
| Type that changes shape as it moves — a variable font's weight, width, tilt or a designer's own axis, animated letter by letter | [Variable fonts](references/variable-fonts.md) |
| Bend, bulge or wave an image, a solid or a comp | [Mesh warp](references/scenes.md#mesh-warp) |
| Generate or edit assets, use references, add speech or music | [Media](references/media.md) |
| Make an actor speak | [Talking actors and dialogue](references/media.md#talking-actors-and-dialogue) |
| Separate a voice from the music and sound under it, in a supplied audio or video | [Separate a voice](references/media.md#separate-a-voice-from-music) |
| Remove a background or use transparent video | [Transparent video and JET](references/media.md#transparent-video-and-jet) |
| Use cameras, 3D objects, drift and paths, physics, particles, shader effects, fx layers, tracking, reactive motion, personalization, tagging, or handoff | [Advanced features](references/advanced.md) |
| Draw an element no layer type can, with code (a rope, a cable or connector, particles with their own rules, a growing line, a simulation) | [fx layers](references/advanced.md#fx-layers) |
| Change how layers look, per pixel (light, glow, warp, refraction, haze, liquid, a texture) | [Shader effects](references/advanced.md#shader-effects) |
| Watch a scene play, export stills to check its output, or look at it with the user in a browser player | [View](references/view.md) |
| Join several scenes into one storyboard with fixed values and parameters, play a scene only for some values (scene logic), then render it with different values | [Storyboards](references/storyboards.md) |
| Validate, render, inspect, or deliver an output | [Delivery](references/delivery.md) |
| Resolve an error or an unexpected result | [Troubleshooting](references/troubleshooting.md) |

These guides ship inside the Strata binary that installed them, so they match
`strata --version`; `strata update` refreshes both. Check `strata <command> --help`
when flags matter. Help is offline. The examples
are starting points for mechanics; adapt their appearance to the task.

## Work with the tools

Inspect inputs before committing to an approach. Keep source files and useful
generated URLs. Build a useful first version, check it, and revise from evidence.
A small technical probe is worthwhile when it can prevent a costly failure.

Use documented scene keys. Strata's compact scene format differs from raw VASCO.
`strata schema` describes the raw format; it does not explain every compiler
shortcut. Validate unfamiliar constructions before using them throughout a scene.
Do not infer support from a familiar After Effects or browser property name.

Use the user's selected workspace (or library) and existing authorization. Cloud generation
and renders can spend budget. Iterate a look with `strata preview scene.json
--at 0.5,2,4.5`: it draws real frames locally, with no upload and no budget
([accuracy and limits](references/tools.md#local-preview)). While iterating,
`strata validate scene.json --at 2,5 --no-shaders` checks and draws in one
pass without waiting for shader bakes, and `strata apply` writes a whole
generated scene in one validated step
([apply](references/scenes.md#apply-a-whole-scene-spec)). Before a render, run
`strata validate scene.json --contrast` and act on what it names
([what it checks](references/delivery.md#choose-the-check)). A render and
`strata review` confirm the final.
The [media guide](references/media.md#files-urls-and-public-hosting) explains the
separate public-hosting boundary. Ordinary scene assets can remain local.

Keep long-running work observable: wait for completion or poll its job/process.
Starting a background process does not complete the task or guarantee a later
agent turn. Retry a failure when there is a reason to expect a different result.

## Judge and finish

Judge creative work against its purpose: what the viewer should understand,
notice, or feel. Choose hierarchy, motion, stillness, and sound in service of
that purpose. A restrained frame, a repeated layout, a hard cut, or silence can
be appropriate. Technical complexity is not a quality measure.

Check the actual requested output. For a rendered scene, run
`strata review out.mp4 --scene scene.json` and inspect the relevant evidence.
Compilation proves structure; it does not prove legibility, motion, or sound.
Review metrics identify things to inspect; they do not decide the creative result.

Fix blocking problems within the authorized scope and budget. Recheck the final
candidate after changes. Deliver the requested files, identify what was verified,
and state any remaining limitation. Never describe an uninspected or incomplete
preview as a finished result.
