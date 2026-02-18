# GPBC Brand Style Guide
**The Golden Petal Bath Co. - Visual Design System**

> *"The World is Loud. Your Bath Shouldn't Be."*  
> Design Philosophy: Radical softness for the tired. Luxurious, atmospheric, and elegantly calm.

---

## 1. Color Palette

### Primary Colors
- **Deep Black/Dark Charcoal**: `#0a0a0a`, `#101010`, `#1c261e`
  - Used for hero backgrounds and section bases
  - Creates dramatic contrast for white text
  
- **Pure White**: `#FFFFFF`, `rgba(255, 255, 255, 0.85)`
  - Primary text color on dark backgrounds
  - Card backgrounds with transparency

### Accent Colors (Earth Tones)
- **Warm Taupe/Tan**: `#a88b7d`
  - Used for atmospheric glows and subtle accents
  
- **Sage Green**: `#6b7c6b`
  - Secondary glow color for depth
  
- **Soft Neutrals**: `#F0F0F0`
  - Supporting text colors

### Overlay & Transparency Strategy
- **Glass Effect**: `rgba(255, 255, 255, 0.1)` to `rgba(255, 255, 255, 0.3)`
- **Dark Overlays**: `rgba(0, 0, 0, 0.25)` to `rgba(0, 0, 0, 0.5)`
- **Overlay Opacity Range**: 0.3 - 0.5 for image overlays

---

## 2. Typography

### Font Families
```css
--font-heading-family: 'Montserrat', sans-serif;
--body-font-family: 'Anonymous Pro', monospace;
--alt-font-family: 'Inter', sans-serif;
```

### Font Sizes & Hierarchy

#### Desktop
- **Hero Headings**: `clamp(3rem, 6vw, 6.5rem)` 
  - Typical range: 3.5rem - 6.5rem
  - Line height: 1.0 - 1.1 (tight for impact)
  
- **Section Headings**: `2.5rem` - `3.5rem`
  
- **Body Text**: `1.1rem` - `1.25rem`
  - Line height: 1.5 - 1.6
  
- **Small/Meta Text**: `0.75rem` - `0.85rem`
  - Uppercase with letter-spacing: `0.05em` - `0.1em`

#### Mobile
- **Hero Headings**: `2.5rem` - `2.8rem`
- **Section Headings**: `1.8rem` - `2rem`
- **Body Text**: `1rem` - `1.1rem`

### Typography Patterns
- **Letter Spacing**: `-0.02em` for large headings, `1px` - `0.1em` for uppercase labels
- **Text Transform**: Uppercase for buttons and labels
- **Font Weight**: 300 (light), 400 (regular), 600-700 (bold/headings)
- **Text Shadow**: `0 2px 10px rgba(0,0,0,0.5)` for text over images

---

## 3. Visual Effects & Flourishes

### Glassmorphism (Signature Effect)
```css
background: rgba(255, 255, 255, 0.1);
backdrop-filter: blur(12px);
-webkit-backdrop-filter: blur(12px);
border: 1px solid rgba(255, 255, 255, 0.15);
border-radius: 60px; /* Large radius for elegant curves */
box-shadow: 0 20px 40px rgba(0,0,0,0.3);
```

**Usage**: Cards, overlays, navigation buttons, content containers

### Progressive Blur Effect
```css
backdrop-filter: blur(18px);
-webkit-backdrop-filter: blur(18px);

/* Gradient mask to fade blur */
-webkit-mask-image: linear-gradient(to bottom, transparent 0%, black 100%);
mask-image: linear-gradient(to bottom, transparent 0%, black 100%);

/* Combined with gradient tint */
background: linear-gradient(to bottom, rgba(0,0,0,0) 0%, rgba(0,0,0,0.5) 100%);
```

**Usage**: Hero overlays, card bottoms for text legibility

### Atmospheric Blobs/Glows
```css
.blob {
  border-radius: 50%;
  filter: blur(100px);
  opacity: 0.3;
  animation: float 10s infinite ease-in-out alternate;
}
```

**Colors**: Use accent colors (`#a88b7d`, `#6b7c6b`)  
**Purpose**: Adds depth and warmth to dark backgrounds

### Border Radius Standards
- **Cards/Containers**: `30px` - `60px`
- **Buttons**: `50px` (pill shape)
- **Images**: `1rem` (16px) - `30px`
- **Mobile**: Reduce by ~40% (`18px` instead of `30px`)

