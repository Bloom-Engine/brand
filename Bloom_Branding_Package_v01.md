# BLOOM — Branding Package

**Bloom Engine · Bloom Garden · Brand Guidelines v0.1**

Skelpo GmbH · March 2026

---

## 1. Brand Architecture

Bloom is a two-level brand:

| Brand | Role | Relationship |
|---|---|---|
| **Bloom Engine** | The native TypeScript game engine | The platform — developer-facing |
| **Bloom Garden** | The flagship showcase game | The proof — player-facing |

Both share a visual language but have distinct identities. Bloom Engine is the parent brand. Bloom Garden is the first "child" — future games and projects can follow the same pattern (Bloom [Name]).

The connection to Perry is present but not dominant: **"Powered by Perry"** appears as a subtle credit, never as a co-brand. Perry is the compiler; Bloom is the experience.

---

## 2. Logo Concept

### 2.1 Bloom Engine — Primary Mark

**The symbol:** A stylized flower/bloom seen from above — five petals arranged radially around a center dot. The petals are geometric (rounded triangles or teardrop shapes), not realistic. The overall shape fits in a circle, like an app icon.

**Key properties:**
- Works at 16×16px (favicon) and 512×512px (app icon)
- Recognizable as a silhouette (single color)
- The center dot can subtly reference a "play button" or "origin point" — the center of a coordinate system
- The five petals can optionally map to the five target platforms (macOS, Windows, Linux, iOS, Android) in marketing materials — but this is never explicit in the logo itself

**Logomark variations:**
- **Icon only** — the flower symbol, used for favicons, GitHub avatars, small badges
- **Horizontal lockup** — icon + "Bloom Engine" wordmark, used for documentation headers, website
- **Stacked lockup** — icon above "Bloom Engine" wordmark, used for splash screens, social cards
- **Wordmark only** — "Bloom" in the brand typeface, used when space is tight (CLI output, package headers)

### 2.2 Bloom Garden — Game Mark

**The symbol:** The same Bloom flower, but with a single leaf added to the stem — turning the abstract engine logo into a literal garden bloom. This creates a clear visual connection between engine and game while making them immediately distinguishable.

**Alternatively:** The Bloom Engine flower with Petal (the character) silhouette sitting on/next to it.

---

## 3. Color Palette

### 3.1 Primary Colors

| Name | Hex | Usage |
|---|---|---|
| **Bloom Green** | `#4CAF50` | Primary brand color. Logo, buttons, links, accents. The color of growth. |
| **Bloom Dark** | `#1B2A1E` | Text on light backgrounds, dark UI elements, code blocks |
| **Bloom Light** | `#F5F9F5` | Light backgrounds, cards, documentation pages |
| **Bloom White** | `#FFFFFF` | Clean backgrounds, breathing space |

### 3.2 Accent Colors (from Bloom Garden's palette)

| Name | Hex | Usage |
|---|---|---|
| **Petal Gold** | `#FFD54F` | Highlights, badges, "new" indicators, bloom glow |
| **Petal Coral** | `#FF8A65` | Warnings, energy, call-to-action hover states |
| **Petal Lavender** | `#B39DDB` | Code syntax accents, secondary highlights |
| **Sky Blue** | `#B4D4E7` | Backgrounds, subtle fills, info states |
| **Stone** | `#B8AFA6` | Muted text, borders, dividers |

### 3.3 Dark Mode

| Name | Light Mode | Dark Mode |
|---|---|---|
| Background | `#F5F9F5` | `#0D1A10` |
| Surface | `#FFFFFF` | `#162419` |
| Text primary | `#1B2A1E` | `#E8F0E9` |
| Text secondary | `#5A6B5E` | `#8FA893` |
| Bloom Green | `#4CAF50` | `#66BB6A` (slightly lighter for contrast) |
| Borders | `#D5E0D7` | `#2A3E2E` |

### 3.4 Color Rules

- Bloom Green is **never** used for large background fills — it's an accent color that draws the eye to specific elements
- The overall feel should be warm and natural, not neon or tech-cold
- Dark mode is forest-at-night, not pure black — always tinted green
- Game-specific accents (gold, coral, lavender) should only appear in Bloom Garden contexts, not in engine documentation

---

## 4. Typography

### 4.1 Brand Typeface

| Use | Font | Weight | Fallback |
|---|---|---|---|
| **Headings** | **Nunito** | Bold (700), ExtraBold (800) | Quicksand, system sans-serif |
| **Body** | **Nunito** | Regular (400), SemiBold (600) | system sans-serif |
| **Code** | **JetBrains Mono** | Regular (400) | Fira Code, Cascadia Code, monospace |

**Why Nunito:** Rounded, friendly, approachable — matches the "playful/light" brand vibe. It's open source (OFL), has excellent language support (German, etc.), and works at all sizes. The rounded terminals evoke the soft, organic feel of "bloom."

### 4.2 Type Scale

