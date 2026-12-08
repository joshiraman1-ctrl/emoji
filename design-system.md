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