---

## 4. Layout Patterns

### Section Structure
```css
.section-wrapper {
  width: 100vw;
  position: relative;
  left: 50%;
  right: 50%;
  margin-left: -50vw;
  margin-right: -50vw; /* Full bleed technique */
  overflow: hidden;
  padding: 60px 20px; /* Desktop */
  padding: 30px 10px; /* Mobile */
}
```

### Viewport Heights
- **Hero Sections**: `100vh` (min-height: 700px)
- **Content Sections**: `90vh` - `140vh`
- **Mobile Adjustments**: `70vh` - `80vh`

### Grid Systems

#### Desktop Collections/Product Grids
```css
display: grid;
grid-template-columns: repeat(3, 1fr); /* Typical: 2-4 columns */
gap: 30px;
max-width: 1400px;
margin: 0 auto;
```

#### Mobile Grids
```css
grid-template-columns: repeat(2, 1fr); /* Compact 2-column */
gap: 10px;
padding: 0 10px;
```

### Carousel/Scroller Pattern
```css
.carousel {
  display: flex;
  overflow-x: auto;
  gap: 20px;
  scroll-behavior: smooth;
  scroll-snap-type: x mandatory; /* Smooth snapping */
  scrollbar-width: none; /* Hide scrollbar */
  -webkit-overflow-scrolling: touch;
}

.carousel-item {
  flex: 0 0 280px; /* Mobile */
  flex: 0 0 420px; /* Desktop */
  scroll-snap-align: start;
}
```

### Max-Width Containers
- **Content**: `1400px` - `1600px`
- **Text Blocks**: `500px` - `700px`
- **Cards**: `450px`

---

## 5. Spacing & Padding

### Section Padding
- **Desktop**: `60px` vertical, `20px` - `40px` horizontal
- **Mobile**: `30px` vertical, `10px` - `20px` horizontal
- **Card Interior**: `60px 50px` (desktop), `30px 20px` (mobile)

### Gap Spacing
- **Grid Gap**: `30px` (desktop), `10px` (mobile)
- **Carousel Gap**: `20px` (consistent)
- **Vertical Spacing Between Elements**: `20px` - `50px`

### Text Margins
- **Heading to Body**: `20px` - `25px`
- **Body to Button**: `30px`
- **Stacked Sections**: `40px` - `80px`

---

## 6. Animations & Transitions

### Animation Timing Functions (Signature)
```css
/* The GPBC "Elegant Ease" */
cubic-bezier(0.16, 1, 0.3, 1)    /* For smooth, luxurious movement */
cubic-bezier(0.19, 1, 0.22, 1)   /* Slightly more dramatic */
cubic-bezier(0.25, 1, 0.5, 1)    /* Balanced entrance */
cubic-bezier(0.215, 0.61, 0.355, 1) /* Standard ease-out-cubic */
```

### Standard Transition Durations
- **Quick Interactions**: `0.3s` (hover states)
- **Standard**: `0.8s` - `1s` (scrolled reveals)
- **Dramatic**: `1.2s` - `2.5s` (hero entrances, image slides)

### Scroll-Triggered Reveal Pattern
```css
.reveal-on-scroll {
  opacity: 0;
  transform: translateY(40px);
  transition: opacity 1s cubic-bezier(0.215, 0.61, 0.355, 1),
              transform 1s cubic-bezier(0.215, 0.61, 0.355, 1);
  will-change: opacity, transform; /* Optimize performance */
}

.reveal-on-scroll.is-visible {
  opacity: 1;
  transform: translateY(0);
}

/* Staggered delays for multiple elements */
.delay-1 { transition-delay: 0.1s; }
.delay-2 { transition-delay: 0.3s; }
.delay-3 { transition-delay: 0.5s; }
```

### Common Animation Keyframes
```css
/* Bouncing scroll indicator */
@keyframes bounce {
  0%, 20%, 50%, 80%, 100% { transform: translateY(0); }
  40% { transform: translateY(-10px); }
  60% { transform: translateY(-5px); }
}

/* Floating blobs */
@keyframes float {
  from { transform: translate(0, 0) scale(1); }
  to { transform: translate(20px, 30px) scale(1.1); }
}

/* Fade reveal */
@keyframes fadeReveal {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}
```

