---
name: scroll-scrub-hero
description: Build a scroll-scrubbed hero section from a video clip using ffmpeg frames, GSAP ScrollTrigger (pin + scrub) and Lenis. Use when asked for a cinematic, scroll-driven, "3D-feeling" hero without real 3D.
---
# scroll-scrub-hero
1. Get a clip (`hero.mp4`). If none exists, ask for one; do not fake it with stock footage.
2. `ffmpeg -i hero.mp4 -vf "fps=8,scale=1280:-2" -c:v libwebp -quality 70 frames/f_%03d.webp`
3. Create `index.html`: a 100vh pinned section containing one `<canvas>`; preload all frames into `Image` objects; `ScrollTrigger.create({trigger, start:'top top', end:'+=300%', pin:true, scrub:true, onUpdate: s => draw(Math.round(s.progress*(N-1)))})`; draw with cover-fit math; wire Lenis to `ScrollTrigger.update` through `gsap.ticker`.
4. Put copy overlays on separate absolutely positioned layers whose opacity is set from `progress` ranges; keep text over a dark gradient mask for contrast.
5. Check: no horizontal scroll at 390px, first frame visible before load completes, total weight reported to the user.
6. Run `npx --yes impeccable detect index.html` and fix findings.
