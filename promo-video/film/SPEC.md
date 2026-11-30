# SPEC — Zencode promo (storyline A, "You think it. We build it.")

```text
GOAL:    a potential client sees the range of real work in half a minute and remembers
         "you think it, we build it", then knows where to go (zencode.my).
OUTPUT:  HyperFrames, 1080 x 1920, 30 fps
TIME:    32.6 s x 30 = 978 frames. No music yet (see "Sound"), so cuts follow the read time.
LOOK:    ground aubergine #2d2627, ink cream #fffdf5, accent coral #e45258.
         Phase-B colour fields alternate full-bleed coral and cream; no gradients, no texture.
         Display: Barlow Condensed 800, uppercase, 232 px (12% of frame height), tracking -1.8%,
         line-height 0.9. Blank words 168 px. Quote: Barlow Condensed 700, 112 px.
         Small text: Outfit 300/600, 32-46 px. Left-aligned on a 60 px margin, never centred.
         Medium: real screenshots in plain cards, radius 20 px, shadow 0 30 70 at 38%.
         Stickers: the site's own die-cut client logos, tilted 2-4 degrees.
OBJECTS: real project screens only (Phyziolab, Eissya Physio, PCMS, Ancora AI, Musaed),
         the site's logo stickers, the Zencode lockup (assets/fullLogoV2.svg).
MOTION:  arrivals expo.out 0.42-0.75 s; exits power3.in 0.24 s; colour flood power2.inOut 0.42 s;
         stickers back.out(1.6) 0.3 s (damping about 0.5); screen drift sine.inOut for the hold.
         Staggers: title lines 70-90 ms, cards 100 ms, stickers 90 ms, quote words 95 ms.
SHOTS:   0.0-4.0   b1  "YOU THINK / A WEBSITE" on frame 0; flip at 1.4 to coral, Phyziolab rises
         4.0-7.6   b2  "A PRACTICE PORTAL"; flip at 1.15 to cream from the right, Eissya Physio
         7.6-11.2  b3  "AN OPERATIONS SUITE"; coral from below, PCMS
         11.2-14.8 b4  "AN OFFSHORE PLATFORM"; cream from the left, Ancora AI
         14.8-18.4 b5  "AN AI ASSISTANT"; coral from below, Musaed in English and Arabic
         18.4-22.0 logos  "IN GOOD COMPANY." and fifteen stickers slapped on
         22.0-27.6 quote  PCMS owner's words, faint to ink word by word, last two words coral
         27.6-32.6 end    "YOU THINK IT. / WE BUILD IT.", lockup wipes in, tagline, zencode.my
BANNED:  glow, particles, gradients, glass; centred layouts; fade-and-slide-up on everything;
         titles that drift after landing; a title over a dimmed screenshot; invented UI;
         any claim or number that is not on the website; the logo before the end card.
QA:      0.0 (thumbnail reads), 2.5, 6.0, 9.6, 13.2, 16.8 (each project legible, label inside
         the safe band), 20.5 (stickers), 26 (quote and attribution), 31.5 (end card).
```

Platform safe band (1080 x 1920): nothing in the top 168 px; all words between 168 and 1330 px;
below 1330 px only screens and stickers.

Copy sources: tagline and "Websites, software and useful AI." from `content/site.mjs`;
project names and types from `content/projects.json` / `flagship-projects.json`;
"In good company." from the home page; the quote from `content/testimonials.mjs` (the `short` cut).