### Hover Interactions
```css
/* Buttons */
.button:hover {
  opacity: 0.8;
  transform: translateY(-2px) scale(1.02);
  transition: all 0.3s ease;
}

/* Cards */
.card:hover {
  transform: scale(1.02);
  box-shadow: 0 30px 60px rgba(0,0,0,0.4);
  transition: all 1.2s cubic-bezier(0.19, 1, 0.22, 1);
}

/* Images */
.image:hover {
  transform: scale(1.05);
  filter: brightness(110%);
  transition: transform 1.2s cubic-bezier(0.19, 1, 0.22, 1),
              filter 1.2s ease;
}
```

---

## 7. Interactive Elements

### Navigation Arrows (Magnetic Style)
```css
.nav-arrow {
  background: rgba(0, 0, 0, 0.25);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.15);
  color: rgba(255, 255, 255, 0.8);
  width: 52px;
  height: 52px;
  border-radius: 50%;
  cursor: pointer;
  transition: transform 0.1s linear, background 0.3s ease;
  box-shadow: 0 8px 20px rgba(0,0,0,0.2);
}

.nav-arrow:hover {
  background: rgba(255, 255, 255, 0.1);
  color: #ffffff;
  box-shadow: 0 12px 30px rgba(0,0,0,0.3);
}
```

**JavaScript**: Add magnetic follow-cursor effect within ~50px radius

### Buttons (Primary CTA Style)
```css
.cta-button {
  display: inline-flex;
  align-items: center;
  background: #ffffff;
  color: #000000;
  padding: 15px 30px;
  border-radius: 50px;
  font-weight: 700;
  text-transform: uppercase;
  font-size: 0.8rem;
  letter-spacing: 1px;
  border: 1px solid rgba(255, 255, 255, 0.15);
  text-decoration: none;
  transition: all 0.3s ease;
}

.cta-button:hover {
  opacity: 0.8;
  transform: translateY(-2px) scale(1.02);
}
```

### Scroll Indicators
```css
.scroll-indicator {
  position: absolute;
  bottom: 30px;
  left: 50%;
  transform: translateX(-50%);
  opacity: 0.7;
  animation: bounce 2s infinite;
}

/* SVG chevron, 30x30px */
```

---

## 8. Responsive Breakpoints

### Media Queries
```css
/* Mobile */
@media (max-width: 768px) { }

/* Tablet Portrait */
@media (min-width: 769px) and (max-width: 1024px) { }

/* Desktop */
@media (min-width: 769px) { }
```

### Mobile Overrides (Key Patterns)
- **Navigation arrows**: `display: none`
- **Grid columns**: `repeat(2, 1fr)` (consistent 2-column)
- **Padding reduction**: ~50% of desktop
- **Font sizes**: ~70-80% of desktop
- **Border radius**: ~60% of desktop
- **Remove full-bleed**: Center with standard padding
- **Text alignment**: Center on mobile
- **Vertical layouts**: Stack side-by-side desktop grids

---

## 9. Image Handling

### Object Fit
```css
img, video {
  width: 100%;
  height: 100%;
  object-fit: cover; /* Primary method */
  object-position: center;
}
```

### Lazy Loading
```html
<img loading="lazy" />
```

### Image Sizes (Shopify)
- **Heroes**: `2000x` - `2500x`
- **Cards**: `800x` - `1600x`
- **Thumbnails**: `600x`

### Parallax Background Pattern
```css
.parallax-bg {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 120%; /* Extra for movement */
  background-size: cover;
  background-position: center;
  will-change: transform;
}

/* JavaScript: adjust translateY based on scroll offset * 0.2 */
```

---

## 10. Performance Optimizations

### Will-Change
```css
will-change: opacity, transform; /* For animated elements */
```

### Hardware Acceleration
```css
transform: translate3d(0, 0, 0); /* Force GPU */
```

### Scrollbar Hiding
```css
.element {
  scrollbar-width: none; /* Firefox */
  -ms-overflow-style: none; /* IE/Edge */
}

.element::-webkit-scrollbar {
  display: none; /* Chrome/Safari */
}
```

### Scroll Snap
```css
.container {
  scroll-snap-type: x mandatory;
  scroll-behavior: smooth;
}

.item {
  scroll-snap-align: start;
}
```

---

## 11. Reusable Component Patterns

