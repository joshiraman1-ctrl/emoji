# Sanatan Mantra Card — Master Design System (v1.0)
> **Purpose:** Centralized UI/UX rulebook and live design tokens for the Sanatan Mantra Card, Astrology, and Astronomy studio (`EmojiChest` / `www.jyotishshimla.com`).
> **How to Edit:** Update any value inside the `Design Tokens` block below. The application automatically reads these variables on load.

---

## 1. Editable Design Tokens (Live Injection Block)
```css
:root {
  /* --- Surface & Canvas Colors (Light, Eye-Friendly Spiritual Theme) --- */
  --ds-bg-canvas: #FFFDF7;          /* Warm Ivory main background */
  --ds-bg-card: #FAF5E8;            /* Soft Sandalwood / Cream card surface */
  --ds-bg-card-elevated: #FFF9EB;   /* Hover / Active card highlight */

  /* --- Astrology & Astronomy Accent Palette --- */
  --ds-accent-saffron: #D97706;     /* Primary Sacred Saffron */
  --ds-accent-gold: #F59E0B;        /* Temple Gold for 3D borders & highlights */
  --ds-accent-cosmic: #1E1B4B;      /* Deep Cosmic Indigo for Astronomy & Headers */
  --ds-accent-vermilion: #B91C1C;   /* Tilak Red for Mantra & Yantra badges */
  --ds-accent-emerald: #16A34A;     /* Trust Green for Review & Copy confirmation */

  /* --- Typography & Contrast --- */
  --ds-text-primary: #1F2937;       /* High-contrast Charcoal body text */
  --ds-text-secondary: #4B5563;     /* Muted Slate for subtitles & meanings */
  --ds-text-heading: #1E1B4B;       /* Cosmic Indigo for card titles */
  --ds-font-hindi: 'Noto Sans Devanagari', sans-serif;
  --ds-font-latin: 'Poppins', 'Inter', sans-serif;

  /* --- Fluid Type Scale --- */
  --ds-text-xs: clamp(0.75rem, 1.8vw, 0.85rem);
  --ds-text-sm: clamp(0.875rem, 2.2vw, 0.95rem);
  --ds-text-base: clamp(1rem, 2.5vw, 1.125rem);
  --ds-text-mantra: clamp(1.15rem, 3vw, 1.4rem);
  --ds-text-title: clamp(1.35rem, 4vw, 1.85rem);

  /* --- 3D Card Geometry & Spacing (Mobile-First Minimal Gaps) --- */
  --ds-radius-card: 16px;
  --ds-radius-btn: 10px;
  --ds-border-width: 2px;
  --ds-grid-gap-mobile: 10px;
  --ds-grid-gap-desktop: 16px;
  --ds-card-padding: 14px;
  --ds-shadow-3d: 0 4px 0 #D97706, 0 8px 18px rgba(30, 27, 75, 0.08);
  --ds-shadow-3d-hover: 0 6px 0 #B45309, 0 12px 24px rgba(30, 27, 75, 0.14);
}
```

---

## 2. Color Theory & Visual Semantics
* **No Dark Mode Default:** All surfaces use warm ivory (`#FFFDF7`) and sandalwood cream (`#FAF5E8`) so Sanskrit shlokas, mantras, and astrological charts remain strain-free across all age groups.
* **Domain Color Coding:**
  * **Mantras & Geeta Saar:** Saffron (`#D97706`) borders with Vermilion (`#B91C1C`) sacred badges.
  * **Astrology, Navagraha & Rashis:** Temple Gold (`#F59E0B`) accents paired with Cosmic Indigo (`#1E1B4B`) labels.
  * **Astronomy, Sun/Moon & Galaxies:** Cosmic Indigo (`#1E1B4B`) headers with soft gold starlight highlights.

