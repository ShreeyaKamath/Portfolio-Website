You are working in a local clone of my GitHub profile repo (ShreeyaKamath/ShreeyaKamath). It contains index.html (a single-file interactive portfolio: WebGL ocean/moon/stars shader, SVG project constellations, project panel), README.md (profile README) and assets/*.svg (README banner and constellation illustration).

THEME: "Where Stars Meet The Sea" — a peaceful, realistic, cinematic midnight ocean in layered blues (#050D1B, #0B1933, #142C50, #24466A, #102B42, #7398BD, #D6E4F2, #F1E9DA).

RULES
- Work locally only. Do not commit, push, deploy or open PRs until I approve.
- Do not rebuild from scratch or remove working features. Make focused improvements.
- Never change my text: heading "Where Stars Meet The Sea", name, tagline, interests line, the About Me paragraph (exactly once, character for character), the closing quote (once).
- Keep the Komarev counter URL and username exactly: https://komarev.com/ghpvc/?username=ShreeyaKamath&label=visitors&color=536d86&style=flat-square. Never fabricate a count.
- No contribution graphs, stats cards, trophies, badges, mascots, music, cursor trails or extra sections. Only the five verified public projects already listed.

TASKS
1. Serve the folder locally (e.g. `python -m http.server 8000`), open it with Playwright/Chrome, and screenshot at 1920, 1440, 1280, 768 and 390 px widths. Save to _local/shots/.
2. Inspect the screenshots honestly and fix anything weak: square or pixelated star glows, crowded sky, constellations overlapping the heading or moon, flat or too-dark ocean, a narrow or harsh moonlight reflection, clipped or overlapping text, poor contrast, cramped mobile layout.
3. Verify cursor ripples: they must appear at the true pointer position on the water only (not over sky, text or buttons) and must bend the water surface and moon reflection, not be glowing rings. Verify touch works.
4. Verify constellations: lines hidden by default, hover/focus reveals one constellation and its name, click opens the panel, Escape closes it, "Explore constellations" toggles all on/off, keyboard Tab/Enter works.
5. Verify the visitor counter image loads from the served page (check the network request). If it fails, find the real cause and fix it; keep the quiet fallback.
6. Check reduced-motion, Pause motion, no-WebGL fallback and frame rate (adapt render scale if slow).
7. Regenerate assets/where-stars-meet-the-sea.svg so it matches the website as closely as possible (palette, moon, star density, moonlight path). Keep it self-contained, animated with SMIL/CSS only, under ~100 KB, with no scripts and no external references.
8. Report: what you tested, before/after screenshots, what you changed, and remaining limitations. Do not claim anything you did not actually run.