### Glass Card Template
```html
<div class="glass-card">
  <h2 class="card-title">Heading</h2>
  <p class="card-text">Body text</p>
  <a href="#" class="glass-button">CTA</a>
</div>
```

```css
.glass-card {
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(12px);
  border-radius: 60px;
  border: 1px solid rgba(255, 255, 255, 0.15);
  padding: 60px 50px;
  box-shadow: 0 20px 40px rgba(0,0,0,0.3);
}
```

### Staggered Image Grid
```html
<div class="staggered-grid">
  <div class="staggered-block">...</div>
  <div class="staggered-block">...</div>
</div>
```

```css
.staggered-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 30px;
  padding-bottom: 15%; /* Room for offset */
}

.staggered-block:nth-child(odd) {
  transform: translateY(15%); /* Offset every other */
}
```

### Full-Bleed Carousel
```html
<div class="carousel-wrapper">
  <button class="nav-btn prev">←</button>
  <div class="carousel">
    <div class="carousel-item">...</div>
  </div>
  <button class="nav-btn next">→</button>
</div>
```

---

## 12. Brand Voice & Copy Guidelines

### Tone
- **Calm, not clinical**
- **Luxurious, not pretentious**
- **Honest, not preachy**
- **Poetic, not flowery**

### Example Headlines
- "The World is Loud. Your Bath Shouldn't Be."
- "Radical Softness for the Tired"
- "We Design for the Moments Between the Chaos"

### Button Labels
- `EXPLORE THE RITUAL`
- `DISCOVER MORE`
- `READ MORE`
- `SHOP NOW`

**Pattern**: Uppercase, imperative, inviting

---

## 13. Section Naming Conventions

### Prefix Pattern
All custom GPBC sections use the `GPBC-` prefix:
- `GPBC-hero-fancy`
- `GPBC-sanctuary-hero`
- `GPBC-staggered-images`
- `GPBC-ingredients-scroller`
- `GPBC-main-collection`

### CSS Class Naming
- **BEM-inspired**: `.section-name__element`
- **State classes**: `.is-visible`, `.is-active`
- **Utility classes**: `.reveal-on-scroll`, `.delay-1`

### JavaScript Hooks
- Use `data-*` attributes for behavior: `data-state="active"`
- Unique IDs for sections: `{{ section.id }}`

---

## 14. Accessibility Considerations

### Color Contrast
- White text on dark backgrounds: **High contrast** ✓
- Overlay opacity minimum: 0.3 for legibility
- Text shadows on images for readability

### Focus States
```css
button:focus, a:focus {
  outline: 2px solid rgba(255, 255, 255, 0.5);
  outline-offset: 4px;
}
```

### Alt Text
Always provide descriptive alt text for images

### Keyboard Navigation
Ensure all interactive elements are keyboard-accessible

---

## 15. Design Philosophy Summary

**The GPBC Aesthetic** is characterized by:

1. **Darkness & Light**: High contrast, dramatic blacks with crisp whites
2. **Softness**: Generous blur, rounded corners, gentle animations
3. **Space**: Breathing room, negative space as a luxury
4. **Depth**: Layered overlays, glassmorphism, atmospheric effects
5. **Movement**: Smooth, elegant transitions; parallax; scroll reveals
6. **Refinement**: Large typography, minimal ornamentation, precise hierarchy
7. **Calm**: Purposeful animations, no jarring effects, peaceful progression

### Quick Reference Checklist
When building new GPBC sections:

- ✓ Dark background (`#0a0a0a`, `#101010`)
- ✓ Large, dramatic headings (3.5rem+)
- ✓ Glassmorphism on cards/overlays
- ✓ Smooth cubic-bezier transitions (0.16, 1, 0.3, 1)
- ✓ Scroll-triggered reveals with staggered delays
- ✓ 60px desktop / 30px mobile padding
- ✓ Border radius 30-60px
- ✓ Backdrop blur for overlays
- ✓ Generous white space
- ✓ Mobile: 2-column grids, centered text
- ✓ Hide scrollbars on carousels
- ✓ Text shadow on overlaid text
- ✓ Will-change for animated elements

---

**Document Version**: 1.0  
**Last Updated**: February 18, 2026  
**Maintained by**: Andrew Rankin, Rankin Studios

*This is a living document. Update as new patterns emerge.*
