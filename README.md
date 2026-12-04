# Dither hero — Webflow setup

Three code blocks plus a model file. Total weight on the wire is about
3.4 MB, nearly all of it the model, loaded asynchronously after paint.

## Install

**1. Host the model.** Webflow's asset panel won't accept `.glb`. Put
`dyno.glb` on GitHub Pages, jsDelivr, Cloudinary or any host that sends
permissive CORS headers, then copy the URL.

**2. HTML** — drop an Embed element on the page, paste
`webflow-1-embed.html`, and set `data-model` to your URL.

**3. CSS** — Page Settings → Custom Code → Inside head tag. Paste
`webflow-2-styles.css` as-is; the style tags are already in the file.

**4. JS** — Page Settings → Custom Code → Before body tag. Paste
`webflow-3-script.js` as-is; the module script tags are already in the file.

The pasted file is **minified**: about 38,400 characters against Webflow's
50,000 limit, leaving roughly 11,600 spare. The `CONFIG` block at the top is kept
exactly as written, so every value is still readable and editable; only the code
beneath it is compacted. The shaders have their whitespace stripped and the
JavaScript is run through terser. Nothing about how the code runs changes.

That was checked rather than assumed. Six frozen states (desktop hero,
mid-transition, released; phone hero, mid-transition, docked) were rendered from
the readable build and from the minified one and compared pixel for pixel: zero
differing pixels in all six. The scroll-lag, toolbar and fast-fling tests pass on
the minified build as well.

The readable source is `source/dither-hero.source.js`, with the script that
builds the pasted file from it (`source/build.cjs`). Changes are made to the
source and rebuilt; the pasted file is not meant to be edited below `CONFIG`.

Publish. Custom code doesn't run in the Designer canvas — use Preview or
the published site.

## Editing the phrase

Change `data-text` on the embed. `|` breaks lines:

```html
data-text="Rad Shyt|Labs"
```

At runtime: `ditherHero.setText('New|Phrase')`.

## Typography

`textFamily` accepts a CSS variable reference — `'var(--font--primary-family)'`,
`'var(--font--secondary-family)'`, or any other custom property on the stage or
an ancestor. `'auto'` is shorthand for the primary one, and a literal family
stack works too. The variable is resolved against the container, so anything
Webflow defines is available.

The old behaviour read `--font--primary-family`
off the stage element, so the headline follows your site's type without
being hardcoded. The canvas redraws once webfonts finish loading, so it
won't bake in the fallback. To override, set `data-font` on the embed or
pass `textFamily` directly.

## Tuning

Everything lives in the `CONFIG` block at the top of the JS. Change a
value there for a permanent edit, or from the console to try things live:

```js
ditherHero.set({ rayIntensity: 2.6, spinSpeed: 0.4 });
```

| What you want to change | Setting | Default |
|---|---|---|
| Resting spin | `spinSpeed` (rad/sec) | `0.15` |
| Scroll spin | `scrollBoost` (rad/s per px) | `0.020` |
| Spin ceiling (failsafe) | `scrollBoostMax` | `7.0` |
| Progress follow | `stickyFollow` | `0.32` |
| How long it coasts | `scrollDamping` (higher = longer) | `0.955` |
| Slow vertical drift | `wobbleAmount`, `wobbleSpeed` | `0.10`, `0.30` |
| Cursor response | `mouseStrength` (mouse only) | `0.80` |
| Cursor weight/lag | `mouseEase` (lower = heavier) | `0.055` |
| Slide toward cursor | `mouseParallax` | `0.05` |
| Object size in frame | `fitWidth` (widest silhouette ÷ frustum width) | `0.48` |
| Resting angle | `baseRotationX`, `baseRotationY` | `0` |
| Figure beam brightness | `rayIntensity` | `1.10` |
| Where a beam saturates | `rayGain` (higher = fatter) | `6.50` |
| Blackness between beams | `rayContrast` (>1 crushes haze) | `1.45` |
| Smoothing along each beam | `raySmoothing` (1 = just closes the gaps, higher = softer) | `1.00` |
| Smoothing across beams | `rayBlur` (low-res texels, 0 = off) | `1.50` |
| Grey steps inside the beams | `rayDitherLevels` (more = smoother light) | `32` |
| Letter beam brightness | `textRayIntensity` | `0.75` |
| Beams off the chrome itself | `objectRayIntensity` | `0.85` |
| How hot a pixel must be to emit | `objectRayThreshold` | `0.12` |
| Where a highlight beam saturates | `objectRayGain` | `22.00` |
| Stop beams washing the letters | `beamProtect` | `0.55` |
| Remove the central wash | `floodCut` (1 = none survives) | `0.90` |
| Width of the wash estimate | `floodRadius` (low-res texels) | `9.00` |
| How far the cut reaches | `floodExtent` (width units) | `0.30` |
| Slide the figure sideways | `modelOffsetX` (fraction of width) | `0.00` |
| Portrait switch point | `portraitBreakpoint` (width/height) | `1.00` |
| Figure size in portrait | `portraitFitWidth` | `0.86` |
| Side clearance | `marginX` (fraction of width) | `0.06` |
| Top/bottom clearance | `marginY` | `0.07` |
| Letters emit from outline | `textLightEdge` (keep at 1) | `1.00` |
| Outline thickness | `textLightEdgeWidth` (beam-buffer px) | `3.50` |
| Figure height in portrait | `portraitModelOffsetY` | `0.15` |
| Headline width in portrait | `portraitTextFitWidth` | `1.00` |
| Headline drop in portrait | `portraitTextOffsetY` (corner layout off) | `-0.32` |
| Headline left/right | `textOffsetX` (fraction of width, minus = left) | `-0.003` |
| Headline left/right in portrait | `portraitTextOffsetX` | `-0.003` |
| Stack one word per line | `portraitStack` | `true` |
| Portrait figure nudge | `portraitModelOffsetX` / `Y` | `0.00` |

| Portrait beam scale | `portraitBeamScale` | `0.30` |

