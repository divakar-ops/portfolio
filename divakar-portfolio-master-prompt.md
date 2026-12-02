# MASTER PROMPT: Divakar's Scroll-Story Graphic Design Portfolio (v2)

> Copy everything below this line into Claude (or any AI coding assistant) to generate the website.

---

## 1. ROLE & GOAL

You are a senior front-end developer with a strong design eye and years of experience shipping award-level portfolio sites. Build a **single-page, scroll-driven storytelling portfolio website** for **Divakar**, a self-taught graphic designer. The site tells his story through scroll: from a childhood photo, through the career paths elders suggested to him, to who he actually became.

Deliver **one self-contained `index.html` file** (inline CSS and JS) that I can open directly in a browser. Do not use a build step.

The finished site must read as **hand-crafted by an experienced developer**, not generated. Section 3A (Craft Standards) is a hard requirement, not a suggestion.

## 2. TECH STACK

- Plain HTML, CSS, and vanilla JavaScript.
- **GSAP 3 + ScrollTrigger** loaded from cdnjs (pin an exact version, e.g. `3.12.5`). Use `ScrollTrigger` with `pin: true` and `scrub` for the story sections. Use `gsap.matchMedia()` for responsive and reduced-motion variants.
- Google Fonts allowed, loaded with `preconnect`, `display=swap`, and proper fallback stacks (see Section 3A for the font choices).
- No frameworks, no localStorage, no remote images. Use the placeholders defined in Section 9.

## 3. OVERALL CONCEPT & VISUAL DIRECTION

- **Mood:** playful, personal, confident, a little cheeky. Think comic-book speech bubbles meeting editorial design.
- **Palette:** off-white paper background (`#F6F1E7`), ink black (`#0B0B0B`), and one punchy accent (electric yellow `#FFD400` or tomato red `#FF4B2B`; pick one and commit). Define all colours as CSS variables on `:root`. Playing-card colours (Section 5) are a separate, muted set used only inside the cards.
- **Speech bubbles:** rounded rectangles with a small tail, 3px black border, hard drop shadow (`6px 6px 0 #0B0B0B`), accent or white fill. Each bubble "pops" in with a scale + slight rotation overshoot (`back.out(1.7)`). Draw the tail with a pseudo-element or inline SVG so it is crisp and attached cleanly to the bubble border, with no visible seam.
- **Silhouettes:** flat solid-black human silhouettes (inline SVG, 4–6 different poses/body types: standing, arms crossed, pointing, holding a briefcase, holding a stethoscope, etc.). Use SVG `<symbol>` / `<use>` so they scale crisply. Shapes should be well drawn with believable proportions, not blobby or stick-like.
- **Scroll hint:** a small animated "scroll" indicator at the bottom of the hero that disappears after the first scroll.

## 3A. CRAFT STANDARDS (MUST NOT LOOK AI-MADE)

The site should feel like a studio-built portfolio. Follow all of these:

**Typography**
- Do **not** use Inter, Roboto, Arial, Space Grotesk, or system-default-looking type. Use this pairing:
  - **Display / bubbles:** *Bricolage Grotesque* (variable, weights 700–800, use the optical-size axis), with `letter-spacing: -0.02em` and `line-height: 0.95–1.05` on large sizes.
  - **Body / UI:** *Instrument Sans* (400/500/600).
  - **Editorial accent (sparingly, e.g. "and also…", small captions):** *Fraunces* italic.
- A real fluid type scale defined once as CSS variables with `clamp()` (e.g. `--step--1` to `--step-5`). No random one-off font sizes.
- Use `text-wrap: balance` for headings and `text-wrap: pretty` for paragraphs. Use proper typographic characters: real ellipsis `…`, curly quotes, and a true multiplication sign or arrow where needed. **Do not use em dashes in any visible copy.**

**Layout & spacing**
- One spacing scale (4/8px based) as CSS variables; one radius scale; one shadow style. Reuse them everywhere so the whole site feels consistent.
- Deliberate alignment on a clear grid. Generous whitespace. No elements that look randomly placed or centred out of habit.
- Avoid the usual AI-template tells: no purple/blue gradients, no gradient text, no glassmorphism, no emoji used as icons or decoration, no identical rounded cards with the same shadow repeated everywhere, no "Welcome to my portfolio" style filler copy, no lorem ipsum.