| Element | Size | Weight | Line Height |
|---|---|---|---|
| H1 (page titles) | 36px / 2.25rem | 800 | 1.2 |
| H2 (section titles) | 28px / 1.75rem | 700 | 1.3 |
| H3 (subsections) | 22px / 1.375rem | 700 | 1.4 |
| Body | 16px / 1rem | 400 | 1.7 |
| Small / captions | 14px / 0.875rem | 400 | 1.5 |
| Code | 14px / 0.875rem | 400 | 1.6 |

### 4.3 The Wordmark

"Bloom" is always written with a capital B and lowercase "loom". "Bloom Engine" is two words, both capitalized. Never "BLOOM", never "bloom engine", never "BloomEngine" (except as a code identifier like a GitHub org or package name).

---

## 5. Voice & Tone

### 5.1 Brand Personality

Bloom speaks like a **friendly senior developer who's genuinely excited about making games accessible.** Not a corporation. Not a hype machine. Not an academic.

**Keywords:** approachable, playful, honest, concise, encouraging

### 5.2 Writing Rules

- **Short sentences.** If it needs a semicolon, it needs two sentences.
- **Active voice.** "Bloom compiles your game" not "Your game is compiled by Bloom."
- **No jargon without context.** First mention of a term gets a plain-English explanation.
- **Humor is okay, cringe is not.** A well-placed joke in docs is great. Forced puns on every page are exhausting.
- **"You" not "the user."** We're talking to a person, not writing a spec.
- **Code speaks louder than words.** Show, don't describe. Every API explanation leads with a code example.

### 5.3 Taglines

| Context | Tagline |
|---|---|
| Primary tagline | **"Native games from TypeScript."** |
| Extended | **"Write TypeScript. Ship native games. No browser, no C++."** |
| Playful | **"Your first game engine."** |
| Technical | **"TypeScript → Cranelift → Metal/DirectX/Vulkan. One codebase."** |
| Bloom Garden | **"A tiny garden adventure."** |

---

## 6. Iconography & Illustration Style

### 6.1 Icon Style

- Rounded, friendly, consistent stroke weight (2px at 24px icon size)
- Filled icons preferred over outlined (feels warmer)
- Match Nunito's rounded aesthetic — no sharp corners
- Use Bloom Green for interactive/accent icons, Stone for neutral icons

### 6.2 Illustration Style

For documentation, website, and marketing materials:

- **Low-poly 3D renders** matching Bloom Garden's visual style — vertex-colored, flat-shaded, warm lighting
- **Flat vector illustrations** for diagrams and how-it-works explanations
- **Code screenshots** with the Bloom dark theme (forest-dark background, syntax highlighted with the accent palette)
- **No stock photos.** Ever. Every visual should feel handmade and consistent.

### 6.3 The "Powered by" Badge

A small badge for games built with Bloom Engine:

```
┌─────────────────────────────┐
│ 🌸  Powered by Bloom Engine │
└─────────────────────────────┘
```

- Available in light and dark variants
- SVG format for crisp rendering at any size
- Developers can (optionally) include it in their splash screen, about page, or credits
- Links to bloomengine.dev

---

## 7. Digital Presence

### 7.1 Domain & URLs

| Property | URL |
|---|---|
| Engine website | `bloomengine.dev` |
| Documentation | `docs.bloomengine.dev` |
| Game page | `bloomengine.dev/garden` (or `bloomgarden.game` if we want a separate domain) |
| GitHub org | `github.com/bloom-engine` |
| npm scope | `@bloom-engine/core`, `@bloom-engine/math`, etc. |
| Package import | `import { ... } from "bloomengine"` |

### 7.2 Social Media Handles

Try to secure consistently across platforms:
- GitHub: `bloom-engine`
- X/Twitter: `@bloomengine`
- Discord: `Bloom Engine` server
- YouTube: `@bloomengine`

### 7.3 GitHub Organization

**Profile README** should include:
- Bloom logo (horizontal lockup)
- One-line description: "Native games from TypeScript. Powered by Perry."
- Link to docs
- Quick `perry init --template bloom-garden` getting started command

**Pinned repos:**
1. `bloom` — the engine itself
2. `bloom-garden` — the showcase game
3. `bloom-examples` — the six starter games from the spec (Pong through Isometric RPG)

---

## 8. Application: Website (bloomengine.dev)

### 8.1 Hero Section

- Large Bloom logo animation (flower petals assembling)
- **"Native games from TypeScript."** in Nunito ExtraBold, 48-64px
- Subline: "Bloom Engine compiles TypeScript to native games via Perry. macOS, Windows, iOS, Android. No browser. No C++."
- Two buttons: **"Get Started"** (Bloom Green) + **"View on GitHub"** (outlined)
- Below: a live code snippet of the Hello World 3D spinning cube — ~15 lines of TypeScript

### 8.2 The "Proof" Section

Side-by-side:
- Left: Bloom Garden screenshot (Petal collecting a bloom on the floating island)
- Right: The TypeScript code that produces it, with a "< 800 lines" callout
- Caption: "This game runs natively on macOS, Windows, iOS, and Android. The entire source is 800 lines of TypeScript."

### 8.3 Color Scheme