## 3. Bilingual Typography & Script Purity
* **Primary Scripts:** Devanagari (`Noto Sans Devanagari`) and Latin (`Poppins`) load together to prevent layout shifts when switching languages.
* **Script Purity Rule:** When the user switches the language dropdown (default: **Hindi**), every visible label, mantra meaning, and button text must render strictly in the selected script without mixed-language clutter.
* **Line Height:** Sanskrit/Hindi mantras use `line-height: 1.75` so matras (vowel signs) never clip vertically.

## 4. Iconography & Transparent Asset Rules
* **Unified Spiritual & Cosmic Set:** Covers 12 Rashis, 9 Planets (Navagraha), Surya/Chandra phases, Yantras, Om/Swastik, Deities, and Galaxies.
* **Zero Background Box Rule:** Every Unicode emoji, PNG graphic, and animated GIF sticker must render on a pure transparent canvas (`background: transparent`) with zero white or grey rectangular boxes.

## 5. Motion & Accessibility
* **Gentle Gestures Only:** Animations (waving flag, glowing diya, rotating chakra, beating heart) use smooth ease-in-out loops (`2.5s` to `4s`) without harsh flashing.
* **Global Kill-Switch:** Toggling `Animation: OFF` pauses all CSS keyframe animations and swaps animated GIF previews to static PNG frames immediately.
# Component: Header & Global Controls (`header-toolbar.md`)
> **Parent System:** `design-system.md`

## 1. Structure & Visual Rules
* **Colorful Spiritual Banner:** Soft warm gradient (`linear-gradient(135deg, #FFF7ED 0%, #FEF3C7 50%, #EEF2FF 100%)`) with a `2px solid var(--ds-accent-gold)` bottom border.
* **Brand Title:** Displays **EmojiChest — Sanatan Mantra Cards** in `--ds-accent-cosmic` with bold weight (`700`).
* **Compact Mobile Height:** Keep header padding compact (`10px 14px`) so the first row of Mantra Cards is visible immediately without scrolling on mobile screens.

## 2. Interactive Controls Bar
1. **Multi-Language Selector (Default: Hindi):**
   * Supports 8 languages (Hindi, English, Hinglish, Marathi, Gujarati, Bengali, Tamil, Sanskrit/Transliteration).
   * Minimum touch height: `40px`, border `1.5px solid var(--ds-accent-saffron)`, background `#FFFFFF`.
2. **Animation On/Off Toggle:**
   * Pill-shaped switch labeled `Animation: ON / OFF`.
   * Active (`ON`) state uses `--ds-accent-saffron` fill with white text; `OFF` state uses muted `#E5E7EB` fill.
3. **Quick Category Filter Pills:**
   * Horizontal scrollable chips (`All`, `Mantras`, `Geeta Saar`, `Yantras`, `Navagraha & Rashi`, `Festivals`) placed directly above the card grid so hurried users find top spiritual cards without switching pages.
# Component: 3D Sanatan Mantra Card (`mantra-card.md`)
> **Parent System:** `design-system.md`

## 1. Card Geometry & 3D Raised Styling
* **Container:** Background `var(--ds-bg-card)`, border `var(--ds-border-width) solid var(--ds-accent-gold)`, border-radius `var(--ds-radius-card)`.
* **Raised 3D Effect:** Uses bottom bevel shadow `var(--ds-shadow-3d)` and an inner decorative corner motif (subtle sacred double-line frame inset `6px` from edges).
* **Responsive Grid:**
  * **Mobile (less than 640px):** 2 columns (`grid-template-columns: repeat(2, 1fr)`) with `var(--ds-grid-gap-mobile)` (`10px`) for edge-to-edge readability.
  * **Tablet / Desktop (640px and above):** 3 to 4 columns (`repeat(auto-fill, minmax(240px, 1fr))`) with `var(--ds-grid-gap-desktop)` (`16px`).

## 2. Internal Card Anatomy (Top to Bottom)
1. **Category / Rashi / Graha Tag:** Small pill at top-left (`--ds-text-xs`) in `--ds-accent-vermilion` or `--ds-accent-cosmic`.
2. **Visual Stage (PNG / Animated GIF / Yantra):**
   * Centered transparent box (`height: 96px` on mobile, `120px` on desktop).
   * Strictly `background: transparent`—no white box behind stickers or yantras.
