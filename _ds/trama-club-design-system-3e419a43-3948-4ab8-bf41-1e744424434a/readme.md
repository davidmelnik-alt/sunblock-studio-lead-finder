# Trama Club Design System

> **"El match que tu closet esperaba"** — Conectamos tu ropa con personas que saben arreglarla, ajustarla y devolverla al ruedo.

---

## Company & Product Context

**Trama Club** is a two-sided web platform that connects people who have garments needing repair with skilled seamstresses and tailors (*costureras y modistas*). Think of it as a community marketplace for clothing repair and alteration — driven by the idea that there's plenty of clothing to fix and plenty of people who know how, they just can't find each other.

**Users:**
- **Customers** — people with garments needing repair (ruedos, botones, cierres, ajustes, transformaciones)
- **Service providers** — costureras, modistas, tailors who gain visibility and grow their practice

**Nav sections:** home · arreglos · costureras · el club · sobre trama · FAQ

**Product surfaces:** Marketing homepage (primary). App TBD.

---

## Sources

| Resource | Location / Notes |
|---|---|
| Figma file | `home trama.fig` — uploaded directly (no public URL). Full homepage design. |
| Font: Clash Display | `ClashDisplay_Complete.zip` — uploaded but inaccessible at build time; CDN fallback via Fontshare |
| Font: Satoshi | `Satoshi_Complete.zip` — uploaded but inaccessible at build time; CDN fallback via Fontshare |
| CDN fallback | `https://api.fontshare.com` (Clash Display + Satoshi) |

> ⚠️ **Font note:** The project references local font ZIPs. The CDN (Fontshare) is used as a fallback. To swap in the licensed files, extract `.woff2` files from each ZIP into `assets/fonts/`, then replace the `@import url(...)` lines in `tokens/fonts.css` with `@font-face` rules.

---

## CONTENT FUNDAMENTALS

**Language:** Spanish (Latin American). All UI copy is in Spanish.

**Tone & voice:**
- Warm, approachable, community-driven — like a knowledgeable friend, not a brand
- Uses *second person informal* ("tu closet", "tu prenda", "quieres resolver")
- Brand speaks in *first person plural* ("conectamos", "ayudamos", "la red")
- Playful wordplay around clothing / sewing metaphors: *"síguenos el hilo"*, *"volver al ruedo"*, *"las manos correctas"*

**Casing:** Sentence case for all headings. No ALL CAPS except the CLUB acronym in the logo.

**Copywriting patterns:**
- Headlines: punchy, evocative, problem-first — *"tu closet tiene asuntos pendientes"*
- Body: concrete, specific — names actual garment problems (ruedos, botones, cierres, ajustes) rather than generic "services"
- CTAs: direct action verbs with no filler — *"buscar mi match"*, *"unirme a la red"*, *"conoce la red"*, *"servicios"*
- Avoid exclamation marks; use calm confidence
- No emoji in UI copy

**Examples of brand voice:**
- ✅ *"ruedos eternos, botones desaparecidos, cierres en crisis y prendas que todavía quieren volver"*
- ✅ *"no falta ropa por arreglar ni personas que sepan hacerlo: falta una forma clara de encontrarlas"*
- ✅ *"hay manos reales, historias reales y talento que merece estar en movimiento"*
- ❌ *"Find the perfect seamstress for your garment repair needs today!"*

---

## VISUAL FOUNDATIONS

### Colors
| Token | Value | Usage |
|---|---|---|
| `--color-cream` | `rgb(254,249,238)` | Universal page background |
| `--color-green` | `rgb(18,123,64)` | Brand primary — large dark sections, step circles |
| `--color-orange` | `rgb(252,118,57)` | Primary CTA buttons, hero stripe |
| `--color-pink` | `rgb(205,29,128)` | Secondary accent, hero stripe, secondary buttons |
| `--color-blue` | `rgb(53,167,255)` | Tertiary CTA ("conoce la red") |
| `--color-blue-deep` | `rgb(42,140,255)` | B in CLUB logo |
| `--color-black` | `rgb(0,0,0)` | Body text on light backgrounds |
| `--color-charcoal` | `rgb(63,62,59)` | Muted text, step titles |
| `--color-white` | `rgb(255,255,255)` | Text on dark/colored backgrounds |

### Typography
- **Headings:** Clash Display Bold — 65px (hero), 48px (section), 32px (sub-section)
- **Subtitles / Step labels:** Satoshi Black (900) — 28px
- **Button labels:** Satoshi Black (900) — 28px. Never change weight on buttons.
- **Body copy:** Satoshi Regular (400) — 23–28px, line-height 1.5
- **Nav links:** Satoshi Black (900) — 20px
- **Micro labels:** Clash Display Bold — 12px

### Layout & Spacing
- Wide desktop design (max ~1920px) — large left margins (~150px from edge)
- Sections use generous vertical padding (80–120px)
- Content splits tend to be 50/50 or 60/40 horizontal

