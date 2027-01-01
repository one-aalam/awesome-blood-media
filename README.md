# Awesome Blood Media [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> What people are making with [Blood](https://blood-lang.org) in 3D, 2D, animation, film, video and sound: the tools, the finished work, and what everyone is learning along the way.

Blood is a programming language from [Anomaly](https://anoma.ly), first released on 22 December 2026. Three days later came [Bloodshot](https://github.com/anomalyco/bloodshot), a film studio where the film is a program. This page follows what happened next.

It covers **pictures, motion and sound only**. For everything else written in Blood, see the [general lists](#looking-for-something-else).

**Before you build on any of this:** Blood is early pre-alpha, and nearly everything here is days old. Expect breakage between compiler releases. Speed claims come from the people who made them unless the entry says otherwise. An entry here is not an endorsement or a security review. _Last updated 31 December 2026._

## Contents

- [Start here](#start-here)
- [Watch](#watch)
- [Film studios and path tracers](#film-studios-and-path-tracers)
- [3D modelling and scenes](#3d-modelling-and-scenes)
- [Video and motion graphics from code](#video-and-motion-graphics-from-code)
- [Video editing and live production](#video-editing-and-live-production)
- [Screen recording and product demos](#screen-recording-and-product-demos)
- [2D, images and type](#2d-images-and-type)
- [Music and sound](#music-and-sound)
- [Audio-reactive visuals](#audio-reactive-visuals)
- [Engines and real-time 3D](#engines-and-real-time-3d)
- [Building blocks](#building-blocks)
- [Learn](#learn)
- [What people have found out](#what-people-have-found-out)
- [Field log](#field-log)
- [Looking for something else?](#looking-for-something-else)
- [Contributing](#contributing)

## Start here

| You want to | Try |
| --- | --- |
| Make a path-traced 3D film | [Bloodshot](https://github.com/anomalyco/bloodshot), with its [first-film guide](https://github.com/anomalyco/bloodshot/blob/HEAD/skills/bloodshot/references/first-film.md) |
| Turn HTML and CSS animation into video | [bloodmotion](https://github.com/bikinmotion/bloodmotion) |
| Move over from Remotion | [Scar](https://github.com/OxFrancesco/scar) |
| Have an agent model a solid object | [bloody3d](https://github.com/sylvanismm/bloody3d) |
| Record a polished product demo | [clot](https://github.com/isthisben/clot) or [Screenplay](https://github.com/kevmok/screenplay) |
| Write music as code | [Retake](https://github.com/nodetool-ai/retake) or [Ichor](https://github.com/G9Pedro/ichor-audio) |
| Draw on the GPU yourself | [bgpu](https://github.com/Joseluk/bgpu) |

## Watch

Finished pieces first, because they show the state of things faster than any feature list. ⚡ means flashing lights.

### With source

- [Bo and the Long Night](https://alexop.dev/posts/bloodshot-animated-film-in-code/) - A 4 min 50 s animated short in 40 shots, made with Bloodshot by Alexander Opalic. The write-up explains how.
- [The Last Elevator](https://github.com/Adolanium/the-last-elevator) - 45 seconds about a man, a red button and a cup of coffee, drawn by its own path tracer.
- [Dead Water](https://github.com/digiland/dead-water) ⚡ - A 61-second action trailer that your own graphics card can draw live in a web page. No footage, model files or samples.
- [Nacre](https://github.com/saiashirwad/bskyweek) - A one-minute Bloodshot film: a pressure vessel descends into an alien ocean.
- [Neon Paris](https://github.com/dirien/neon-paris) ⚡ - A single-take, one-minute drone flight through Paris in 2089.
- [Heaven Seven in Blood](https://github.com/NikhilVerma/heaven-7-blood) - The engine of the classic demoscene piece rebuilt for the Mac and the browser. [Watch in the browser](https://nikhil-verma.com/heaven-7/).
- [0 errors. 1 bite.](https://github.com/Yuozas/zero-errors-one-bite) - A short vampire animation rendered by a Blood program.
- [Floki showcase](https://github.com/nakafaai/floki/blob/HEAD/docs/showcase.md) - Ink Harbor and Emulsion Rescue, procedural shots with 4K downloads.

### On X

- [BLOOD](https://x.com/kitlangton/status/2135472599459320165) - Kit Langton's 3 min 43 s launch film, the one that started it.
- [BLOODSHOT](https://x.com/kitlangton/status/2136585468942893119) - The studio's own launch film.
- [Bloodshot with physically modelled instruments](https://x.com/blood_lang/status/2138436087542608118) - The official account's latest sound experiment.
- [6.7 million particles](https://x.com/mktpavlenko/status/2135665407130239144) ⚡ - Mykyta Pavlenko's fluid, light, camera and sound from one program, rendered on a MacBook without the GPU.
- [An unofficial launch video](https://x.com/fayequepeerzade/status/2136139333539405883) - Fayeque Peerzade's 3D piece, made before Bloodshot was out. The drums are Blood too.
- [Pendulum wave](https://x.com/aravmdn/status/2136855328603926644) - Ten path-traced seconds of chrome and glass in 279 lines.
- [The anatomy of a 3D wave](https://x.com/kylemclaren/status/2137600064168083528) - Kyle McLaren explains his surfing-game wave with a Bloodshot film.
- [A short film from a voice note](https://x.com/itsjack/status/2138287311708148001) - Jack's one-minute film, written by Claude and rendered in Bloodshot with no video model.
- [Für Elise, in many genres](https://x.com/mgeorgi/status/2136879176174936132) - Matthias Georgi has Claude rework Beethoven in pure code.
- [Shrike diorama](https://x.com/gordon_hatusupy/status/2136160687252767054) - Gordon Hatusupy's 3D scene, rebuilt in Blood and shown on video.

### Small enough to play

- [Last Drop](https://x.com/rohit3a/status/2135514191792574940) - Three bosses, a soundtrack and a 3D arena in 52 KB.
- [DOUDOU](https://github.com/ISMAROS130/doudou) - A Paris street shooter with falling teddy bears, in a single HTML file of about 100 KB.
- [Santa vs Everybody](https://github.com/nathanqueme/santa-vs-everybody) - A 3D boxing brawl for desktop and phone. [Play](https://santa-vs-everybody.vercel.app).
- [Bloodless Shave](https://github.com/ananjaemin/bloodless-shave) - A 3D shaving game. [Play](https://ananjaemin.github.io/bloodless-shave/).
- [Ring Blood](https://github.com/nullinstinct/ring-blood) - An early rhythm game for the browser. [Play](https://nullinstinct.github.io/ring-blood/).

## Film studios and path tracers

- [Bloodshot](https://github.com/anomalyco/bloodshot) - Anomaly's code-first film studio: modelling, path tracing, simulation, motion graphics, compositing, editing and sound. Best on Apple silicon; Windows is experimental.
- [Bloodshot Windows Port](https://github.com/greenman9909-cmd/Bloodshot-Windows-Port) - A fork focused on GPU tracing for Windows, with checks against the CPU result.
- [bloodshot-studio](https://github.com/sohan-a11y/bloodshot-studio) - Renders Bloodshot films in the cloud through GitHub Actions.
- [Retina](https://github.com/BenGFly/retina) - A path tracer for animated films using Vulkan hardware ray tracing, with fur, skin, cloth and glass.
- [Floki](https://github.com/nakafaai/floki) - Reproducible procedural shots, with picture and sound on one clock and a choice of film stock.
- [Bloodmoon](https://github.com/Tanaboonnnnn/bloodmoon) - A physically based path tracer from scene files to PNG, all in Blood.
- [Blood Studios](https://github.com/nearbycoder/blood-studios) - Turns a topic, script or storyboard into an animated short you can still edit. Linux.

## 3D modelling and scenes

- [bloody3d](https://github.com/sylvanismm/bloody3d) - A short script in; a solid model, its measurements and a rendered picture out. Exports GLB and STL.
- [Sculptis](https://github.com/QromaDigital/sculptis) - Modelling and rendering for scripts and agents, as one Windows program or in the browser.
- [Skit](https://github.com/twister8989/skit-studio) - A local modelling and animation studio, with an offline browser version.
- [Blood Forge](https://github.com/esshka/blood-forge) - Build, pose and animate 3D characters from code.
- [Scalpta](https://github.com/jhsu/scalpta) - Headless modelling with watertightness checks and dimensioned drawings.
- [Sanguine](https://github.com/PlunderStruck/sanguine) - Turns a few lines of text into a solid model.
- [blood-solid](https://github.com/jamesward/blood-solid) - Shapes as code for 3D printing, exported as STL or 3MF.
- [BloodSpatial](https://github.com/Skeegan123/bloodspatial) - Reconstructs scenes from photos or 360° video and trains Gaussian splats locally.
- [blood-blender](https://github.com/lassejlv/blood-blender) - A port of Blender 5.3.1 that counts a feature as done only when it matches the original. It reported 65.5% on 26 December.
- [Blender-Blood](https://github.com/codejunkie99/blender-blood) - A separate, leaner 3D suite that reads `.blend` files.
- [bob-blood](https://github.com/taokeqin/bob-blood) - An independent Blood rewrite of the Bob 3D engine.
- [Exploded axonometrics](https://github.com/erigsml/axonometria-explotada) - Animates a building coming apart and back together from its plans. In Spanish.

## Video and motion graphics from code

- [bloodmotion](https://github.com/bikinmotion/bloodmotion) - Renders HTML, CSS, SVG, canvas, WebGL and GSAP to MP4, WebM, MOV or GIF, without a browser or GPU.
- [bloodframes](https://github.com/withabdul/bloodframes) - Write a film as one HTML file, with GSAP or three.js if you like.
- [bloodyframes](https://github.com/tuancookiez-hub/bloodyframes) - A function returns the picture for each frame; you get an MP4 with sound, live preview and an editor.
- [Scar](https://github.com/OxFrancesco/scar) - A Remotion port with its own HTML, CSS and SVG layout. Previously called Blotion.
- [Arteria](https://github.com/regueiroangel/arteria) - One JSON file in, one MP4 out, with a check for clipped or covered text.
- [BloodyMary](https://github.com/seed-blocks/BloodyMary) - Character animation and rigging engine: an agent writes a JSON scene with characters, type and sound, and gets a video and a list of faults in the movement. macOS on Apple silicon, Windows, Linux.
- [bframes](https://github.com/DECRUX9812/bframes) - Programmatic video in the spirit of fframes.
- [ffrblood](https://github.com/yadieldanger/ffrblood) - Keyframes, springs and SVG scenes, drawn on the CPU.
- [Hema](https://github.com/GNTI-X/hema) - Programmatic video with whiteboard scenes, 3D characters and motion graphics.
- [meshframe](https://github.com/tripplyons/meshframe) - Edits video and vector animation from the command line.
- [Vessel](https://github.com/mubarakmarafa/vessel) - A node editor that turns audio, typing or agent activity into motion graphics. Apple silicon.
- [Bloodink](https://github.com/Sheraff/bloodink) - Turns SVGs with their own timeline into GIFs and MP4s.
- [Bloddie](https://github.com/slawekkolodziej/bloddie) - Makes Lottie and Rive animations lighter at build time, often down to plain CSS.
- [Bloodcut](https://github.com/amrixahmad/bloodcut) - Turns a folder of HTML scenes into an MP4 without FFmpeg.
- [blood-motion](https://github.com/alexanderop/blood-motion) - An agent skill for animated explainers that starts from a working film.

## Video editing and live production

- [Bloodline](https://github.com/iway1/bloodline) - A Mac editor where any block on the timeline can be a script that reloads as you save.
- [Crimson](https://github.com/designxdevelop/dxd-crimson) - Direct a 3D scene, cut footage and mix sound on one timeline, by hand or with an agent.
- [Zonda](https://github.com/nicolasLuduena/zonda) - A non-destructive media composition workspace with an exact timeline.
- [Sakuei](https://github.com/dave-patrick/sakuei) - An agent-assisted studio for films and montages.
- [Splicenote](https://github.com/tarunravi/splicenote) - Trims a movie and pins review notes to frames. Apple silicon.
- [Blood video editor](https://github.com/Revaycolizer/blood-video-editor) - A small MP4 trimmer for Linux.
- [FreeMix](https://github.com/shixzie/freemix) - A live production system aiming at the feature set of vMix.
- [Bloody-OBS](https://github.com/Deikus-LXXVII/Bloody-OBS) - Streaming and recording for macOS and Windows, working towards OBS Studio's features.
- [AnimeUp](https://github.com/Ada9digit/AnimeUp) - Upscales anime video on your own computer.
- [deadframes](https://github.com/beausterling/deadframes) - Finds old render frames filling up your disk. It never deletes them for you.

## Screen recording and product demos

- [clot](https://github.com/isthisben/clot) - A native screen studio with click zooms, for people and agents. macOS, with Linux and Windows from source.
- [Bloodcast](https://github.com/alexeira/bloodcast) - Turns bursts of clicks into zooms that follow the pointer. macOS, Windows and Linux.
- [ScreenFast](https://github.com/diegral1/screenfast) - A local editor for software demos.
- [Redframe](https://github.com/daniel-black/redframe) - A screen recorder, video editor and screenshot tool for macOS.
- [Bloodscreen](https://github.com/tuancookiez-hub/bloodscreen) - A recorder and editor for Windows 11.
- [Screenplay](https://github.com/kevmok/screenplay) - Your coding agent records the demo; cursor, ripples and zooms are added afterwards.
- [Lens](https://github.com/AksharP5/lens) - A camera director for scripted demos that picks its own shots.
- [Cinema](https://github.com/AksharP5/cinema) - Records a web app as layers, so you can change camera moves and even the theme later.
- [Reelterm](https://github.com/AksharP5/reelterm) - Records a terminal session as text; choose the font, camera and resolution at render time.

## 2D, images and type

### Drawing and design

- [Bediz](https://github.com/code-a-man/bediz) - A 2D engine with the Canvas API for Node.js, for charts, thumbnails and cards.
- [sumi](https://github.com/andresperezl/sumi) - Raster and vector design tools for agents: logos, posters, type and animation. Linux.
- [blooddesign](https://github.com/anything-that-has-blood/blooddesign) - A design canvas you share with an AI model, with real layers on both sides.
- [Vampire](https://github.com/jeffreylean/vampire) - An infinite browser canvas for notes, arrows, handwriting and pictures.
- [claude-paint in Blood](https://github.com/aliceisjustplaying/claude-paint-blood) - Two engines of the claude-paint project, ported from Rust.
- [platelet](https://github.com/corasan/platelet) - Pixel-art sprites from a text file, in eight directions and every pose.

### Photo and image processing

- [Hemolumen](https://github.com/Daniyaalbeg/hemolumen) - A RAW photo editor for the Mac.
- [Optic](https://github.com/OneNoted/blood-optic) - A private in-browser photo editor and a command-line image tool.
- [Heme](https://github.com/DuoSRX/heme) - A streaming image engine with 15 codecs, all in safe Blood.
- [BloodCV](https://github.com/zeyadhost/bloodcv) - An OpenCV port in progress.
- [Kontur](https://github.com/mikkelkrogsholm/kontur) - Traces PNG, JPG and WebP into editable SVG in the browser.
- [Pincher](https://github.com/40verse/pincher) - Pictures to SVG, with colours you can change.
- [blood-vtracer](https://github.com/tedin7/blood-vtracer) - Traces contours to SVG or to DXF for cutting and CAD.

### Type, icons and interface

- [Type-0](https://github.com/CassiusKiani/type-0) - A typeface where every outline, kerning pair and font file comes from Blood code.
- [leet-blood](https://github.com/theleetlabs/leet-blood) - A horror title font that drips.
- [Blood Icons](https://github.com/decocereus/blood-icons) - More than 2,200 animated SVG icons with no JavaScript.
- [PoraUI](https://github.com/Porabuild/BloodHeroUI) - Native interface components, launched as BloodHeroUI.
- [blood-liquid-glass](https://github.com/ExtraBinoss/blood-liquid-glass) - Refractive glass for native and web interfaces.

## Music and sound

### Studios and composition

- [Retake](https://github.com/nodetool-ai/retake) - Your agent writes each song as a program, singing included; you listen and mark what to change. No samples.
- [Ichor](https://github.com/G9Pedro/ichor-audio) - Write a piece as text and hear it from modelled strings, brass and drums in a hall.
- [Veinwave](https://github.com/anshuishere/veinwave) - Scriptable production from composition to mastering, with a branching edit history.
- [Soundloop](https://github.com/raufimusaddiq/soundloop) - A headless recording studio for agents.
- [AudioCode](https://github.com/ergunsh/audiocode) - Tracks written in TypeScript and played by a Blood engine.
- [blood-audio](https://github.com/machillef/blood-audio) - Sound effects, layering and mixing from the command line or MCP.
- [Cadence](https://github.com/wblazer/cadence) - Audio recording, MIDI and mixing for Linux.
- [CrimSound](https://github.com/on-par/crimsound) - A multitrack recorder and MIDI sequencer for macOS.
- [Flodium](https://github.com/utopictown/flodium) - A music workstation in the browser.
- [stem](https://github.com/cephalization/stem) - A multiplayer workstation for making music with friends. macOS, experimental.
- [BloodScore](https://github.com/benclmnt/BloodScore) - Music notation, aimed at replacing MuseScore 4.

### Instruments, voices and plugins

- [VICE-86](https://github.com/FarhanH141/vice-86) - An 80s polysynth and drum machine in the browser, with a 3D night drive behind it. [Play](https://vice-86-mocha.vercel.app).
- [SpaceLab](https://github.com/zerosize-audio/spacelab) - A patchable modular synth modelled on the Buchla Skylab.
- [Vavrik](https://github.com/yakikotori/vavrik) - A turquoise frog whose singing voice is computed from equations, with no recordings or trained model.
- [MUD](https://github.com/Mergemat/mud) - Describe an effect or instrument; your agent builds it as a VST3 or Audio Unit.
- [Bloodcurdling](https://github.com/AfkaraLP/bloodcurdling) - A framework for audio effects and virtual instruments.
- [blood-clap](https://github.com/gmlewis/blood-clap) - CLAP synthesizer plugins and desktop music tools.

## Audio-reactive visuals

- [Blood Rave](https://github.com/itsjkb/blood-rave) - A live VJ instrument for macOS with 3D worlds and an Xbox controller mode.
- [BloodManJam](https://github.com/mateussfernandess/BloodManJam) ⚡ - A dancer made of liquid blood follows whatever your PC is playing. Windows; interface in Portuguese.
- [Bloody Hopalong](https://github.com/Aditeya/bloody-hopalong) - Real-time Hopalong orbits.
- [sanguina](https://github.com/ismaelosuna7824/sanguina) - Live wallpapers from video, shaders and Live2D, for macOS and Windows.
- [Serum](https://github.com/NovusEdge/serum) - Looping WGSL shaders for backgrounds.

## Engines and real-time 3D

- [Fletch](https://github.com/jonathanperis/fletch) - 2D and 3D engine with raylib-style ergonomics and the same simulation on every platform.
- [SGL for Blood](https://github.com/stevepryde/sgl-blood) - Steve Pryde's modular game libraries, for native and WebGPU.
- [Mycelium](https://github.com/stevepryde/mycelium-blood) - An agent-first engine built on SGL.
- [Systole](https://github.com/gensprite-org/systole) - A small engine for coding agents: JSON scenes, ordinary Blood, everything checkable by command.
- [Aionios](https://github.com/CharlExMachina/aionios-engine) - Replays a run bit for bit, or renders it as an HDR movie.
- [BloodEngine](https://github.com/virajshoor/bloodengine) - Godot-inspired 2D and 3D for macOS and Windows.
- [Blood 3D](https://github.com/machillef/blood-3d) - A browser engine that builds your game into one offline HTML file.
- [three.blood](https://github.com/smuhammathassan/blood-three) - A module-by-module port of three.js that keeps its names.
- [blood.3d](https://github.com/juanpimg/blood.3d) - Real-time 3D modelled on three.js. Documentation in Spanish.
- [saucer](https://github.com/archodev/saucer) - A small real-time engine for Apple GPUs.
- [Basalt](https://github.com/osfv/basalt) - 3D terrain drawn on the CPU.
- [Bloody Voxel Engine](https://github.com/kruumy/bloody-voxel-engine) - Data-driven voxel games.
- [Blood XR](https://github.com/nearbycoder/blood-xr) - 3D games and sites for Meta Quest and Android XR browsers.
- [raylib-blood](https://github.com/spinualexandru/raylib-blood) - A port of raylib for Linux desktops.
- [godot-blood](https://github.com/rayonx/godot-blood) and [gdblood](https://github.com/Den1zzDev/gdblood) - Two takes on writing Godot 4 games in Blood.

## Building blocks

### Graphics and geometry

- [bgpu](https://github.com/Joseluk/bgpu) - wgpu brought to Blood: one API for desktop GPUs and the browser.
- [bbox3d](https://github.com/Joseluk/bbox3d) - 3D rigid-body physics reworked from Box3D.
- [BloodWarp](https://github.com/sendilkumarn/blood-warp) - Differentiable physics, particles and cloth, modelled on NVIDIA Warp.
- [Deluge](https://github.com/orderandchaos-mkII/deluge-blood) - 3D liquid simulation with a ray-traced surface.
- [bmeshopt](https://github.com/Joseluk/bmeshopt) and [blood-meshoptimizer](https://github.com/lassenordahl/blood-meshoptimizer) - Two versions of meshoptimizer.
- [bloodvh](https://github.com/lassenordahl/bloodvh) - Ray casts and collision tests on triangle meshes.
- [blood-gltf](https://github.com/yusakman/blood-gltf) - Reads glTF 2.0 and GLB files.
- [blood-qbsp](https://github.com/gsimone/blood-qbsp) - Compiles Quake maps.
- [blood-font-raster](https://github.com/adonm/blood-font-raster) - Draws glyphs from TrueType, OpenType and WOFF fonts.
- [bloodmagic](https://github.com/voidfab/bloodmagic) - A large collection of libraries for interfaces, graphics, audio and maps.

### Video and audio

- [Angiogram](https://github.com/sithtoast/angiogram) - Decodes and encodes H.264, HEVC and AV1, finding the video chip by itself.
- [h264.blood](https://github.com/rvben/h264.blood) - An H.264 decoder with no dependencies.
- [transfuse](https://github.com/oglassdev/transfuse) - An FFmpeg-style experiment for raw H.264 and HEVC, checked against FFmpeg.
- [blood-media](https://github.com/mweinbach/blood-media) - A clean-room take on FFmpeg's stack. Check which formats work before relying on it.
- [baudio](https://github.com/Joseluk/baudio) - Audio mixing for games.
- [librosa for Blood](https://github.com/my-name-is-yu/librosa-blood) - The Python audio analysis library, ported.
- [blood-audio-metadata](https://github.com/milesegan/blood-audio-metadata) - Reads and writes audio tags.

## Learn

### Guides

- [Your first Bloodshot film](https://github.com/anomalyco/bloodshot/blob/HEAD/skills/bloodshot/references/first-film.md) - The official lessons, from a 2.5-second starter to a lit 3D cup.
- [Bloodshot example films](https://github.com/anomalyco/bloodshot/blob/HEAD/docs/films.md) - Commands to build, check and render each one.
- [Bloodshot agent skill](https://github.com/anomalyco/bloodshot/blob/HEAD/skills/bloodshot/SKILL.md) - What to give your coding agent before it writes a frame.
- [Blood guides](https://github.com/anomalyco/blood/blob/HEAD/docs/guide/README.md) - The language itself.

### Articles

- [I made an animated film with Bloodshot, and everything is code](https://alexop.dev/posts/bloodshot-animated-film-in-code/) - Alexander Opalic, 30 December.
- [Making films in code with Bloodshot and Codex](https://news.sulat.com/2026/12/26/bloodshot/) - JP Caparas, 26 December. Hands-on, including a machine with no graphics card.
- [Bloodshot: write a film in code, not in five apps](https://aiyoucanuse.substack.com/p/bloodshot-write-a-film-in-code-not) - A short overview with a five-minute trial.

### Videos

- [Blood & Bloodshot for beginners](https://www.youtube.com/watch?v=V-ZUPuHu5Y4) - Can you make films with code?
- [Bloodshot: a code-first film studio in a ~5MB binary](https://www.youtube.com/watch?v=k6aA_iAbBag) - An overview.
- [Power in the Blood, with Kit Langton](https://www.youtube.com/watch?v=BBFHAtO5sQE) - Happy Path Programming #128, on the language behind all this.

## What people have found out

Results from named people on named machines. They disagree, which is the useful part.

- **Bloodshot is strong on Apple silicon and weaker on Linux.** [Bloodbench](https://github.com/voyager-so/bloodbench) timed three path tracers to equal image error. Bloodshot got there first on 29 of 38 targets on an Apple M4, but on 1 of 14 on an NVIDIA L4 without a denoiser. The Linux version did not use the card's ray-tracing hardware. _The authors make vork, one of the three._
- **Against Blender, it depends on the shot.** In [six scenes on one Windows PC](https://github.com/iamdega/bloodshot-vs-blender), Bloodshot won the black hole, Game of Life and fire scenes. Blender won rigid bodies and glass, and was faster in total: 14 min 02 s against 18 min 25 s. Bloodshot peaked at 1.1 GB of video memory, Blender at 3.2 GB. _Each film was timed once._
- **On another simple scene, Bloodshot was about three times faster.** Pedro P. Sanchez [reports 18 minutes against 57](https://x.com/SnchzPedro_/status/2138491322621460962), and says it is not a benchmark.
- **Hardware ray tracing matters on NVIDIA.** BenGFly [reports Retina up to 11.7× faster than Bloodshot](https://x.com/BenGFly_/status/2136990871048335868) on the same Linux L4. _BenGFly makes Retina._ Its README also says plainly that its Cycles comparison [does not make it a faster Cycles](https://github.com/BenGFly/retina).
- **Passing the checks does not mean the shot works.** [Alexander Opalic](https://alexop.dev/posts/bloodshot-animated-film-in-code/) had a clean check miss a black shot. Someone still has to look at the stills and listen to the dialogue.
- **Frames that depend only on time are a practical win.** One bad shot can be rendered again alone. [JP Caparas](https://news.sulat.com/2026/12/26/bloodshot/) found repeat renders matched byte for byte.
- **You can start without a GPU.** The same article made a short path-traced film in about 7 minutes on a machine with no graphics card.
- **Agent tools are settling on one material model.** Jamie Portsmouth, who works on OpenPBR, [points out](https://x.com/jamportz/status/2137291305948479500) that Bloodshot is among several 3D AI tools adopting it.

## Field log

Dates are UTC.

| Date | What happened |
| --- | --- |
| 7 Nov 2026 | Kit Langton [announces Blood](https://x.com/kitlangton/status/2119137520529375499). |
| 19 Dec | Langton shows a [PlayStation-style piece](https://x.com/kitlangton/status/2134431989038272753) with [video, song and emulator all in Blood](https://x.com/kitlangton/status/2134433917596000467), before the compiler is public. |
| 21 Dec | An early mention of [BloodShot](https://x.com/kitlangton/status/2134837226488103358), in a reply. |
| 22 Dec | Blood is released with a [launch film](https://x.com/kitlangton/status/2135472599459320165). Within three hours, [Last Drop](https://x.com/rohit3a/status/2135514191792574940) fits a 3D boss game into 52 KB. |
| 23 Dec | Ports of [raylib](https://x.com/alspinu/status/2135684835117043942) and [wgpu](https://x.com/Joseluk/status/2135789297928221175) appear. |
| 25 Dec | [Bloodshot is released](https://x.com/kitlangton/status/2136585468942893119). Bediz arrives as a [2D engine](https://x.com/code_a_man/status/2136571871504281613) the same evening. |
| 26 Dec | The [Steve's Game Library port](https://x.com/captainvacuum/status/2136637911168946554) lands. Product launches start to arrive with Bloodshot videos attached. |
| 27 Dec | [Retina](https://x.com/BenGFly_/status/2136990871048335868) and [Fletch](https://x.com/jonathanperis/status/2136983551170285666) are shown. Bloodbench publishes its first results. |
| 28 Dec | [HUMAN](https://x.com/AlcinosOne/status/2137407216390975898), a 3D body atlas with over 3,000 structures, opens in the browser. |
| 29 Dec | Cyris shows Blood graphics, physics and sound on a [jailbroken PS5](https://x.com/sudo_overflow/status/2137707090655535448). Source promised, not yet seen. |
| 30 Dec | [Vessel](https://x.com/mubarak_marafa/status/2138275881948721371) and an [in-browser DAW called Bloodline](https://x.com/MKaylaUltra/status/2138345731996160499) launch. |
| 31 Dec | The official account pairs Bloodshot with [physically modelled instruments](https://x.com/blood_lang/status/2138436087542608118). |

## Looking for something else?

These cover the whole language, and cover it well:

- [ExtraBinoss/awesome-blood](https://github.com/ExtraBinoss/awesome-blood) - The largest, with thousands of entries. It was the main index used to find projects for this page.
- [neiii/awesome-blood](https://github.com/neiii/awesome-blood) - A smaller, curated list.
- [hashgraph-online/awesome-blood](https://github.com/hashgraph-online/awesome-blood) - Official resources and packages, with a registry.
- [Built with Blood](https://github.com/areai51/built-with-blood) - Links apps to their makers' posts on X.

## Contributing

Made something, or seen something good? Read [CONTRIBUTING.md](CONTRIBUTING.md) and open a pull request. Finished work and honest measurements are especially welcome, including the ones where Blood loses.

This is an independent page, not affiliated with Anomaly.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, [one-aalam](https://github.com/one-aalam) has waived all copyright and related rights to this work.
