# Scroll Drama

Give the visitor something worth following across the cut. A fade-in has already auditioned.

## Prerequisites

Use this for a motion-led website when you can work in the existing project. Inspect supplied art and the project's preview command. No account or third-party animation package is required.

## Instructions

1. Compose a still and identify the contour to follow.
2. Connect one reversible transition to the host page.
3. Check intermediate frames and a reduced-motion version before handing off.

### Direct the page

- Read the brief, project conventions, real content, fonts and usable assets. Preserve the existing language, working flows, routes, analytics boundaries, design tokens and build system. If asked to build, implement and run the experience. If asked for critique, diagnose the actual interaction and propose a precise change.
- Take a reference apart into relationships. What stays still? What crosses the headline? Which contour survives the transition? How does the next section receive it? Inspect the live interaction when available. Describe uncertainty when you only have a still. Create original art or use licensed or supplied material. Carry over the mechanism without cloning the brand or composition.
- Pick a visual subject from this brief, a verb it can physically perform, and a useful destination. For a watch, a knurled crown can roll into the size selector. For logistics, a route can straighten into the delivery timeline. For a reading site, a printed margin can become the chapter index. See [shot recipes](https://github.com/hemreduru/scroll-drama/blob/main/skills/scroll-drama/references/shots.md) when choosing or varying a transition.
- Compose a striking still at rest, an intentional overlap halfway through, and a legible landing. Decide framing, depth order, material, light, title width, palette and one main action at both wide and narrow sizes. If the still is generic, fix art direction before motion. Use actual copy lengths. Keep the primary action reachable without playing a sequence.
- Map each important beat to a driver, a progress interval, the property that changes, a resting pose and a reduced-motion equivalent. An internal note is enough. Use contrast in pace. Let a dense sequence land in a quiet reading area. Give each scene a reason to exist. Avoid distributing identical scroll reveals across every heading or adding an unrelated canvas because a library is installed.

### Build with the host

Start with content in document order and a complete static composition. Enhance one transition end to end before spreading a visual motif. Match the user's requested programming language and project architecture. A server-rendered page can keep its templates and use CSS, SVG or a small client-side island. A no-script brief can use progressive CSS with a static fallback. See [runtime choices and wiring](https://github.com/hemreduru/scroll-drama/blob/main/skills/scroll-drama/references/runtime.md) for native CSS, JS, component frameworks, GSAP, Motion and 3D.

- Scroll controls reversible position. Time controls brief feedback. Pointer input adds small depth cues with focus and touch alternatives. Keep native scrolling, selection, zoom, links, history and keyboard navigation. Provide a bypass for long pinned sequences. Never require dragging alone to get content.
- Give each animated property a single owner. Put layout, scroll transform and pointer tilt on separate nodes when their coordinate systems differ. Sample from absolute progress. Verify a deep link or restored scroll position works before the first input.
- For a native sticky scene, adapt [scene.mjs](https://github.com/hemreduru/scroll-drama/blob/main/skills/scroll-drama/assets/scene.mjs) if useful. It is an optional browser module. Copy it into the target's asset pipeline, test it there, and dispose it on teardown. No library or external download is required by this skill.
- Make the quiet path intentional. Honor the system's reduced motion preference at load and on change. Remove long pins, forced travel, continuous spin and nonessential pointer effects. Present key poses and meaningful content in flow. Supply controls for persistent movement and keep sound opt-in.
- Use small, sharp assets, reserve space and check the actual frame cost. Stop drawing when offscreen or idle. Replace expensive effects on weak devices with a strong still or a cheaper composition.

### Watch the cut

Run the project's checks. When browser access is available, inspect the output at desktop and phone sizes, including midpoint, fast reverse, keyboard, touch and reduced motion. Verify the primary action, short viewports, late loading, resizing and navigation away and back. Use [the review pass](https://github.com/hemreduru/scroll-drama/blob/main/skills/scroll-drama/references/review.md) to diagnose failures. Fix clipping, jump cuts, unreadable frames and broken interactions before adding polish.

Report the implementation, how to trigger the defining effect, what was tested and what remains unverified. Keep the site's copy in the client's voice. The sarcasm belongs to this project unless the brief asks for it.

## Error handling

If the page jumps after a resize, measure the untransformed track again. If it loses its subject halfway, redraw the midpoint before adjusting easing. If a browser cannot draw the effect, keep the poster, heading and action visible. If the test browser is unavailable, state which checks remain.

[Project and full package](https://github.com/hemreduru/scroll-drama) · [Interactive examples](https://hemreduru.github.io/scroll-drama/#editions)

## MIT License

Copyright (c) 2026 hemreduru

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
