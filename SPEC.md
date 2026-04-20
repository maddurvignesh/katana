# KATANA — Hyper-Premium Scrollytelling Landing Page

## Project Overview
- **Project Name**: KATANA Flagship Experience
- **Type**: Cinematic scrollytelling landing page with scroll-linked image sequence
- **Core Functionality**: Full-screen sticky canvas playing 120-frame katana disassembly/reassembly animation driven by scroll position
- **Target Users**: Luxury goods enthusiasts, collectors, design appreciators

## Visual & Rendering Specification

### Scene Setup
- **Canvas**: Full-viewport sticky canvas, hardware-accelerated
- **Background**: Deep charcoal #050505 with subtle radial gradient to #050815
- **Frame Count**: 120 ultra-high-resolution WebP/AVIF images
- **Preloading Strategy**: Progressive loading with low-memory fallback

### Color Palette
- **Background Primary**: #050505
- **Background Gradient**: #050505 → #050815 (radial, behind hero)
- **Text Primary**: rgba(255,255,255,0.9) — headings
- **Text Secondary**: rgba(255,255,255,0.6) — body
- **Accent Primary**: #8B0000 — blood red
- **Accent Secondary**: #5A0000 — darker crimson
- **Metal Highlight**: Brushed steel with controlled reflections
- **Glass Navbar**: rgba(5,5,5,0.75) + backdrop-blur

### Typography
- **Font Family**: Inter (Google Fonts) with -apple-system fallback
- **Headings**: Inter 700, tracking-tight, text-white/90 with subtle glow
- **Body**: Inter 400, text-white/60
- **Nav Links**: Inter 500, text-white/70

## Scroll Phases & Content

### Phase 1: Hero Assembly (0-15%)
- Katana fully assembled, sheathed, floating horizontally
- Blood-red lacquered scabbard with polished fittings
- Rim lighting tracing silhouette
- **Copy**:
  - Headline: "KATANA"
  - Sub: "Precision Forged Tradition"
  - Body: "Centuries of craftsmanship refined through steel, balance, and discipline."

### Phase 2: Unsheathing (15-40%)
- Blade slowly slides from scabbard
- Polished steel reflects rim lighting
- Blade geometry revealed
- **Copy** (left-aligned, fades in):
  - Headline: "Precision-forged steel."
  - Body: Hand-tempered blade construction, balanced geometry, refined control.

### Phase 3: Structural Reveal (40-65%)
- Handle components separate (tsuka, core, tang, spacers)
- Layered structure visualization
- **Copy** (right-aligned, slides in):
  - Headline: "Crafted from layered mastery."
  - Bullets: Hardwood core construction, reinforced tang seating, precision-fitted guard systems

### Phase 4: Exploded Engineering (65-85%)
- All components float in symmetrical technical diagram
- Blade, tang, tsuba, spacers, handle, wrapping, pommel, scabbard segments
- **Copy** (centered/left):
  - Headline: "Engineering meets tradition."
  - Body: Every component placed with purpose, tuned for balance, refined for performance.

### Phase 5: Reassembly (85-100%)
- All components glide back into place
- Blade re-enters scabbard, fittings align
- Final ceremonial pose
- **Copy** (centered):
  - Headline: "Forged to endure."
  - Sub: "Balanced to perfection. Crafted for mastery."
  - CTA: "Experience the Blade"
  - Secondary: "View Full Specifications"

## Interaction Specification

### Navigation Bar
- Fixed position, glassmorphism (rgba(5,5,5,0.75), backdrop-blur)
- Fade-in after slight scroll
- Left: "KATANA" logo
- Center: Overview, Blade, Craftsmanship, Materials, Heritage, Specs
- Right: "Experience the Blade" CTA with blood-red gradient border glow

### Scroll Behavior
- Sticky canvas pinned for 350-400vh
- Smooth eased interpolation between frames
- requestAnimationFrame-based rendering
- Hardware-accelerated transforms

### Hover States
- Nav links: opacity transition + minimal underline
- CTA: subtle glow intensification
- No heavy decorations

## Technical Specification

### Performance
- Image formats: WebP/AVIF with JPEG fallback
- Progressive frame loading
- Low-memory fallback sequence (30 frames)
- Canvas optimization: willReadFrequently: false
- requestAnimationFrame loop

### Rendering
- 2D Canvas context
- Image smoothing enabled for high-quality scaling
- Shadow blur for rim lighting effect

## Acceptance Criteria
1. Page loads with deep charcoal background matching image sequence
2. 120-frame sequence plays smoothly tied to scroll position
3. All 5 scroll phases transition cinematically
4. Text appears/disappears with proper timing
5. Navigation bar fades in, glassmorphism works
6. CTA button has blood-red gradient glow
7. No visible edges on katana — seamless floating effect
8. 60fps scroll performance on modern devices
9. Progressive image loading without blocking