The website uses the full Bloom palette: Bloom Light background, Bloom Dark text, Bloom Green accents, code blocks in the forest-dark theme. It should feel like a well-tended garden — clean, warm, breathing room between elements.

---

## 9. Application: Bloom Garden

### 9.1 App Icon

The Bloom Garden flower — the five-petal bloom symbol with a small leaf, rendered in the low-poly game style with warm golden-hour lighting. Background is the sky gradient (pale blue to warm peach). The icon should look inviting, not "gamer" — think Alto's Adventure icon energy.

Sizes needed:
- iOS: 1024×1024 (App Store), 180×180 (@3x), 120×120 (@2x)
- macOS: 512×512, 256×256, 128×128, 64×64, 32×32, 16×16
- Android: 512×512 (Play Store), adaptive icon (foreground + background layers)
- Windows: 256×256 ICO
- Favicon: 32×32, 16×16

### 9.2 Splash Screen

On launch:
1. Bloom Green background fades in (0.3s)
2. Bloom Engine flower logo fades in center (0.3s)
3. "Bloom Engine" text below logo (0.2s)
4. Hold for 1.5s
5. Crossfade to game title screen

### 9.3 In-Game Typography

- Game title: Nunito ExtraBold, large, white with soft shadow
- HUD text: Nunito SemiBold, 16-20px, white with 50% black shadow for readability
- Win screen: Nunito Bold, "Garden Restored" center screen

---

## 10. File Formats & Deliverables

### 10.1 Logo Files

```
brand/
  bloom-engine/
    logo-icon.svg              # Flower symbol only
    logo-icon-dark.svg         # White version for dark backgrounds
    logo-horizontal.svg        # Icon + wordmark horizontal
    logo-horizontal-dark.svg
    logo-stacked.svg           # Icon above wordmark
    logo-stacked-dark.svg
    logo-wordmark.svg          # "Bloom Engine" text only
    favicon.ico                # Multi-size favicon
    favicon.svg                # SVG favicon
    og-image.png               # 1200×630 social card
  bloom-garden/
    app-icon.png               # 1024×1024 App Store icon
    app-icon-adaptive-fg.png   # Android adaptive foreground
    app-icon-adaptive-bg.png   # Android adaptive background
    logo-horizontal.svg        # Game logo lockup
    og-image.png               # 1200×630 social card
  powered-by/
    powered-by-badge-light.svg
    powered-by-badge-dark.svg
```

### 10.2 Color Tokens

```css
/* bloom-engine/tokens.css */
:root {
  --bloom-green: #4CAF50;
  --bloom-green-light: #66BB6A;
  --bloom-green-dark: #388E3C;
  --bloom-dark: #1B2A1E;
  --bloom-light: #F5F9F5;
  --bloom-white: #FFFFFF;

  --petal-gold: #FFD54F;
  --petal-coral: #FF8A65;
  --petal-lavender: #B39DDB;
  --petal-rose: #F48FB1;
  --petal-mint: #80CBC4;

  --sky-blue: #B4D4E7;
  --sky-peach: #F5D5C0;
  --stone: #B8AFA6;
  --stone-light: #D4C9BB;

  --font-heading: 'Nunito', 'Quicksand', system-ui, sans-serif;
  --font-body: 'Nunito', system-ui, sans-serif;
  --font-mono: 'JetBrains Mono', 'Fira Code', 'Cascadia Code', monospace;
}
```

---

## 11. Usage Guidelines

### 11.1 Do's

- Use the logo at a minimum size of 24px height (icon) or 80px width (horizontal lockup)
- Maintain clear space around the logo equal to at least the width of one petal
- Use Bloom Green as the primary accent throughout all Bloom properties
- Use the "Powered by" badge in games built with Bloom Engine
- Refer to the engine as "Bloom Engine" on first mention, then "Bloom" thereafter

### 11.2 Don'ts

- Don't stretch, rotate, or skew the logo
- Don't place the logo on busy/noisy backgrounds without a container
- Don't change the logo colors (use the light or dark variant instead)
- Don't use the Bloom name to imply endorsement of third-party products
- Don't abbreviate to "BE" — it's "Bloom" or "Bloom Engine"
- Don't use a green that isn't Bloom Green (#4CAF50) — close greens look wrong

### 11.3 Third-Party Usage

Games built with Bloom Engine may:
- Include the "Powered by Bloom Engine" badge in splash screens and credits
- Reference "Built with Bloom Engine" in marketing materials and store listings
- Use the Bloom logo in a "technologies used" section of their website

Games built with Bloom Engine may NOT:
- Use the Bloom logo as their own game's primary branding
- Imply that Bloom Engine or Skelpo GmbH endorses their game
- Modify the Bloom logo beyond choosing light/dark variant

---

## 12. License

All Bloom Engine branding assets are released under **Creative Commons Attribution 4.0 International (CC BY 4.0)** — the same license Godot uses for its brand assets. This means anyone can use, share, and adapt the assets as long as they provide attribution.

The Bloom Engine source code is licensed separately (zlib or MIT — TBD in the engine spec).
