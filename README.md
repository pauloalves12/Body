# INNERVERSE

An interactive Three.js voyage that starts with a whole human body hovering in a dark
studio and ends inside a living, firing brain.

Open `index.html` in a browser — or serve the folder and visit it. There is no build
step, no bundler, and **no external assets**: every mesh, texture, material and motion
in the piece is generated procedurally in that one file. The only network request is
the pinned copy of Three.js declared in the import map.

```
python3 -m http.server 8080   # then open http://localhost:8080
```

## The journey

**Outside.** A stylised character hovers in a dark studio and breathes in real time —
the ribcage lifts, the belly follows a beat later, a heart pulses under the left ribs,
and the head rides the breath while it looks slowly around. Orbit it with the mouse.
Three gateways glow: the **ear**, the **nose**, the **mouth**.

**Inside.** Click a gateway (or use the buttons, or press `1` `2` `3`) and the camera
plunges through it, shrinking to microbe scale, and locks onto a spline flight:

| Route | What you fly through |
|---|---|
| **Ear** | A winding acoustic canyon → the eardrum, flexing with real standing waves → the hammer, anvil and stirrup → the spiral of the cochlea, lit by a travelling wave of hair cells |
| **Nose** | A kelp forest of thousands of swaying cilia → the turbinate hall → the olfactory bulb, whose receptors fire like fireworks as you pass |
| **Mouth** | The great cavern → stalactite teeth → the rolling landscape of the tongue with its glowing papillae → down the ribbed throat, surfacing beneath the brain |

**The cortex.** Every route ends the same way: the tissue dissolves and the brain is
revealed — not grey matter, but a dark cosmos of thought. Thousands of neurons wired
into pathways, tens of thousands of impulses racing along them in blue and gold,
thought-waves sweeping through at intervals. A fact card appears, written for a
curious child. **Zoom out** (or `Esc`) reverses the whole flight and returns you to the
breathing body.

## How it is built

Everything is one HTML file, organised top to bottom:

- **The character** is assembled from ordinary primitives — a lathed torso,
  tapered cylinders with sphere joints for the limbs, spheres for the skull,
  jaw, cheeks and button nose, a spherical cap per eyelid, torus arcs for the
  hair and for the smile. Each eye is a sclera, an iris and a pupil sphere with
  a tiny glint, aimed slightly inward so the gaze meets yours. Every part is
  baked into its final place in geometry space rather than positioned by a mesh
  transform, so one shared material breathes the whole figure from a single
  vertex shader and everything sharing a material merges into one draw call.
  The head sits in its own group pivoted at the neck, so it rides the breath
  and looks slowly around.
- **Tissue** is a custom shader: simplex-noise displacement plus a shared heartbeat in
  the vertex stage; in the fragment stage a lamp riding on the camera, a wet specular,
  and branching vessels found at the zero-crossings of two drifting noise fields. The
  vessels are thinner than the surrounding wall, so the instanced blood cells rushing
  underneath show through them.
- **Instancing** carries the crowds: cilia and hair cells (thousands, swaying on the
  GPU from per-instance attributes), papillae, teeth, receptors, blood cells, neurons.
- **Impulses** in the brain are a single `Points` draw call — each spark stores the two
  ends of its pathway and computes its own position from the clock in the vertex shader,
  so tens of thousands of them cost nothing on the CPU.
- **The camera** is a small state machine (`intro · idle · dive · travel · finale ·
  rise · surface`) that eases FOV, banks into turns from the spline's curvature, adds a
  hand-held tremor scaled by speed, and slows down at each set piece for its caption.
- **Post** is `EffectComposer` with `UnrealBloomPass` and `OutputPass`, retuned per
  mode. `devicePixelRatio` is clamped to 2, and if the first seconds average under
  40fps the renderer quietly drops to a lower ratio.

## Controls

| | |
|---|---|
| Drag / scroll | Orbit and zoom the body |
| Click a glowing gateway | Dive in |
| `1` `2` `3` | Ear · nose · mouth |
| Zoom out button / `Esc` | Fly back out |

`window.INNERVERSE` exposes the state machine, camera, routes and brain for tinkering
from the console.