### Visual Motifs
1. **Vertical stripe hero** — alternating orange + pink columns, full-bleed (22 stripes). The brand's most distinctive pattern.
2. **Checkerboard** — green + white 20px squares, used as a card border/background accent
3. **Colored circles** — 142px diameter for step indicators (pink → orange → green); 28–48px for social footer icons
4. **Pill buttons** — border-radius 156px. This is a signature shape — never use square or rounded corners for buttons.
5. **Brush strokes** — decorative hand-drawn marks overlaid on hero text (from Figma BRUSH layer nodes)

### Backgrounds
- Main: cream (`--color-cream`) — nearly always the page base
- Hero: full-bleed vertical stripe pattern (orange + pink)
- Community section: full-bleed dark green (`--color-green`)
- Cards: cream or white (inside checkerboard frame)

### Animations & Interactions
- No page animations defined in Figma
- **Button hover:** opacity → 0.85
- **Button press:** scale(0.97), duration 0.1s ease
- **Transitions:** 0.15s ease for color/opacity changes

### Borders & Shadows
- Almost no visible borders — separation by background color change
- No drop shadows on components — the design is flat
- Checkerboard pattern acts as a visual frame/border for cards
- Ghost button uses 2px solid black border

### Corner Radii
- Buttons: `156px` (pill)
- Cards: `16px`
- Circles/avatars: `50%`
- Badges: pill (`156px`)

### Imagery
- Warm, natural tones — photos show clothing/sewing/hands
- 1 gallery photo in design (`assets/gallery-photo.png`, 1448×1086px)
- No AI-generated or stock imagery feel — community/artisanal quality

---

## ICONOGRAPHY

**No dedicated icon system.** The design avoids icon fonts and SVG icon packs entirely.

**What's used instead:**
- **Colored circles** as step indicators and social media icons (solid filled circles, no pictograms)
- **SVG arrows** for carousel navigation (`assets/arrow-left.svg`, `assets/arrow-right.svg`)
- **CLUB logo glyphs** — custom SVG letter-forms for C, L, U, B in the logo

**Social icons in footer:** Four colored circles (pink, orange, green, blue) — no platform icons shown. Minimal approach that keeps the visual language consistent with the brand palette.

**Usage rule:** If you need an icon, first consider using a colored circle or a text label. If a pictogram is truly needed, use a thin/light weight SVG icon that complements the Satoshi typeface. Never use emoji as icons.

---

## File Index

```
styles.css                         Root CSS entry point (@imports only)
tokens/
  fonts.css                        Fontshare CDN @imports (Clash Display + Satoshi)
  colors.css                       Color tokens (:root custom properties)
  typography.css                   Type scale + font family tokens
  spacing.css                      Spacing scale, radii, shadows
assets/
  logo.svg                         Full lockup — light variant (black trama)
  logo-white.svg                   Full lockup — dark variant (white trama)
  arrow-left.svg                   Carousel left arrow
  arrow-right.svg                  Carousel right arrow
  gallery-photo.png                Gallery/carousel hero photo (1448×1086)
components/
  core/
    Button.jsx + .d.ts             Pill-shaped CTA button (5 variants)
    Badge.jsx + .d.ts              Filled pill label
    Tag.jsx + .d.ts                Outline chip / filter
    Card.jsx + .d.ts               Content card (default / checker / dark)
    Logo.jsx + .d.ts               Full logo React component
    Dot.jsx + .d.ts                Colored circle accent
  Frame1.jsx                       Materialized Figma homepage frame
  Group1.jsx                       Materialized Figma logo group
guidelines/
  colors-primary.card.html         Brand palette swatches
  colors-club.card.html            CLUB logo colors
  type-display.card.html           Clash Display specimens
  type-body.card.html              Satoshi specimens
  spacing.card.html                Spacing scale + radii
  patterns.card.html               Stripe, checker, dot patterns
  brand-logo.card.html             Logo on light + dark bg
ui_kits/
  website/
    index.html                     Interactive homepage recreation
SKILL.md                           Agent skill definition
```

---

## Components

| Component | Variants | Notes |
|---|---|---|
| `Button` | primary · secondary · tertiary · green · ghost | Always Satoshi Black 900, always pill |
| `Badge` | orange · pink · green · blue · cream · black | Filled pill label |
| `Tag` | black · orange · pink · green (+ active state) | Outline chip for filters |
| `Card` | default · checker · dark | Cream / checkerboard / green backgrounds |
| `Logo` | light · dark | Full SVG lockup, scalable |
| `Dot` | pink · orange · green · blue · black · cream | Colored circle accent |

---

## UI Kits

- **`ui_kits/website/`** — Marketing homepage recreation. Includes: NavBar, Hero (stripes), How-It-Works (3 steps), Gallery carousel, Checkerboard feature card, Community section (dark green), Footer with social dots.