**Copy**
- Visible copy should sound like a person: short, specific, a bit of personality. Use only the text given in this brief; where more is needed (project descriptions, button labels), keep it plain and human.

**Code craft**
- Semantic, minimal HTML (no div soup), meaningful class names (BEM-style or similar, used consistently), CSS organised with `@layer` (reset, tokens, base, components, utilities), logical properties where sensible, no `!important`, no inline styles except for JS-driven values.
- JS wrapped in a single IIFE or module-style closure with small, named functions, a `CONFIG` object, and no dead code. Comments should explain *why* and mark sections; do not narrate obvious lines.
- Details that signal care: custom `::selection` colour, styled focus rings, `theme-color` meta, a proper `<title>`, meta description, Open Graph tags, an inline SVG favicon (a monogram "D"), custom (but subtle) scrollbar styling, and `color-scheme` declared.
- Micro-interactions should have purpose and consistent timing curves. No gratuitous animation on everything.

## 4. SECTION 1: THE SCROLL STORY (HERO)

This is one **pinned full-viewport stage** (`height: 100svh`, pinned for roughly `+=1400%` of scroll length) controlled by a single scrubbed GSAP timeline. Everything below happens **inside the same pinned stage**; the page does not visibly scroll until the story ends. Treat each numbered step as one "scroll step" (about 100vh of scroll distance each).

### Photo treatment (applies to every photo of Divakar in this section)
- **All photos of Divakar are transparent-background cutouts** (PNG or WebP with alpha), not framed rectangles or circles. There is **no photo frame, no circular crop, and no background box**: the cutout of Divakar stands directly on the stage.
- To make the cutouts feel designed and not pasted on, give each one:
  - a **sticker-style outline**: a thick white (or paper-coloured) edge that follows the cutout's shape, achieved with stacked `filter: drop-shadow()` calls (e.g. 4 offset drop-shadows of 0 blur) so it traces the alpha edge;
  - a soft contact shadow on the ground beneath the figure;
  - on the "current Divakar" cutout only, a **bold accent-colour shape** (a blob, arch, or burst) sitting behind him, slightly off-centre, for depth.
- Cutouts must be sized by height (e.g. `height: clamp(260px, 52vh, 520px)`, `width: auto`) so any aspect ratio works, and must preserve the alpha channel (never put them on an opaque background or `object-fit: cover` inside a clipped box).

### Step 0: Landing (no scroll yet)
- Centre of screen: the **cutout photo of Divakar as a kid**, standing on the stage with the sticker outline treatment, ~280px tall minimum, with a slight tilt.
- Beside/above the cutout: a speech bubble reading **"Hi I am Divakar"**, with its tail pointing at the kid's head.
- Subtle idle animation: the cutout gently floats, the bubble wiggles once on load.

### Step 1: First scroll
- **Everything stays exactly where it is.**
- A **second bubble** pops in below/beside the first reading **"and I am a…"**
- The ellipsis can animate (typing dots).

### Step 2: Second scroll (the silhouettes arrive)
- The kid cutout and both bubbles stay in place.
- **5–8 black silhouettes** slide in from **all sides** of the screen (left, right, top, bottom, corners), staggered. They begin small and partially cropped by the viewport edges, surrounding the kid like a crowd closing in.

### Step 3: Continued scrolling (the elders' suggestions)
- With **each scroll step**, a **new small speech bubble appears next to one silhouette**, one at a time, each with a different career that elders typically suggest. Use this order and text:
  1. "Become a **Doctor**"
  2. "Do **Engineering**, beta"
  3. "**Government job** is safest"
  4. "Be a **Lawyer**"
  5. "**CA** / Accountant"
  6. "**IAS officer**!"
  7. "Settle in a **Bank job**"
  8. "Why not **MBA**?"
- Bubbles should be **small** and slightly different in tilt so they feel like overlapping voices. Each new bubble should have a tiny shake on entry.
- **With every scroll step, every silhouette also grows larger** (scale increase of roughly 12–18% per step), pushing in on the kid so the feeling is *pressure closing in*. Silhouettes may overlap and spill beyond the viewport edges.
- Keep earlier bubbles visible so the screen gets progressively more crowded.

