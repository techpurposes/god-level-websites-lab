# Workflow: scroll-scrubbed cinematic hero (the viral "3D scroll site")

Order of operations, with what goes INTO the AI and what comes OUT.

| # | Step | Tool (free option first) | Input | Output |
|---|------|--------------------------|-------|--------|
| 1 | Reference | Awwwards, Godly, Pinterest | your taste | 2-3 reference screenshots |
| 2 | Write two image prompts (start frame, end frame) | any LLM | references + brand brief | 2 prompts |
| 3 | Make the two stills | Nano Banana (Google AI Studio has a free tier) | prompts, 16:9, 2K, plain background | start.png, end.png |
| 4 | Write one motion prompt (single slow camera move, no cuts) | any LLM | the two stills | 1 prompt |
| 5 | Make the clip | Kling / Veo / Seedance (paid credits; free tiers are small) or ffmpeg for a free test | stills + prompt | hero.mp4 (4-7 s) |
| 6 | Cut into frames | ffmpeg | hero.mp4 | frames/*.webp |
| 7 | Build the page | agent (Codex / Claude Code) + GSAP ScrollTrigger + Lenis | frames + this file | index.html |
| 8 | Fix | agent | screenshots | gradient mask on edges, text contrast, compress, mobile |
| 9 | Deploy | Cloudflare Pages direct upload (zip) | folder | https://<name>.pages.dev |

Step 6:
    ffmpeg -i hero.mp4 -vf "fps=8,scale=1280:-2" -c:v libwebp -quality 70 frames/f_%03d.webp
Step 9 (zip keeps file names intact, unlike one-by-one browser uploads):
    cd site && zip -r ../site.zip .   # then Cloudflare > Workers & Pages > Create > Pages > Upload assets
Or with a token: `npx wrangler pages deploy site --project-name NAME`

Measured in test 1: 90 frames at 15 fps = 10.85 MB / 95 requests; 48 frames at 8 fps = 5.4 MB. Scrubbing a <video> by currentTime did not move on a server without HTTP Range support; frames work anywhere.