3. **Mantra / Shloka / Quote Text:**
   * Bold Devanagari text (`--ds-text-mantra`, `--ds-font-hindi`), centered, high-contrast `--ds-text-primary`.
   * Tapping directly on the mantra or visual triggers **Instant Copy** with a subtle `"Copied!"` toast badge.
4. **Meaning / Bhavarth:**
   * Concise 1–2 line translation (`--ds-text-sm`, `--ds-text-secondary`) in the user's selected language.
5. **Embedded Card Watermark (Export Canvas):**
   * On downloaded PNG/GIF cards, render a clean footer strip showing `EmojiChest • www.jyotishshimla.com` (never personal names).
# Component: Card Action Bar & Review CTA (`action-controls.md`)
> **Parent System:** `design-system.md`

## 1. Touch-Target & Layout Rules
* **Minimum Tap Size:** Every button must be at least `40px × 40px` with `6px` spacing between buttons so thumb taps never misfire on smartphones.
* **No Page-Jump Bug:** Clicking `Copy` copies the formatted Mantra + Meaning + `www.jyotishshimla.com` attribution directly to clipboard using `navigator.clipboard.writeText()` without scrolling or jumping to the bottom of the iframe.

## 2. Standard 4-Button Card Footer
1. **Copy Button (`📋 Copy`):**
   * Copies text/emoji cleanly. Changes label to `✅ Copied` in `--ds-accent-emerald` for `1.5s`.
2. **PNG Download (`🖼️ PNG`):**
   * Exports high-resolution static card image (`1080×1080` or `1080×1350`) with 3D border and brand footer.
3. **GIF Download (`✨ GIF`):**
   * Exports animated mantra/greeting card preserving smooth animation frames.
4. **Share Button (`📤 Share`):**
   * Uses Web Share API (`navigator.share`) on mobile for direct WhatsApp sharing, with automatic clipboard fallback on desktop.

## 3. Google 5-Star Review CTA Button
* **Placement:** Sticky or prominent banner below the top category row.
* **Style:** Solid Emerald Green (`--ds-accent-emerald`, `#16A34A`), white bold text, 5 gold stars (`⭐⭐⭐⭐⭐`), rounded `12px`, subtle pulse highlight.
# Component: SEO Accordion, Watermark & Protection (`footer-security.md`)
> **Parent System:** `design-system.md`

## 1. Google Sites SEO Collapsible Section
* Because Google Sites limits custom meta tags, place a lightweight `<details>` / `<summary>` accordion below the card studio.
* Contains keyword-rich H2/H3 headings and descriptions for **Sanatan Mantra Cards, Geeta Saar, Navagraha Yantras, Vedic Astrology, and Animated Hindu Stickers**.
* Styled with `var(--ds-bg-card)` and `1px solid var(--ds-accent-gold)` so it stays clean and unobtrusive.

## 2. Brand Footer & Interlinking
* Displays clean navigation pills linking `EmojiChest`, `www.jyotishshimla.com`, `blog.jyotishshimla.com`, and `SanatanGarv`.
* Uses `EmojiChest` and `JyotishShimla` brand marks exclusively.

## 3. Client-Side Protection & Admin Exemption
* **Domain Lock:** Verifies `window.location.hostname` against approved domains (`jyotishshimla.com`, `sites.google.com`, `googleusercontent.com`, `localhost`).
* **UI Guard:** Disables right-click context menu, text selection (`user-select: none` on UI chrome while keeping card copy functional), and `F12` / `Ctrl+U` shortcuts for regular visitors.
* **Admin Exemption:** Appending `?admin=true` (or matching stored admin key) bypasses all locks so you and your son can inspect and debug freely on tablet or PC.
is  ka kya karna hai