### Step 4: Blackout
- After the last bubble, the silhouettes keep growing until the **entire screen is covered in black** (use a scale-up or a circular `clip-path` expansion from the centre so it feels like the silhouettes merge into darkness). The kid cutout is swallowed by the black.
- Brief beat of pure black (about 0.5 of a scroll step) with nothing on it.

### Step 5: The reveal
- Out of the black, the **cutout photo of the current Divakar** fades/scales in at the centre, with the sticker outline and the accent-colour shape behind him.
- A speech bubble pops in beside him reading **"a self taught graphic designer"**. On the black background, bubbles are white/accent with a white border so they stay readable.
- Background transitions from black to the paper colour (`#F6F1E7`) with a fast radial wipe, or stays black; choose whichever looks better with the cutout, but be consistent.

### Step 6: Next scroll
- A new bubble pops in: **"and also…"**

### Step 7: Next scroll (jack of all trades)
- **Additional cutout photos of Divakar facing different directions** (looking left, looking right, three-quarter view, looking up, over-the-shoulder, etc.) appear on **both sides** of the main cutout, 2 on each side, in a fanned or staggered arrangement, each slightly rotated and sliding in from outside the viewport. Same sticker-outline treatment so the group feels cohesive.
- A final bubble appears: **"a jack of all trades"** (styled bigger and bolder than the others, as it's the punchline).
- Hold for a short beat, then release the pin so the user scrolls on to the next section.

### Sticky progress hint
A thin progress bar or small step dots at the edge of the screen showing story progress (optional but nice).

## 5. SECTION 2: THE DECK OF CARDS (WORK)

- A new **pinned full-viewport section**, with a section label such as **"Pick a card."**
- The cards must look **almost real**: like a photographed deck of premium playing cards on a table, not flat rectangles with text.

### Realism requirements
- **Proportions:** standard poker size, ratio **2.5 : 3.5**, with corner radius of about 4.5% of the card width.
- **Card stock:** warm off-white face (`#FBF8F1` or similar) with a very subtle paper-grain texture (inline SVG `feTurbulence` noise at low opacity) and a faint linen/embossed feel. Thin ink-coloured inner border inset from the edge, exactly like a real face card.
- **Card back:** a detailed, symmetrical ornamental pattern (lattice / guilloche / fine line-work built in SVG), a white margin around the edge, a rounded inner panel, and a central monogram "D" in a medallion. Use the brand ink + accent colours, with fine lines so it reads as printed, not flat.
- **The deck stack:** show real thickness. Use many thin stacked layers or a repeating-gradient edge so the side of the deck shows the individual card edges, with tiny random offsets/rotations (±0.4°) so the stack looks hand-squared, not CSS-perfect. Add a soft, layered, realistic cast shadow on the "table" beneath (multiple shadows with increasing blur, plus a slightly darker contact shadow).
- **Face cards (Jacks):** follow the traditional French-pattern court card layout:
  - corner indices (rank letter over suit pip) at **top-left and bottom-right (rotated 180°)**;
  - a **double-ended (mirrored) Jack figure** divided by a diagonal line, in the classic flat palette of deep red, navy blue, mustard yellow, black and cream, with outline strokes, a feathered cap, tunic detail, and the traditional weapon/prop (Jack of Spades holds a halberd; Jack of Hearts holds a leaf/axe);
  - small suit pips beside the figure;
  - a **centre title banner** across the middle of the card with the project category text ("Corporate Work" / "Passion Projects") in a refined serif or small-caps style, as if it were part of the card design.
  - Draw the Jack art as detailed vector SVG (not a stick-figure placeholder). Also expose `jackSpadesArt` and `jackHeartsArt` in `CONFIG` so I can replace them with my own illustration.
- **Lighting & materials:** a subtle glossy sheen (a diagonal gradient highlight that moves with the cursor/tilt), slightly rounded edge highlight, and a shadow that changes with the card's height above the table (bigger and softer when lifted).
- **Physics of the deal:** cards leave the deck along a slight arc (not a straight line), rotate a few degrees while travelling, and **flip in 3D** (`perspective` on the parent, `rotateY` 180°, `backface-visibility: hidden`) as they land, with a tiny settle bounce. Each ends at a slightly different small angle, like cards dealt by hand.

### Section behaviour
- **Initial state:** the realistic deck is stacked in the centre of the screen.
- **On scroll:** **two cards slide out from the deck and land below it**, side by side, each flipping from back to face as they land.
  - **Card 1: Jack of Spades**, title: **"Corporate Work"**
  - **Card 2: Jack of Hearts**, title: **"Passion Projects"**
- The deck remains visible above the two cards so it feels like they were dealt from it.

### Interactions
- Hover: card lifts, tilts toward the cursor (3D tilt using pointer position), sheen follows the cursor, shadow grows. Disable tilt on touch devices.
- Click/tap: the card expands into a **modal or full-screen panel** showing a **grid of project thumbnails** (placeholder images), each with project name, client/type, year, and a short description. Include a close button and `Esc` to close, with a focus trap and focus returned to the card on close.
- Provide a data array in JS (`corporateProjects`, `passionProjects`) so I can easily add real projects (title, year, role, description, image URL, optional link).

## 6. SECTION 3: CONTACT

- Full-height, dark (ink black) background with large heading: **"Let's make something."**
- Include (all as editable placeholders at the top of the file in a `CONFIG` object):
  - Name: Divakar
  - Role: Graphic Designer
  - Email (clickable `mailto:`)
  - Phone / WhatsApp (clickable `tel:` and wa.me link)
  - Location
  - Social links: Instagram, Behance, Dribbble, LinkedIn (icon + label, inline SVG icons drawn consistently at the same stroke weight and grid)
  - A **"Download Résumé"** button (placeholder link)
- Optional: a simple contact form UI (name, email, message) with a front-end-only success message (no backend). Style inputs properly (visible labels, focus states, validation messages), not browser defaults.
- Footer line: "© 2026 Divakar. Designed and built by me." with a back-to-top button.

## 7. MOTION & INTERACTION RULES

- Use **one master GSAP timeline per pinned section**, driven by `ScrollTrigger` (`scrub: 0.6`, `pin: true`, `anticipatePin: 1`). Position labels for each step (`step0`, `step1`, ...) so steps are easy to retime.
- Easing: `back.out` for pops, `power3.out` for slides, `power2.inOut` for the blackout. Use the same easing family consistently; don't mix random curves.
- Silhouette growth must be **cumulative** and tied to scroll progress, not time-based.
- Add smooth scrolling feel via CSS `scroll-behavior: smooth` only; do **not** hijack native scroll.
- Respect `prefers-reduced-motion`: replace the pinned animation with a simple stacked, static version of the story (each step shown in sequence as normal content).

## 8. RESPONSIVE & ACCESSIBILITY

- Fully responsive: desktop (≥1024px), tablet, and mobile (≤600px). On mobile, reduce silhouette count to 4–5, make bubbles smaller, and stack the side cutouts closer to the main cutout. Cards in the deck section scale down and sit side by side or slightly overlapped so both stay visible.
- Use `clamp()` for typography and `vw`/`vh` units for stage sizing; use `svh`/`dvh` where supported for mobile browser bars.
- Semantic HTML (`header`, `main`, `section`, `footer`), meaningful `alt` text on every image, `aria-label` on icon links, visible focus states, keyboard-closable modal with focus trap, minimum 4.5:1 text contrast.
- Hide purely decorative elements (silhouettes, card ornaments, accent shapes) from screen readers with `aria-hidden="true"`; also include a visually hidden text summary of the story for screen readers.

## 9. PLACEHOLDERS (DO NOT BREAK THE PAGE)

Since I'll swap in real assets later, define at the top of the JS a `CONFIG` object and use these placeholders (inline SVG/data-URI or CSS-generated blocks, not remote URLs).

**All photos of me are transparent-background cutouts.** Each image slot must work like this: `CONFIG` holds the file path (e.g. `assets/kid-cutout.png`); the page tries to load it; if the file is missing or fails to load, it automatically shows the placeholder below instead. When the real PNG/WebP loads, the placeholder disappears and the cutout is rendered with the sticker outline treatment from Section 4.

| Asset | Config key | Placeholder (shown until a real cutout is supplied) |
|---|---|---|
| Childhood photo (cutout, transparent PNG/WebP) | `kidPhoto` | A **transparent-background** child-sized body-and-head outline drawn with a dashed 3px ink stroke and no fill (so it clearly shows "a cutout goes here"), with a small label "Kid cutout (transparent PNG)". No grey box, no circle, no emoji. |
| Current photo (cutout, transparent PNG/WebP) | `currentPhoto` | A **transparent-background** adult half-body outline in a dashed ink stroke with no fill, labelled "Current cutout (transparent PNG)". |
| Side photos (4 cutouts) | `sidePhotos[]` | Four transparent dashed-outline figures, each labelled "Looking left", "Looking right", "Three-quarter", "Over the shoulder". |
| Jack of Spades / Hearts art | `jackSpadesArt` / `jackHeartsArt` | Built-in detailed SVG Jack illustrations (see Section 5). Replace with my own SVG/PNG if desired. |
| Project images | `corporateProjects[].image` / `passionProjects[].image` | Neutral blocks with project title |
| Contact details | `contact{}` | `hello@divakar.design`, `+91 00000 00000`, `Mumbai, India`, `#` for socials |

Add a clear comment block explaining **exactly where and how to replace each placeholder** (e.g. change the `src` value in `CONFIG`), plus a short note on how to prepare the cutouts: export as PNG or WebP with transparency, trimmed tightly to the figure, around 1200px on the long edge, with a clean edge (no white halo).

## 10. CODE QUALITY

- Clean, well-organised code with section dividers in CSS and JS (e.g. `/* ===== SECTION NAME ===== */`), following the craft standards in Section 3A.
- All timings, bubble texts, colours, and silhouette counts should be easy-to-edit constants at the top.
- No console errors. Test that the page works when images are missing (placeholders appear, nothing breaks).
- Performance: use `transform` and `opacity` only for animation, `will-change` sparingly, SVG silhouettes reused via `<symbol>` / `<use>`. Stacked `drop-shadow` filters on cutouts should be applied to a static wrapper where possible so scrubbing stays smooth.

## 11. ACCEPTANCE CHECKLIST

Before finishing, verify and confirm each of these:

**Story**
- [ ] Hero shows the **transparent cutout** of kid Divakar centred (no frame, no circle, no box) with bubble **"Hi I am Divakar"**.
- [ ] First scroll adds **"and I am a…"** with nothing else moving.
- [ ] Second scroll brings silhouettes in from all sides.
- [ ] Each following scroll adds one career bubble (Doctor, Engineer, etc.) **and** enlarges all silhouettes.
- [ ] After the last bubble the whole screen turns black.
- [ ] Current Divakar **cutout** appears with the accent shape behind and **"a self taught graphic designer"**.
- [ ] Next scroll adds **"and also…"**.
- [ ] Next scroll reveals side cutouts facing different directions plus **"a jack of all trades"**.

**Cards**
- [ ] Deck is centred, shows realistic thickness, paper texture, ornamental back, and a layered table shadow.
- [ ] Scrolling deals out **Jack of Spades (Corporate Work)** and **Jack of Hearts (Passion Projects)** along an arc with a 3D flip.
- [ ] Faces look like genuine court cards: corner indices, mirrored diagonal Jack, pips, centre banner, inner border.
- [ ] Hover tilt and sheen work; clicking a Jack opens that category's project grid; `Esc` closes it.

**Craft**
- [ ] Fonts are Bricolage Grotesque, Instrument Sans and Fraunces (with fallbacks); no Inter/Roboto/Arial/Space Grotesk.
- [ ] No emoji used as icons, no gradient text, no purple gradients, no glassmorphism, no em dashes in visible copy.
- [ ] One consistent spacing, radius, shadow and easing system across the site.
- [ ] Favicon, meta tags, `::selection`, focus rings and `theme-color` are set.
- [ ] Every image slot falls back to its transparent dashed-outline placeholder when the file is missing.

**Technical**
- [ ] Contact section includes all details and working links.
- [ ] Works on mobile, supports reduced motion, and has no console errors.

## 12. OUTPUT FORMAT

1. Output the complete `index.html` in a **single code block**.
2. After the code, give a short **"How to customise"** list (swap cutout photos, edit bubble text, add projects, replace Jack artwork, change colours, adjust scroll speed).
3. Mention any assumptions you made.

If anything in this brief is ambiguous, make the most sensible creative choice and note it. Do **not** ask me questions before building.