| Wake-up distance | `activateMargin` | `'75%'` |
| When the first line starts | `introTextDelay` (seconds after the figure begins) | `0.25` |
| Gap between lines | `introLineStagger` (seconds) | `0.12` |
| How long each line's slide takes | `introLineDuration` (seconds) | `0.90` |
| Bottom edge roll-off | `bottomFade` (fraction of height) | `0.18` |
| Letter beam saturation | `textRayGain` | `7.00` |
| Damp letter beams at centre | `textRayInner` | `0.26` |
| Figure blocks its own beams | `rayOcclusion` | `1.00` |
| Beams swing off the cursor | `rayCursorShift` (0 = pinned) | `0.07` |
| Hard cap on beam brightness | `rayCeiling` (never raise above 1) | `1.00` |
| Glow through the letters | `textLightIntensity` | `1.00` |
| Letter emission falloff | `textLightFalloff` (2.0 = flat) | `2.00` |
| How far beams reach | `rayReach` | `0.86` |
| Beam length / falloff | `rayDensity`, `rayDecay` | `1.00`, `0.990` |
| Size of the backlight | `lightCoreSize` (see note) | `0.090` |
| Headline width | `textFitWidth` (of .dyno_3d inline width) | `0.90` |
| Central glow spread | `lightHaloSize`, `lightHaloGain` | `0.55`, `0.60` |
| Light position | `lightCenterX/Y` (0–1) | `0.5` |
| Chrome -> glass | `glass` (0 = chrome, 1 = clear) | `0.00` |
| Refraction strength | `refractionScale` | `0.80` |
| Thickness at the rim | `refractionEdge` | `0.30` |
| Centre-to-rim curve | `refractionCurve` | `1.60` |
| Refraction index | `glassIor` | `1.52` |
| Light through the glass | `glassLightBleed` | `0.45` |
| Chrome sharpness | `roughness` (lower = mirror) | `0.13` |
| Reflection strength | `envIntensity` | `1.05` |
| Grey steps in the dither | `ditherLevels` (2 = 1-bit) | `6` |
| Dither dot size | `ditherPixelSize` (CSS px) | `1` |
| Text inner padding | `textPadding` (fraction of block) | `0.06` |
| Fine vertical trim | `textNudgeY` (fraction of block height) | `0.00` |
| Portrait beam reach | `portraitRayReach` | `1.90` |
| Sticky scroll on/off | `stickyEnabled` | `true` |
| Transition start / length | `stickyStart` / `stickyRange` (vh) | `0.02` / `0.34` |
| Ease-out on the move | `stickyEase` (1 = linear) | `2.40` |
| Ease-in on the move | `stickyEaseIn` (1 = none) | `1.00` |
| Arc of the path | `stickyArc` (0 straight, 1 quarter arc) | `1.00` |
| Slow landing in the corner | `stickyEaseOut` (0 none, 1 arrives at rest) | `0.70` |
| Toolbar follow on phones | `toolbarEase` (lower = softer; applies when the toolbar collapses) | `0.10` |
| Toolbar returning, Safari | `toolbarRise` (seconds the parked figure takes to rise with the returning toolbar) | `0.30` |
| Toolbar follow, toolbar returning, other browsers | `toolbarEaseUp` (lower = softer; used when a browser without a separate large viewport reports its toolbar in steps; Firefox's per-frame reports are followed exactly) | `0.30` |
| Extra spin mid-transition | `transitionSpin` (1 = none) | `1.60` |
| Extra rotations during the transition | `transitionTurns` (whole turns) | `2.00` |
| Put parked figure on axis | `stickyStraighten` | `1.00` |
| Parked pitch trim | `stickyRotationX` (radians) | `0.00` |
| Parked yaw | `stickyRotationY` (radians) | `0.00` |
| Scroll spin on Y | `stickySpinY` (turntable) | `1.00` |
| Scroll spin on Z | `stickySpinZ` (roll) | `0.00` |
| Parked roll | `stickyRotationZ` (radians) | `0.00` |
| Max transition speed | `stickyMaxRate` (per second) | `3.50` |
| Transition spring on phones | `stickySpring` (higher = tighter, follows sooner; lower = smoother, trails more) | `26` |
| Scroll follow | `scrollSmoothing` (0 = raw) | `0.00` |
| Frame cap on phones | `mobileMaxFps` | `60` |
| Level the parked figure | `stickyLevel` (0–1) | `1.00` |
| Max transition speed | `stickyMaxRate` (per second) | `3.50` |
| Scroll follow | `scrollSmoothing` (0 = raw) | `0.00` |
| Frame cap on phones | `mobileMaxFps` | `60` |
| Headline hold | `textReleaseAt` (fraction of transition) | `0.35` |
| Parked size | `stickyWidth` (fraction of vw) | `0.10` |
| Parked anchor | `stickyAnchorX` / `Y` (0–1) | `1.00` / `0.00` |
| Edge clearance when parked | `stickyMarginX` / `Y` | `0.01` / `0.0125` |
| Canvas stacking | `stickyZIndex` | `1` |
| Reflections when parked | `stickyEnvIntensity` | `1.10` |
| Glass→chrome window | `stickySolidStart` / `End` | `0.45` / `0.92` |
| Silhouette crispness | `maskSharpness` (0 soft, 1 hard) | `0.72` |
| Grey steps when parked | `stickyDitherLevels` | `5` |
| Gradient colour | `tintColor` (hex) | `'#ffffff'` |
| Colour amount | `tintStrength` (0 = greyscale) | `0.00` |
| Overall grade | `exposure`, `contrast`, `lift`, `vignette` | — |
| Tone curve hinge | `contrastPivot` | `0.45` |

Also available: `ditherHero.stop()`, `.start()`, `.destroy()`.

### Notes on the look

The beams are real volumetric light — a black silhouette of the object
occluding a bright centre, radially blurred — so the shape of the model
determines the shape of the beams. A solid mass throws broad wedges; a
shape with gaps throws thin shafts. If you want finer beams from the
dino, reduce `lightCoreSize` rather than touching the blur settings.

### How the light is built

All light geometry — `lightCoreSize`, `lightHaloSize`, `rayReach`,
`textRayInner` — is measured in **width-relative** units, matching `fitWidth`
and `textFitWidth`. Everything therefore scales together: narrowing the window
shrinks the halo along with the figure and the type. These radii were previously
height-relative, which is why a downsized window left the halo at its old size.

**`lightCoreSize` must be larger than the figure's silhouette.** This is the
single most common way to lose the backlight: if the core is smaller than the
figure, the figure covers it completely, no light escapes around the edges,
and the only light left in the frame comes from the letters. At `0.140` the
backlight contributed nothing. `0.240` clears the silhouette. You can check
this at any time by setting `textRayIntensity: 0` — whatever remains is the
backlight, and if the frame goes black the core is too small.

`rayCursorShift` swings the beam **direction** with the cursor. The march
centre follows the pointer while the falloff and the lamp stay pinned to
`lightCenterX/Y` on their own uniform, so the beams sweep without the hot core
wandering. Past about `0.15` it starts to read as the light itself moving.

A compact core is what produces many thin spokes rather than a few broad
wedges — the reference look comes from light slipping around the silhouette in
slivers. `0.090` with a high `rayGain` gives that; a large core smears
everything into soft blobs.

There are two sources. A round backlight sits behind the figure, sized by
`lightCoreSize` so it spills around the silhouette — that's what rim-lights
the figure and pushes beams through the gaps under its jaw and between its
legs. Make it much smaller and the figure covers it completely, which kills
the effect; that was the bug in the earlier version.

Separately, the letterforms themselves emit. In the occlusion pass the
glyphs are drawn as light rather than as a mask, so the beams fan out of
the letters like stained glass. `textLightIntensity` sets how hard they
glow and `textLightFalloff` how far from centre they keep glowing.

The beams are shaped by two controls working together. `rayGain` multiplies
the ray buffer before `rayContrast` raises it to a power. Gain decides where
a beam saturates; the exponent decides how fast everything below that falls
to black. Order matters: the raw buffer peaks around 0.2, so applying the
exponent without gaining first crushes the beams along with the haze, and
gaining without the exponent floods the frame with grey. If the background
ever looks washed out, raise `rayContrast` before touching anything else.

The figure is a solid mass, so it throws fewer and broader shafts than a
shape with gaps would. Lowering `lightCoreSize` tightens them; raising
`rayDecay` toward 1.0 lets them travel further before dying.

### Glass, and why portrait uses a different value

`portraitGlass` replaces `glass` whenever the portrait layout is active. With the
figure clear of the words there is nothing behind it to refract, and at `glass:
1.00` a fully transmissive object over a black field has almost no silhouette to
read. Dropping toward chrome brings the form back. It is a separate value rather
than a compromise, so the landscape look is untouched.

## Glass

`glass` fades the figure from solid chrome to clear glass. Because metal
physically cannot transmit light, the slider fades `metalness` out as it
fades transmission in — so don't set `metalness` yourself while `glass`
is above zero, and keep it in the 0–1 range regardless.

`refractionScale` is how hard the headline bends as it passes through the
body. Around `0.5` reads as thick glass; past `1.5` the letters smear into
abstraction. `glassIor` shifts the character of the bend (1.33 water,
1.52 glass, 2.4 diamond).

`glassLightBleed` controls how much of the beam light passes through the
figure rather than being stopped by it. At `0` a glass dino still throws
a hard shadow, which looks wrong; the default lets roughly half through,
so the beams continue below the figure.

Glass adds one extra render pass per frame, but only the headline plane
is opaque, so that pass is cheap.

### A note on contrast

The tone curve is applied to the render, and the beams are added *after*
it. That ordering matters: with the beams added first, a high `contrast`
value crushed them out of the frame entirely. `contrastPivot` sets where
the curve hinges — lower values keep the shadows open.

## A note on the canvas textures

The headline canvases are disposed and reallocated whenever their pixel
dimensions change. A `CanvasTexture` whose source changes size cannot simply be
flagged dirty: the GPU texture was allocated at the old dimensions, so a new,
smaller canvas gets uploaded into part of it and the previous headline survives
in the remainder. That is what produced a ghost copy of the words at the wrong
scale after resizing the browser — two headlines at different sizes on top of
each other. It only ever appeared after a resize, never on a fresh load at any
size, which is what identified it.

## Why the letter beams stay linear

A solid glyph is an **area** source. Radially blurred, it smears into a wedge,
and near the convergence point those wedges pile into a blob — dimming them only
made a dimmer blob. The letters therefore emit from their **outline** rather than
their fill: a thin source blurs into a thin linear shaft, so the rays stay
separate however the figure turns. `textLightEdge` at `1.0` is outline only;
drop toward `0` and the blob returns.

`textLightEdgeWidth` is measured in **beam-buffer pixels**, not glyph texels.
The glyph canvas runs at roughly `2 / (dpr x occlusionScale)` texels per beam
pixel, so an outline specified in texels was 0.58 of a beam pixel wide and
aliased away completely — the letters emitted nothing at all. In beam-buffer
pixels it converts correctly at any resolution, including phones, where the
pixel ratio and buffer scale both differ.

## Fitting the figure

The figure is scaled so its **widest silhouette at any yaw** fits the frustum
width, using the circumradius in the XZ plane. Spin is about Y, so that value is
exact at every angle — fitting to a single axis let the silhouette bleed off the
sides at some rotations, and a bounding sphere is safe but wastes room by
including the vertical diagonal.

The vertical extent adds an allowance for the X wobble and pointer tilt, which is
what was letting the head clip off the top edge. `marginX` and `marginY` are the
clearances kept on each side, and whichever constraint is tightest wins — so
there is always negative space around the figure at any viewport shape.

## The figure is the centre of its own light

`modelOffsetX` moves the **rig**, not the model inside it. Offsetting the model
within the rig left the pivot at the old screen centre, so the figure orbited a
distant point and swung in and out of the backlight. Moving the rig means it
spins about its own axis wherever it sits.

Every light effect derives its centre from `lightCenterX/Y` **plus** the figure's
offset — the backlight, the beam convergence, the letter falloff, the flood cut
and the vignette all travel with it. Nothing stays pinned to the screen.

## Portrait layout

Below `portraitBreakpoint` (width ÷ height, default `1.00`), `portraitStack` puts
every **word** on its own line, centred, ignoring the `|` breaks — so
`WE MAKE|RAD SHYT` becomes four stacked lines. `portraitTextFitWidth` sets how
much of the width the widest word fills and `portraitTextOffsetY` moves the block
vertically; both figure offsets default to `0.00`, so the figure sits centred.

**Portrait needs its own light values.** `portraitGlass` turns the figure part
chrome, and `envIntensity` tuned for full glass blows a chrome figure's
highlights out completely — hence `portraitEnvIntensity`. A chrome figure also
throws far more highlight light than a dark glass one, and full-frame stacked
type emits far more than a single line, so `portraitBeamScale` multiplies all
three beam intensities. Without those two the vertical frame washes to white:
measured 4.8% of pixels at white before, 2.2% after, with the median at pure
black.

Glass is re-applied on every resize. It previously ran only when the model
loaded, so `portraitGlass` took effect only if the page opened in portrait and
never when the window was resized into it.
the figure grows to `portraitFitWidth` and lifts by `portraitModelOffsetY`, and
the headline drops to `portraitTextOffsetY` so it always sits beneath the figure
rather than behind it. The five `portrait*` values are independent of their
landscape counterparts, so tuning one will not disturb the other.

## Bottom edge

Beams reaching the canvas floor used to stop dead against whatever section
follows. `bottomFade` rolls them off to black over that fraction of the canvas
height, at the bottom edge only. Measured: the bottom 8% of the frame goes from
0.0064 to 0.0010 mean while the frame overall is unchanged.

## Sizing and resizing

The headline block is measured once at a reference size to get its natural
aspect ratio. The canvas is then sized to the **text block**, and the plane it
is mapped onto is given exactly the same aspect. Width is `textFitWidth` of the
frustum width; height follows from the measurement.

This is the part that matters: previously the canvas took the *stage's* aspect
while the plane took the *camera's*, and any disagreement between those two
stretched the glyphs horizontally — a wrapper of a different width, a stale
layout read mid-resize, a container with padding. Both now derive from a single
measurement, so there is no second aspect ratio available to drift out of sync.
The type cannot be compressed by a resize regardless of what the surrounding
layout does. Correcting by ratio rather than shrinking once is what
stops the outer glyphs clipping, since letter-spacing means width does not
scale perfectly linearly with font size.

Only the container's inline width is ever read. Viewport height is not
consulted anywhere in the type path, so the phrase scales purely with width
and its proportions never change. Redraws are coalesced into one animation
frame, and it refits once webfonts settle.

If you move the stage into a different wrapper, keep the `.dyno_3d` class
and its `container-type` on the parent, or the type falls back to the
stage's own width.

The figure is scaled from the frustum **width**, so its on-screen size is a
function of viewport width and nothing else. Sizing it off height meant a
phone's toolbar sliding away made the viewport taller and the figure jumped
bigger mid-scroll. With `fitWidth` the pixel height works out to
`fitWidth x viewport width` exactly, whatever the height does.

**The drawing buffer is sized to the viewport, not the stage, whenever sticky is
on.** A fixed canvas covers the viewport; sizing its buffer to the pinned stage
height while its CSS box filled a taller viewport is what stretched everything
vertically when a mobile toolbar retracted, and what squashed it on rotation.
Buffer, CSS box and viewport now always agree.

Height-only changes re-fit the camera and the planes but do **not** re-rasterise
the headline — `layoutTextPlane` is separate from `drawText` for exactly this
reason. Redrawing the text canvas on every toolbar movement is what made the
headline stutter as it scrolled.

## How the scroll works

**Nothing that is locked to the page is moved by the render loop.** That is the
whole design, and it is what removes the stagger.

There are two layers, and neither ever changes which one it is.

**The headline** is a still picture in a `position: sticky` wrapper one viewport
tall. The stage is one viewport plus the pinned distance tall, so the browser
itself holds the headline still while the figure travels, then scrolls it away.
It is moved by the compositor, at the display's full refresh rate, exactly 1:1
with the page. Measured: the wrapper holds at 0 until the release point and then
tracks the scroll to the pixel. The picture is taken from the WebGL render (same
grade, same dither) whenever the text, size or grade changes, so it is not a DOM
headline and it looks exactly as it did.

**The figure and all the light** (backlight, beams, glass) are drawn in one
WebGL canvas that is `position: fixed` over the whole viewport and never scrolls.
Each pixel is written as the difference between the full hero image and the
headline picture underneath, so the two layers together add up to precisely the
image the single hero canvas used to show. Checked against the previous build in
frozen states: identical at rest to within 1/255, and within a handful of edge
pixels through the transition.

**Why it is built this way: the phone jump.** On a phone the page is scrolled by
the compositor, and the script only learns the scroll position several frames
later (measured from your recording: 4 to 7 frames). The previous build kept the
figure inside the hero canvas until just before the headline was released, then
handed it to a second fixed canvas. On a quick scroll the headline was released
before the script knew, the figure rode upward with it for those frames, and then
snapped down into the corner. That was the jump near the bottom right, and it had
nothing to do with whether the toolbar was showing.

This is reproducible on a desktop by feeding the script a scroll position a few
frames old while the page scrolls ahead. With the script 4 frames behind at
60px a frame, the previous build moved the figure 34px the wrong way and then
176px in a single frame. The current build's largest wrong-way step in the same
test is 0px, including the case where the headline is released before the script
has seen any scroll at all. Because the figure is never in a layer that scrolls,
there is no moment that has to be timed.

Once the figure is solid chrome and its beams are gone, the canvas drops to a
light render of the figure alone (no beams, refraction or occlusion pass), with
its edge taken from a 4x multisampled coverage mask at full resolution. The rest
of the page scrolls with a much lighter main thread. This is the same canvas and
the same GL context, so nothing is handed over. The chrome shader and the
multisampled buffer are warmed once during the fade-in, so the first scroll does
not pause to compile them.

On touch devices the beams are also faded ahead of a fast scroll (by where the
page will be about a fifth of a second later), so that they are already gone when
the headline starts to move. Otherwise their light would sit still for a few
frames while the letters it belongs to moved away.

Both layers are given an explicit **pixel** height: the larger of the window
height and the browser's large-viewport height, measured once and re-measured
only when the width changes. A toolbar sliding changes neither, so nothing
resizes mid-scroll. The canvas is anchored to the **top** of the viewport, which
is the edge mobile browsers keep still while the toolbar moves.

**Why the old version staggered.** It moved the headline from the render loop
using the viewport height, and on a phone scrolling down collapses the toolbar,
which changes that height mid-scroll. The headline moved 14% faster than the page
and then jumped about 27px a few frames later. An earlier smoothness test ran at
a fixed viewport size and could not see it.

`stickyEaseOut` slows only the landing. It reshapes the end of the path so the
figure arrives at a fraction of its speed — at `1` it comes to rest exactly as it
reaches the corner — without making the start any faster, which a stronger
`stickyEase` would. Measured on equal scroll increments, the last four steps went
from 44, 28, 15 and 5px to 28, 16, 8 and 3px, with the opening step unchanged.

**Toolbar.** A phone reports its viewport height in steps as the bottom toolbar
animates, not continuously. The figure's resting point is the visible bottom
edge, and it follows a smoothed copy of that height, both on the way down and
once parked; `toolbarEase` sets how quickly. Previously the parked figure sat in
a canvas pinned to the bottom of the viewport, so it moved with the toolbar in
one step. Tested by changing the visible height by 80px in one step while
docked: the figure glides to the same clearance from the new bottom edge in both
directions, and the canvas itself does not move or resize.

**Toolbar coming back.** Browsers report the toolbar in two different ways, and
the figure now handles each one separately:

- **Firefox** animates its toolbar and reports the new height on every frame.
  While those reports arrive on consecutive frames, the figure follows them
  exactly, so it never dips under the toolbar.
- **Safari** reports the height in steps about 100ms apart: a short slide, a
  hold of ~5 frames, a single-frame jump, then a slide to the end. Following
  those steps closely made the figure move, stop and move again. Safari's
  toolbar always comes all the way back, so as soon as it starts to return the
  figure now rises to the full height on one smooth curve (`toolbarRise`,
  0.30s), which stays ahead of Safari's reports. A browser counts as Safari-like
  when it reports a large viewport height separate from the small one.

Tested by replaying both patterns frame by frame while parked:
- Safari pattern, 680 → 760px in three steps: the largest one-frame move is
  9px (27px originally), and the figure no longer stops between steps. It trails
  the reported edge by up to 8px for a few frames. Safari's bar is a translucent floating pill, so that sits
  behind glass rather than under an opaque bar.
- Firefox pattern, 18 one-frame reports: the figure never goes below the
  toolbar edge (0px).

**Firefox for iOS.** Firefox (and other iOS browsers that embed a plain web view)
reports no "large viewport" height, so the frame is pinned to the
toolbar-visible height. When its toolbar collapses, the visible area grows past
that frame. The parked figure used to stay where it was, about 135 CSS px above
the new bottom edge. The WebGL canvas now extends below the frame, and the
projection extends with it.

The canvas is sized for this **once, at load**: browsers that report no
difference between their small and large viewport heights (Safari does report
one) get a canvas as tall as the largest possible visible area. An earlier
version grew the canvas only when the visible area outgrew it. Firefox collapses
its toolbar as an animation that fires a series of resize events, and each step
reallocated every render buffer, right as the transition started: in a simulated
collapse, 17 full reallocations. That was the stagger. Now there are none. The hero's layout, the headline and every
size stay exactly as they were. The parked figure follows the true visible
bottom with the same `toolbarEase` glide. Simulated by growing the visible area
from 664px to 800px while parked: previously the figure stayed 154px above the
bottom; now it glides to the same 18px clearance within about four frames, and
holds that clearance from the first frame when the area shrinks back. At the top
of the page nothing changes at all (0 pixels). In Safari and on desktop the
canvas never extends, and the output is pixel-identical to before.

### The release point

The headline is released at `max(textReleaseAt, stickySolidEnd)` through the
transition. The figure is kept glass only while the headline is pinned
behind it, so it is solid chrome before the next section can reach it. With
`textReleaseAt: 0.35` and `stickySolidEnd: 0.92`, release happens at 0.92. That
is close to what you first asked for (text pinned until the figure is nearly
parked). The reason you lowered it — pinned text washing out over the white
section — no longer applies, because the stage is now physically taller and the
pinned headline always sits on its own black background. To release earlier,
lower **both** values.

### One Webflow requirement

Sticky positioning stops working if **any ancestor** of the stage has
`overflow: hidden`, `auto` or `scroll`. Webflow sections often get
`overflow: hidden` by default. If the headline scrolls away immediately instead
of pinning, find that ancestor and change it to `overflow: clip`, which clips the
same way without breaking sticky. The script already sets the stage itself to
visible.

The stage is now taller than one viewport. The section after the hero starts
once the pinned distance has been scrolled, which is how a sticky hero works.

### Transition speed, easing, arc and spin

Four controls decide how the move to the corner feels:

- `stickyRange` — how much scroll the whole transition takes, in viewport
  heights. This is the main speed control, and it also sets how far you scroll
  before the next section arrives. Lower is shorter. The headline stays pinned
  for `stickyStart + stickyRange x 0.92` viewport heights: 0.33 now, 0.56 before.
- `stickyFollow` — how tightly progress follows the scroll. Higher is snappier.
  Raised to 0.32 from 0.22, which is most of why it felt slow.
- `stickyMaxRate` — the most of the transition covered per second, the
  high-velocity failsafe. Raised to 3.50 from 2.20.
- `stickyEase` and `stickyEaseIn` — the curve. `stickyEase` front-loads the
  motion (ease-out); `stickyEaseIn` above 1 adds a slow start, giving an
  ease-in-out.

`stickyArc` bends the path. At 1 the figure follows a quarter arc, leaving the
centre moving sideways and arriving in the corner moving downward, as in your
sketch. Traced: first step 108px across and 12px down, last steps mostly down.
At 0 it travels in a straight line.

`transitionSpin` multiplies the spin during the transition, peaking halfway and
fading to nothing at both ends. It scales the scroll-driven spin, so the figure
still speeds up and slows down with your scroll, just more so while it travels.
On its own it adds little, because scroll spin works out to only about 0.4 of a
rotation across the shortened transition.

`transitionTurns` adds whole rotations on top, spread over the transition: slow
leaving the centre, fastest halfway, slow arriving in the corner. They are tied
to the transition's progress, not to time, so:

- scrolling back up unwinds them exactly, the same way scroll spin reverses;
- they inherit the fling failsafe, because progress itself is limited by
  `stickyMaxRate`;
- they stop the instant the transition stops. Once the figure is parked (or
  back home) the spin is exactly what it was before this setting existed;
- their speed is capped at 36 radians a second, a tenth of a turn per frame at
  60fps, so a fast fling cannot strobe. Anything above the cap is dropped, not
  carried over. On a fast scroll you get slightly fewer than the full number
  of turns rather than a burst of spin after the figure parks;
- 0 turns them off.

An earlier version carried the capped excess over and finished it after the
transition, which made the parked figure spin at about 2 turns a second for a
moment. Measured over an identical scripted scroll, spin after parking is now
0.28 turns a second against 0.29 in the version before this setting existed
(2.07 in the carry-over version), and 0.05 after returning against 0.05 (1.83).

A steady scroll down adds exactly 2.000 turns, and scrolling back up removes
exactly 2.000.

## Loading sequence

The figure and the headline come in together, timed on the script's own frame
clock:

- **The figure** brightens up from black over 0.7s. It is opaque the whole time,
  so letters never show through it. Its own backlight and highlight beams come
  up with it.
- **The headline** slides up into place from behind a mask, line by line, the
  way GSAP SplitText line reveals do. On desktop "WE MAKE" and "RAD SHYT" each
  slide as one line; on phones, where every word has its own line, each word
  slides in turn. The first line starts `introTextDelay` (0.25s) in, each next
  one `introLineStagger` (0.12s) later, and each takes `introLineDuration`
  (0.9s) with a quick ease-out.

The slide is applied to the letters, to the letters seen through the glass, and
to the letter outlines that emit the letter beams, so no light or halo appears
before a letter arrives.

**No outline on phones.** During the intro the still image of the headline is
hidden and WebGL draws the letters itself. Previously the still sat behind the
WebGL layer, which covered each hidden letter with exactly matching black. On a
3x phone the browser enlarges both layers, and smoothing them independently made
each hidden letter's edge leak through as a faint outline. When the intro
finishes, the still comes back in the same frame.

Measured with a controlled clock stepped 50ms at a time: the first line starts
at 300ms and the second at 400ms, and both are in place by about 1.3s. On a 3x
phone, nothing letter-shaped appears before a line starts, even brightened six
times. After the sequence, the frames are pixel-identical to before.

The stage's CSS fade (`.dh-stage` opacity transition in block 2) is overridden
by the script; leave it in place. It still applies if the model fails to load
or the visitor prefers reduced motion, in which case everything shows at once.

## Model file

The embed points at `dyno-lite.glb`: 65,948 triangles and 1.7 MB, against
131,898 and 3.3 MB for `dyno.glb`. In the same frozen pose about 4% of pixels
differ, mostly where the coarser facets catch reflections slightly more
sharply. Because the headline now waits for the figure, the download time
decides when the text appears, so halving it matters.

`data-model` in the embed (block 1) overrides `modelUrl` in the script; change
the embed to swap models. `dyno.glb` can stay in the repository. Nothing loads
it unless a URL points at it.

## Headline centring

Each line used to be centred on its width including the letter-spacing the
browser adds after the last letter. With negative tracking that phantom space
pulled the centre point left of the letters, so the ink sat half a
tracking-width to the right (9px on a 1280px-wide test, about 0.6% of the width
on your site). That is now compensated for, for any font and any tracking.

`textOffsetX` (and `portraitTextOffsetX`) then trims the optical centre, the
same way `modelOffsetX` does for the figure. It is a fraction of the width;
negative moves left. Italic letters lean right at the top, so they can read off
centre even when their ink box is centred. Measured from your recording, the
ink box sat 0.9% right of centre; the centring fix accounts for about 0.6% and
the default `-0.003` for the rest.

## Sticky scroll

The backlight travels with the figure. Its centre is recomputed each frame from
the figure's own screen position, so the halo follows it into the corner instead
of being left behind as a flood in the middle of the frame.

One caveat worth knowing: while the headline is pinned, it stays put in the
viewport while the page scrolls underneath it. If the section directly below your
hero is light, the lower line will land on it and wash out, because the canvas
composites additively and mid-grey over white reads as white. Shorten
`textReleaseAt` if that happens.

With `stickyEnabled`, the canvas is fixed to the viewport and never takes pointer
events, so the figure survives past its own section. Scrolling drives a single
progress value: the figure shrinks to `stickyWidth` of the viewport width and
travels to the bottom-right corner, `stickyMargin*` clear of the edges, over
`stickyRange` viewport heights starting at `stickyStart`.

The headline is **not** faded. It is **pinned** for the first `textReleaseAt` of
the transition, then translated by the scroll offset so it rides up and out of
frame like ordinary page content, starting from wherever it was released. Letting
it move immediately slid the next section up underneath a figure that was still
half transparent, which is what looked wrong. Its light leaves with it.

Parked off-axis in a perspective frustum, the figure is seen from above and to
one side, which reads as a lean toward the corner. `stickyLevel` counter-rotates
it by the yaw and pitch it subtends from the camera, presenting it square on as
if it were centred. The correction is applied after the position is known each
frame and ramps in with the same curve as the opacity, so it never snaps.

Two things keep the move smooth where there is no Lenis. `scrollSmoothing` gives
the headline and the transition a followed copy of the scroll position rather
than the raw one — on mobile the raw value arrives in coarse steps, which is what
made the text stutter as it rode up. And `stickyMaxRate` caps how much of the
transition can be covered per second, so a hard flick eases the figure across
instead of teleporting it into the corner. Phones also run at `mobileMaxFps`
(60) rather than the desktop 45, since the beam passes are skipped after the hero
anyway.

The move to the corner is eased by `stickyEase` — 1 is linear, higher covers most
of the distance early and settles softly into place.

Opacity arrives on its own, faster ramp: the figure is fully opaque by
`stickySolidAt` (0.35), well before it can reach anything below. `stickyRange` is
short (0.55 of a viewport) for the same reason — the whole transition finishes
inside the hero. Only the figure's own
beams fade, on a squared curve so they clear well before it parks; fading them
linearly left a soft disc of light hanging mid-transition.

The figure **ramps** from glass to opaque chrome across
`stickySolidStart`–`stickySolidEnd`, smoothstepped, rather than switching at a
threshold — the switch was visible. The window starts at `0.45`, after the figure
has cleared the headline.

Transmission is held just above zero through the ramp so the `USE_TRANSMISSION`
define never changes and nothing recompiles mid-move. Only at the very end does it
snap to zero, and the figure already looks identical by then, so that single
recompile is invisible — and it buys back the transmission pass for the rest of
the page.

Past the ramp the figure is **opaque chrome**: transmission goes
to zero and `stickyEnvIntensity` takes over, since `envIntensity` is tuned for
glass and clips a chrome figure's highlights. Its alpha is forced by its own
stencil rather than by luminance, so its dark chrome still reads against a white
section or an image — a transparent glass figure simply disappears there. The
stencil is averaged across one beam-buffer texel; a single tap carried that
buffer's pixel grid into the silhouette edge, which is very visible once the
figure is small and opaque.

The portrait glass and env values are gone: portrait now uses the same `glass`
as landscape, since the headline sits behind the figure there again.

**The parked figure is dead on the camera axis.** Placing it in the corner by
moving it through the world put it off axis, where perspective shows it from
above and from the side — the skew you could measure against the screen edges.
It is now placed by **shifting the projection** instead: the world offset hands
over to an equal `setViewOffset` as it parks, so the figure ends up back on axis
and is drawn exactly as if it were centred, while still appearing in the corner.
Verified by rendering the parked figure and the same figure dead centre — the two
are identical. `stickyStraighten: 0` reverts to the old off-axis placement.

**Parked, the scroll spin stays on Y** — the same left-right turntable as in the
hero. Scroll direction still reverses it,
since the velocity is signed.

The projection shift moves the **whole scene**, so it dragged the headline
sideways with it. That shift is now cancelled on the text plane, scaled for its
own depth, so the headline only ever travels upward. Measured across the
transition, its horizontal centroid holds within a few pixels of centre; without
the cancellation it drifted nearly 500px right.

Pitch is **blended to `stickyRotationX`** as it parks, rather than having its
inputs scaled out. Scaling the wobble and pointer tilt by progress still left the
figure leaning if anything was mid-cycle when it arrived; blending to an exact
value cannot. Yaw stays free, since scroll still turns it. If your model's rest
pose needs a trim, that value is the dial — positive tips it back.

**The yaw is one continuous accumulator for the whole page.** It previously
cross-faded between a hero yaw and a separate parked yaw, which forced the figure
to unwind whatever angle it happened to be at — so it sat nearly still through the
transition and then whipped round near the end. There is now a single `spin`
value; scroll drives it identically before, during and after the transition, and
`scrollBoostMax` remains the failsafe for fast flings.

**Pointer response is applied outside the spin.** The figure sits on an inner
`spinner` group that carries the yaw, while the rig outside it carries everything
the pointer drives. With both on the same object the pitch was applied inside the
spin, so its direction flipped once the figure had turned past 90 degrees.

Scroll position is read raw by default (`scrollSmoothing: 0`). Smoothing it adds
lag without improving the headline's motion — see the measurement below. It is
clamped at zero, so dragging past the top of the page cannot drive the transition
backwards.

## Text metrics

The headline block is measured from its **ink** — `actualBoundingBoxAscent` and
`Descent` — rather than the em box, so vertical centring is true for any face.
`textPadding` adds room around it because italic and script faces overhang their
advance width, which is what was clipping the last glyph. `textNudgeY` is a fine
manual trim on top.

## Why the small figure looked low-res

Three things were softening it, and all three only bite once it is small.

The silhouette comes from the occlusion buffer, which runs at 30% of screen — at
full size that edge is a few pixels and invisible, but on a 10%-wide figure it is
most of the outline. The four-tap average that stabilised it widened the edge
further. `maskSharpness` now re-crisps that average with a narrow smoothstep
band, which restores a hard edge while keeping about a pixel of antialiasing.

The beauty pass renders at `renderScale` (0.85) and is upscaled, which is
invisible at full size and obvious when small.

Both are fixed by the parked render: once the figure is solid and the beams are
gone, the ray and blur passes are **skipped entirely** and the figure is drawn on
its own at full resolution with a 4x multisampled edge. (`stickyMaskScale` and
`stickyRenderScale` are gone: they resized the buffers part way through the
transition, which is no longer needed.)

`stickyDitherLevels` (5) also drops the grey count once small, so the figure
reads graphic rather than noisy. Measured: mid-tone edge pixels around the parked
figure fell from a soft ramp to 4.9% of the region.

## Colour

The gradient runs from `tintColor` at its bright end down to black.
`tintStrength` fades between untouched greyscale (`0`) and fully that colour
(`1`), so a mid value gives a desaturated wash rather than a different hue.

It is applied **after** the dither, as a multiply on the quantised grey. That
keeps black at exactly black and takes only the bright end to the colour, so the
halftone structure is preserved and simply carries colour instead of grey.
Verified: `#ff8a1e` at full strength renders its brightest pixel at exactly
`(1.000, 0.541, 0.118)`, and the darkest regions stay at pure zero.

The hex is parsed by hand rather than through `THREE.Color`, which would convert
sRGB to linear working space. These values multiply an already display-referred
result, so they have to stay exactly as authored.

## No flood, by construction

Dimming the beams never solved this, because the problem is not their peak but
the broad even lift that appears when the figure turns and lets more of the
source through. The blur pass now also takes a **wide** average of the beam
buffer and subtracts it. A wide average of a field of thin streaks is close to
its flood component, so subtracting it leaves the streak structure and removes
the wash — and because the term rises and falls with the flood itself, it is
self-levelling. Rotating the figure cannot wash the frame at any brightness.

The subtraction is weighted toward the centre and reaches only as far as
`floodExtent`. The wash originates where every beam converges, so cutting there
removes it while leaving the streaks further out completely alone — applied
evenly, as it was at first, it simply dimmed every beam in the frame.

Measured across three rotations: means within 6.8% of each other, medians at
pure black throughout.

## Three beam sources

The figure's own specular highlights emit. The beam pass samples the rendered
frame, takes everything above `objectRayThreshold` **within the figure's own
stencil**, and marches it like any other light. The stencil gate matters:
sampling the whole frame forced the threshold above the headline's value to stop
it flooding, and almost no pixels cleared that bar, so the channel was invisible
however hard it was driven. Its gain also sits in the composite ahead of the
power curve, like `rayGain` and `textRayGain` — applying it during the march
instead left values around 0.015, which the curve drove to nothing — so wherever the chrome catches a hot highlight, light streams off
it. Unlike the backlight and the letters, these beams are **not** masked by the
figure: the light starts on its surface, so it spills over the figure and
forward into the foreground rather than stopping at the silhouette. That is the
mechanism behind the reference, where light bleeds over and through the fingers.

This required reordering the frame. The beauty pass now runs first, because the
beam pass reads it.

Beams are screened over the image rather than added to it, and faded by
`beamProtect` wherever the image is already bright. Adding them meant the
letters took a full beam on top of their own value and flattened to white the
moment the figure turned and let more of the core through. Screening is bounded
by construction, so no combination of the three sources can push past white.

## Two independent beam sources

The backlight behind the figure and the light through the letters are
carried in separate channels of the same buffer and blurred in the same
loop, so each has its own controls at no extra cost. `rayIntensity` and
`rayGain` drive the figure's beams; `textRayIntensity` and `textRayGain`
drive the letters'.

Beams are composited over the whole frame, so they used to draw on top of
the figure — the radial blur samples past the silhouette toward the centre
and picks up light that should have been blocked. The figure now writes a
stencil into the same buffer and the beams are masked by it. `rayOcclusion`
at `1.00` means nothing shows through; lower it if you want the glass to
leak.

Both sources are screened together rather than summed: `1 - (1-a)(1-b)`.
Summing and clipping meant whichever source saturated first swallowed the
other, which is why the backlight disappeared as soon as the letter beams
got bright. Screening is bounded by construction, so both always contribute.

A radial blur piles every sample onto its convergence point, so the letter
beams used to stack into a hot blob exactly where the figure sits — raising
`textRayIntensity` brightened the middle instead of the letters.
`textRayInner` damps them near the centre, so they stay thin there and open
out toward the edges.

`textLightFalloff` at `2.00` is effectively flat, so every letterform emits
equally. Lower it only if you want the outer words to dim.

### Why the beams are smooth

The beams used to look grainy and uneven for four separate reasons, each found by
measuring rather than by eye:

1. **The beam buffers were 8-bit.** The composite multiplies beam light by
   `rayGain`, `textRayGain` and `objectRayGain` (up to 22) and then applies
   `rayContrast`, so one step of an 8-bit value became a visible jump in grey.
   The beam buffers are now 16-bit float. On a device that cannot render to float
   they quietly fall back to 8-bit.
2. **The ray march was jittered.** A 16x16 offset pattern hid the stepping between
   march samples by turning it into noise, which showed as a faint grid and
   mottling, enlarged from the 30% buffer. The jitter is gone. A second, cheap
   pass now averages along each ray across one march step, which joins the samples
   into a continuous streak with no noise. `raySmoothing` is that pass's length:
   1 (the default) just closes the gaps; higher softens each beam along its
   length.

   The samples are spaced **geometrically**: each one is a fixed fraction closer
   to the light centre than the last, not a fixed distance. With even spacing
   the gaps between samples taken near the light source were wider than the
   averaging pass could bridge, so light leaving a bright source near the centre
   (the highlights at the mouth) came out as a row of beads with dark patches
   across the beam. With geometric spacing every gap is the same proportion of
   its distance, so one averaging pass closes all of them exactly. Measured on a
   synthetic source of small bright spots near the centre, ripple along the beam
   fell from 0.022 to 0.014 at desktop's 40 samples and from 0.079 to 0.020 at
   mobile's 20, with total beam brightness within 2-3% of before.
3. **The figure's highlight beams read random specks.** Each ray sample looked
   up the full-detail render and landed on whatever specular speck happened to be
   there. It now reads a pre-filtered (mipmapped) copy, so each sample sees the
   average highlight over its footprint.
4. **The dither grid was stretched.** On a 2x screen the canvas rendered at 1.75x
   and the browser stretched it, so every seventh pixel doubled. The dither cell
   was also 1.75 canvas pixels, so cells alternated between 2 and 1 pixels wide.
   Your screenshot showed a strong 8-pixel beat in both directions; the reference
   showed none. The canvas now maps to screen pixels by a whole number (2x on a
   2x screen, 1.5x on a 3x phone, as before), and the dither cell is rounded to
   whole pixels. The figure, light and occlusion passes still render at
   `maxPixelRatio`, so the expensive work is unchanged; only the final
   composite pass runs at full density.

Separately, the reference keeps fine tone steps inside its beams, while ours
snapped beam light to the 8 grey levels of `ditherLevels` (beam pixels piled up
on greys 36, 73 and 146). `rayDitherLevels` gives beam light its own count,
blended in only where beam light makes up the pixel, so letters, figure and
background keep `ditherLevels`. Measured dot-to-gap contrast inside beams went
from 1.65x the local brightness to 1.27x, against 1.14x in the reference.

`rayBlur` softens across the beams: it is a small blur on the beam buffer at
its own low resolution, cheap compared with doing the same in the
full-resolution composite.

## Motion

The figure spins slowly at `spinSpeed`. Scrolling spins it up — scroll
velocity is added to its angular velocity, then decays back to rest at
`scrollDamping`, so it winds up and coasts down rather than snapping.
This works the same on desktop and mobile.

Only the blur centre follows the cursor, by `rayCursorShift`, so the beams
sweep as you move across the screen. The lamp itself stays pinned to
`lightCenterX/Y` and never wanders or grows — it is a fixed backlight.
Set the shift to `0` to lock the beams too.

Two things keep the light from ever flooding the frame. Samples that walk
off the ray buffer contribute nothing: the texture clamps at its edge, so
without that guard every sample past the border returns the same edge texel,
and once that texel is bright the sum runs away. And `rayCeiling` caps what
the beams may add, because `rayIntensity` scales a *saturated* beam — at 5.00
a saturated region would otherwise land five times past white.

The pointer is normalised against the **viewport** when sticky, not against the
stage. The stage's rect scrolls away with the page, and normalising against it
once scrolled produced values far outside −1..1 — which drove the tilt past
vertical and stood the figure on its head until the cursor moved. The result is
clamped to ±1 in both modes regardless.

Pointer steering is mouse and pen only; touch pointer events are ignored.
Touch drags competed with page scrolling and read as jumpy, so on phones
scroll is the whole interaction.

`prefers-reduced-motion` stops the spin, the scroll response and the
pointer response.

## Safari: the letter glitch at the release

**What your recording showed.** Frame by frame at 60fps: when the scroll
started, Safari kept redrawing the WebGL picture, but the scroll position the
script read barely moved, while the page scrolled through almost the whole
pinned distance. The script was about 10 frames behind the page. So the page
released the headline (it started scrolling up) while the script still thought
it was pinned. For about 8 frames the glass figure kept refracting letters at
the pinned position while the real letters moved away, and the WebGL layer's
small corrections to the headline landed on the wrong place. That produced
doubled letters, black letter-shaped holes and a broken-looking figure.

The fix doesn't depend on rendering faster. It makes the decisions that matter
safe even when the script is behind:

- **Freshest reading.** On phones the script now takes the further-along of the
  browser's scroll position and Lenis's.
- **Touch estimate.** On phones the finger is a fresher source than the reported
  scroll position. While it is down, the page moves with it. After it lifts,
  iOS momentum decays by 0.998 per millisecond from the finger's release speed
  (its travel over the last 80ms, plus a 25% margin). The script estimates where
  the page really is from that. It uses the estimate for the glass-to-chrome
  change, the beam fade and the hand-off, but never to move the figure.
- **No sudden reversals.** The glass/chrome amount can rise at once, but it can
  only fall at 2.5 per second. When the estimate is corrected, the glass fades
  back instead of switching in one frame.

(This round removed the "look a fifth of a second ahead at the current scroll
speed" rule. The replay test below showed it caused the glass/chrome pops and
the repeated switching.)

Once the figure-only render takes over, nothing in the WebGL layer depends on
where the headline is, so the page can release it at any moment without a glitch.

**Tested** with a real touch swipe (touch events, scrolling and momentum) while
the script was served a stale scroll position, counting frames where the page
had released the headline but WebGL had not yet switched to the figure-only
render:

| Script behind by | Last round | Freshest reading + look-ahead | + touch estimate |
|---|---|---|---|
| 150ms | 2 frames | 0 | 0 |
| 250ms | 1 | 0 | 0 |
| 400ms | 5 | 0 | 0 |
| 1.5s (sees nothing until after the release) | 14 | 5 | 0 |

On a slow scroll nothing changes. On a fast swipe the figure turns to chrome
and hands off a little earlier, during a part of the swipe that lasts a fraction
of a second.

## What your ?dhdebug recording showed

Read frame by frame from the panel in your screen recording (1,160 frames). The
panel's numbers were read by matching the panel font character by character.

- **Safari doesn't update the scroll position while your finger drags.** During
  a fast swipe, `scrollY` stayed at 43 for at least 100ms while your finger moved
  365px and the headline visibly scrolled away. Then it jumped straight to 545.
  The figure was driven by that number, so it sat large in the centre while the
  page moved, then hurried to the corner at full speed. That is the stagger: it
  stops, then lurches. The script's own output was smooth. Only its input was
  not.
- **iOS never tells the page about a touch that starts while the page is still
  coasting.** After you flicked down and then swiped back up, the script still
  thought it was coasting from the first flick. It reckoned the page was
  1,100–1,450px down while it was actually at the top. It stayed chrome for
  about 0.4s after reaching the centre, then switched to glass. The opaque →
  transparent jump happened 3 times in the recording.
- **Last round's replay missed both** because it modelled the scroll position
  as a constant 60–400ms late. Your phone freezes it, then jumps.
- **During the large glass render the phone draws ~35–45 frames a second, not
  60** (frame times of 22–39ms in the panel). Fast motion there is less fluid
  than in the corner. That is GPU cost, separate from the above.

**Changes (phones only; desktop is unchanged):**
- **The coasting estimate is dropped as soon as the page contradicts it.** That
  is when the page turns back by more than 8px, or stops moving the way the
  finger sent it for 160ms.
- **The figure follows your finger while it is down.** The finger position is
  the freshest data available, so the figure uses it, less 24px of touch slop.
  After the finger lifts, the figure never trails the point where it let go.
  (Updated after the second recording: between scroll reports the figure now
  continues at the page's last measured speed. See the next section.)
- **The figure moves like a damped spring (`stickySpring`).** A report that
  stalls and then jumps becomes a smooth speed-up and slow-down. The old
  follower stopped dead, then ran.

The replay now models that input: scroll frozen during the drag, then a jump;
touch slop; a coast stopped by an unseen touch; an unseen swipe back up.

| | Last round | This round |
|---|---|---|
| Frames still chrome after returning to centre | 30 | 0 |
| Biggest one-frame change in the figure's speed (the lurch) | 26.5px | 13.9px |
| Figure progress behind the page at worst, fast swipe | 1.00 | 0.78 |
| Figure progress behind the page at worst, slow drag | 0.10 | 0.14 |
| Frames with doubled letters at the release | 0 | 0 |

The cost is that during a slow drag the figure trails the page by about 0.04
of the transition more. Raise `stickySpring` to tighten it, or lower it to
smooth it further.

## What your second ?dhdebug recording showed (4 Dec)

Read frame by frame from the panel and from its graph (500 frames). The graph
draws one pixel column per frame, so it gives frame-by-frame values even though
the numbers only update 10 times a second. `scroll-and-toolbar-steps-from-recording.png`
shows both findings.

- **Toolbar (blue line).** As the toolbar returns, Safari reports `innerHeight`
  in steps: a short slide to ~9px, a hold of ~5 frames, a single-frame jump of
  ~19px, then a slide over ~10 frames to the full 40px. The parked figure
  followed those steps closely: exactly while they arrived on consecutive
  frames (the rule added for Firefox), and with a quick ease after a gap. So it
  moved, stopped for ~5 frames while the toolbar visibly kept moving, then caught
  up. The figure's position measured from the video matches the panel's
  `tbOff` within 1px at every sample.
- **Why it was smooth before the Firefox fix.** The original single ease
  (`toolbarEase` 0.10, both directions) was slow enough to bridge each ~100ms
  hold, so the figure kept moving through the steps. The cost was that it
  trailed the toolbar by up to ~15px, which is the Firefox dip. The Firefox fix
  made the figure follow the reports closely, and in Safari that meant
  following the steps.
- **Scroll (green line).** While the page coasts after a flick, the scroll
  position the page sees changes only every 6th frame (the green sawtooth), and
  while the finger first drags it stays frozen for ~8 frames. The figure
  followed the finger while it was down. After the finger lifted, it followed
  those 6-frame steps, so it slowed down and sped up again partway through the
  transition. That is the remaining stagger. The graph's white line (the
  figure's bottom edge) shows it: per-frame steps of 13, 11, 10, then 15, 21px.
- **The two staggers have the same cause.** In both, Safari passes the page a new
  value only about every 100ms: the scroll position while the page coasts, and
  the viewport height while the toolbar animates. In both, the figure followed
  those values more tightly than they arrive. The fixes are separate code
  paths, because the toolbar always finishes its motion and the scroll does not.

**Changes (phones only; desktop is unchanged):**
- **Toolbar returning, Safari:** one smooth rise of `toolbarRise` seconds to
  the full toolbar height, ahead of Safari's steps. If a report gets ahead of
  the curve, the figure catches up over a few frames, never in one. Hiding is
  still eased (`toolbarEase`). Firefox keeps exact following.
- **Scroll, between reports:** the figure assumes the page keeps moving at the
  speed of the last two reports, slowing the way iOS momentum does. It glides
  onto each new report within ~50ms instead of jumping, and it never moves back
  unless the reports turn back. On the first report after the drag freeze, the
  speed the finger let go at is used.

**Replay of the measured pattern** (`replay3`: scroll reported every 6th frame
and frozen for 8 frames at the start of a drag; the toolbar steps above; and a
Firefox model with per-frame reports and no separate large viewport):

| | Previous version | This version |
|---|---|---|
| Toolbar returns while parked: times the figure stops or slows, then speeds up again | 4 | 0 |
| Flick back up from the corner: slow-downs then speed-ups | 6 | 0 |
| Flick down through the transition: slow-downs then speed-ups | 1 | 0 |
| Toolbar returns while parked: biggest one-frame change in speed | 5.7px | 3.9px |
| Firefox: furthest below the toolbar edge | 0.7px | 0.7px |
| Last round's tests: frames still chrome after returning to centre / doubled letters | 0 / 0 | 0 / 0 |

**Trade-off.** If the page is stopped mid-transition by a touch iOS doesn't
report, the figure can't know until the next report. In the replay it ran
about 0.12 of the transition past the page, then glided back over about half a
second. Before, it stopped with the page.

## The replay test and the diagnostic mode

**Why earlier tests missed this.** Earlier rounds tested a headless browser
scrolling by touch. Its scrolling doesn't behave like an iPhone's, and each
fix was checked only for the glitch it targeted. This round adds a replay that
reproduces the iPhone conditions in your recordings, frame by frame at 60fps:

- the script is told a scroll position 60–400ms out of date;
- the page follows the finger exactly, then coasts with iOS momentum;
- Safari's toolbar hides on the way down and comes back on the way up,
  reporting its height in separate steps.

Every version is scored on the same numbers, read from the script's own
per-frame log.

Previous delivery vs this one. Five swipes, from a long slow drag to a short
flick, each going down past the dock and then flicking back up to the top:

| | Last round | This round |
|---|---|---|
| Largest one-frame glass→chrome jump on the way back to centre | 0.51–0.75 | 0.14–0.28 |
| Largest one-frame jump on the way down | 0.48–0.98 | 0.16–0.49 |
| Switches between full render and figure-only render, per round trip | up to 6 (should be 2) | always 2 |
| Parked figure, largest one-frame move as Safari's toolbar returns | 27px | 9px |
| Frames with doubled letters at the release | 0 | 0 |
| Frozen frames at rest, desktop and phone | — | pixel-identical |

**What caused each problem.** The replay reproduced each of these.
- **Opaque → transparent jump on the way back to centre.** On an upward flick,
  the touch estimate stayed frozen at the point where the finger lifted, for
  2.5 seconds. During that time the script believed the page was still down
  near the corner, so the figure stayed chrome. When the estimate expired, the
  figure switched to glass in one frame.
- **Jumps on the way down, and switching back and forth.** The "look ahead at
  current scroll speed" rule amplified every uneven scroll report into a spike.
  Each spike flipped the figure to chrome and between the two render modes,
  then back. Removed.
- **Jagged rise as the toolbar returns.** The previous rule jumped the figure
  by each whole step Safari reported (see "Toolbar coming back" above).

**On-device diagnostic.** One part can only be confirmed on your iPhone: the
up-and-down stagger during the transition. The replay can't tell whether Safari
reports its scroll and toolbar the way it models them, so the script now has a
diagnostic mode. Add `?dhdebug` to the page address, e.g.
`https://radshyt.webflow.io/?dhdebug`.

- A panel at the top left shows what the script sees on every frame: scroll
  position, Lenis, touch estimate, visible height, toolbar offset, progress,
  glass amount, render mode and the figure's bottom edge.
- Below the numbers is a graph of the last 3 seconds:
  - white: the figure's bottom edge;
  - blue: the visible bottom (the toolbar edge);
  - red: glass→chrome amount;
  - yellow: figure-only mode;
  - green: the touch estimate's lead.
- A stagger shows as a white line that steps or reverses.
- **Tap the panel** to save the last 30 seconds as a `.json` file to Files.
- Without `?dhdebug` nothing is added and nothing runs.

## Safari smoothness

Measured from your recordings on the same iPhone: Firefox updated the hero
about 56 times a second; Safari about 25-30 even while the figure was simply
spinning, with longer stalls (83-168ms) at the start of the scroll and where the
toolbar changed. It isn't Low Power Mode (battery icon white in both). The
likeliest cause is Safari's translucent bottom bar, which blurs whatever is
beneath it every frame, here a full-screen animated canvas; Firefox's toolbar
is opaque.

That can't be switched off from the page, so the GPU load per frame is reduced
instead. three.js renders the glass's refraction view into a buffer the size of
the whole canvas, 4x multisampled and mipmapped, every frame, even though the
scene itself renders into a smaller buffer (`renderScale`). It is now sized to
the buffer actually being rendered: about 55% of the pixels on a 2x desktop and
80% on a 3x phone. The glass looks the same; frozen frames differ by under one
grey level on average, inside the figure only.

The light pass was also running when nothing needed it. With `rayCursorShift`
above 0, the rays were recomputed every frame, including after the beams had
faded to nothing during the transition (the last quarter of it on phones). They
now stop once the beams are invisible, and the scene's blur levels, which only
the light pass uses, are generated only on frames that compute light. Late in
the transition a phone frame is now about 30% cheaper. Nothing visible changes:
frozen frames are pixel-identical.

## Mobile sharpness

On a 3x iPhone the canvas renders at 1.5x and the browser enlarges it 2x. The
enlargement used to be smooth, which blurred the dither cells and the figure's
edges, and the scene inside was rendered at 0.9 of the canvas on top of that.
Two changes:

- **Pixel-exact enlargement.** When the canvas is an exact fraction of the screen
  (1.5x on a 3x phone), it is enlarged pixel for pixel. Every dither cell lands
  as a crisp 2x2 block and edges stay sharp. It costs nothing, and it also
  removes the edge leak behind the intro outline. Phones at 2x and desktops
  render at full density already and are unaffected.
- **`mobileRenderScale` 1.00** (was 0.90): the scene renders at the canvas's own
  resolution.

Measured at iPhone size, a frame at rest costs about 5% more; late in the
transition it is slightly cheaper than before. Rendering the whole canvas at 3x
was also measured: about 76% more per frame, so it isn't used.
`mobile-resolution-before-after.png` compares the two at actual device pixels.

## Mobile quality

Phones use their own values, applied whenever the device reports a coarse
pointer: `mobileDitherPixelSize` (2.00), `mobileRenderScale` (1.00),
`mobileMaxPixelRatio` (1.50), `mobileOcclusionScale` (0.32) and
`mobileRaySamples` (20).

**Thin rays on phones.** The light is computed in a buffer far smaller than the
screen: at the old 0.26 it was about 150 texels across a phone against about 670
on a desktop. Settings measured in buffer texels (`rayBlur`, `floodRadius`, and
the letter outline that emits the letter beams) therefore covered about four
times more of the frame, and beams merged into grey pools. Two changes: the
buffer on phones is now 0.32, and when a buffer is under 600 texels wide those
three settings scale down with it, so they cover the same share of the frame as
on a desktop (desktops from about 1,150px wide are unaffected).

Measured on an iPhone-sized render (beam width at half brightness, and frame
time relative to the build before the change):

| Phone light buffer | Beam width | Frame time |
|---|---|---|
| 0.26, no scaling (before) | 47 px | baseline |
| 0.26 + scaling | 42 px | 9% faster |
| 0.32 + scaling (default) | 39 px | 5% faster |
| 0.50 + scaling | 34 px | about 20% slower |

0.50 was briefly the default and made phones noticeably slower, so it is 0.32
now. Raise it if you prefer thinner beams to frame rate. Fewer ray samples would
also save time, but 14 samples brought back half again as much ripple along the
beams as 20, so `mobileRaySamples` stays at 20. Raise `mobileDitherPixelSize` for a chunkier,
deliberate halftone; lower it for a finer grid. These replace the hardcoded
phone overrides that were previously not adjustable.

## Mobile

The effect runs on phones. Devices matching `(hover: none)` or
`(pointer: coarse)` automatically drop to a 1.25 pixel-ratio cap, 16 ray
samples and a 0.22 occlusion buffer.

## Performance levers, in order of effect

Each of these is independent. Work down the list until the scroll is clean.

1. **`renderScale`** (0.85). The beauty pass renders at this fraction of screen
   size; the dither is applied afterwards at full resolution, so the grid stays
   crisp and the softness underneath is close to invisible. 0.7 still looks
   fine and cuts the most expensive pass to half its pixels.
2. **`maxFps`** (45). The spin is slow enough that 45 is indistinguishable from
   60, and the skipped frames are main-thread time handed back to Lenis.
   Setting 30 is very noticeable in cost and barely noticeable to look at.
3. **`maxPixelRatio`** (1.75). On a 2x display this is the difference between
   rendering 1.75x and 1.25x the CSS pixels in each direction — roughly double
   the fill rate. This is the biggest single number in the file. It sets the
   resolution of the figure, light and occlusion passes. The final composite
   always runs at a whole fraction of the screen's density (2x on a 2x screen),
   so the dither lands on exact pixels.
4. **`glass`**. Any value above 0 makes three.js run an extra transmission
   render plus a mipmap chain every frame. To find out what it costs you, set
   `ditherHero.set({glass: 0})` in the console and watch the scroll. If that
   is the bulk of it, the honest options are a lower value or no glass.
5. **`rayUpdateEvery`** (2). The occlusion pass pushes the whole model through
   a second geometry pass. 3 is still smooth for a slow spin.
6. **The model.** `dyno-lite.glb` is the same shape at 66k triangles instead of
   132k and 1.7 MB instead of 3.3 MB. It halves the geometry cost of *both*
   passes and the download. The trade is mild faceting in the reflections,
   which the dither partly hides.

Note that the two geometry passes cost the same regardless of `renderScale`
or `occlusionScale` — vertex work does not shrink with resolution. Only the
model itself and `rayUpdateEvery` touch that half of the budget.

## Performance

Four passes per frame: occlusion at 30% resolution, a 24-tap radial blur
at that same size, the beauty pass, then the grade-and-dither composite.
Only the beauty pass runs at full resolution.

- Scroll position is sampled inside the render loop, not from a scroll
  event. Smooth-scroll libraries such as Lenis animate scroll on their own
  rAF and fire events every frame; sampling once per rendered frame stops the
  two loops fighting. If `window.lenis` is exposed, its `animatedScroll` is
  read directly.
- When frames run long the beam passes are skipped more aggressively, so a
  busy main thread degrades the beams rather than the scroll.
- The occlusion and beam passes run every `rayUpdateEvery` frames (default
  2). Those two passes push the whole model through a second geometry pass,
  which is the expensive part of the frame; the beams change slowly enough
  that halving their rate frees the main thread during scrolling with no
  visible difference.
- Default pixel ratio cap is 1.50.
- Rendering starts `activateMargin` (default `75%` of the viewport) before the
  section reaches the screen, not when it arrives. The scroll spin accumulates
  from scroll deltas sampled in the render loop, so if the loop only woke on
  entry the spin visibly kicked in late — the figure would be turning at its
  resting speed and then jump. Scroll tracking also resets when the loop stops,
  so resuming never produces a single huge delta.
- Rendering pauses when the hero scrolls out of view and when the tab is
  hidden.
- Pixel ratio is capped at 1.75, so 4K displays don't render 4× the pixels.
- The environment map is drawn procedurally on a canvas — no texture
  downloads.
- Antialiasing is off; the dither makes it invisible anyway.

The model is a single mesh, so it's one draw call.

## The model

Your original was 38 MB and 1,318,980 triangles — a Substance 3D Stager
export. That would have dominated your load time.

`dyno.glb` is the same model decimated to 131,898 triangles, welded,
joined to one mesh, recentred on its bounding box, and compressed with
meshopt. 3.3 MB.

I chose meshopt over Draco deliberately: the decoder is about 25 KB and
decodes in milliseconds, where Draco's is roughly 200 KB and much slower.
For a hero that should feel instant, decode time matters more than the
last megabyte.

`dyno-lite.glb` is the same pipeline at 65,948 triangles / 1.7 MB. I
didn't ship it as the default because chrome amplifies faceting — the
decimation artefacts that are invisible on a matte render show up as
streaking in mirror reflections. Use it if load time beats fidelity.

## If nothing renders

- Check the browser console. A CORS error on the `.glb` is the usual cause.
- Confirm the JS is wrapped in `<script type="module">`.
- Confirm the importmap (block 1) appears before the script (block 3).
- Custom code only runs on the published site, not the Designer canvas.
