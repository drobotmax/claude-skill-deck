---
name: deck
description: >
  Generate professional HTML presentation decks: consulting proposals, pitch decks, client reports.
  McKinsey style with navy headings, clean spacing, data-driven slides, keyboard navigation.
  Triggers: deck, презентация, presentation, КП, pitch deck, client deck, слайды,
  make a deck, сделай презентацию, investor deck, sales automation presentation,
  AI presentation, коммерческое предложение.
  Do NOT use for interactive dashboards with filters or for web apps/pages.
---

# Deck Generator Skill

Create professional single-file HTML presentations. Zero dependencies, keyboard navigation, print-friendly PDF export.

## Input

User provides:
- **Topic/client:** "КП для бьюти-студии" or "investor pitch deck"
- **Key points:** what to include (optional – will ask if not provided)
- **Style:** default = McKinsey consulting. Can request: "startup", "corporate", "minimal"
- **Language:** Russian by default, English if specified

If insufficient context, ask ONE question: "Who is this deck for and what should it prove?"

## Design System

### McKinsey/Consulting Style (default)

```css
/* Colors */
--navy: #1B2A4A;        /* headings, accents */
--dark-text: #2D3748;   /* body text */
--subtle-bg: #F7F8FA;   /* slide backgrounds alt */
--white: #FFFFFF;        /* primary background */
--accent: #3B82F6;      /* highlights, CTAs */
--success: #10B981;     /* positive metrics */
--warning: #F59E0B;     /* attention items */
--danger: #EF4444;      /* negative metrics, urgency */

/* Typography */
font-family: 'Inter', 'Segoe UI', Arial, sans-serif;
h1: 2.5rem, font-weight: 700, color: var(--navy);
h2: 1.8rem, font-weight: 600, color: var(--navy);
body: 1rem, line-height: 1.6, color: var(--dark-text);

/* Spacing */
slide padding: 60px 80px;
section gap: 40px;
```

### Slide Types

1. **Title Slide** – full-width, centered, navy background, white text
2. **Agenda** – numbered list, clean icons
3. **Key Insight** – large number/stat + supporting text
4. **Two-Column** – comparison, before/after
5. **Data Slide** – chart placeholder + key takeaway text
6. **Process/Timeline** – horizontal steps with icons
7. **Testimonial/Quote** – large quote, attribution
8. **CTA/Next Steps** – clear action items, contact info

### Layout Rules

- Max 3-4 bullet points per slide (less is more)
- Every slide has ONE key message (in the heading)
- Numbers are BIG (3rem+), context is small
- No walls of text – if >40 words on a slide, split it
- Charts: use CSS-only bar charts or simple SVG (no external deps)

## Process

### Step 1: Structure

Create a slide outline:
```
DECK OUTLINE – [Topic]

1. Title: [Main claim/value prop]
2. Problem: [What's wrong / opportunity]
3. Solution: [Your approach]
4. How it works: [3-4 steps]
5. Results/Proof: [Numbers, cases]
6. Pricing/Next Steps: [CTA]

Total: [N] slides
```

Show outline to user. Wait for approval or edits.

### Step 2: Generate HTML

Single self-contained HTML file. Requirements:
- **Zero external dependencies** – no CDN links, everything inline
- **Print-friendly** – `@media print` styles for PDF export
- **Responsive** – works on screen and projector
- **Navigation** – arrow keys to navigate slides, progress indicator
- **Slide counter** – "3 / 12" in bottom right

HTML structure:
```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[Deck Title]</title>
  <style>
    /* All styles inline */
  </style>
</head>
<body>
  <div class="deck">
    <section class="slide" id="slide-1">...</section>
    <section class="slide" id="slide-2">...</section>
    ...
  </div>
  <div class="slide-counter">1 / N</div>
  <script>
    /* Keyboard navigation */
  </script>
</body>
</html>
```

JavaScript for navigation:
```javascript
let current = 0;
const slides = document.querySelectorAll('.slide');
const counter = document.querySelector('.slide-counter');

function showSlide(n) {
  slides.forEach(s => s.style.display = 'none');
  current = Math.max(0, Math.min(n, slides.length - 1));
  slides[current].style.display = 'flex';
  counter.textContent = `${current + 1} / ${slides.length}`;
}

document.addEventListener('keydown', e => {
  if (e.key === 'ArrowRight' || e.key === ' ') showSlide(current + 1);
  if (e.key === 'ArrowLeft') showSlide(current - 1);
});

showSlide(0);
```

### Step 3: Self-Review (Reflection)

Before delivering, visually review EVERY slide:

1. **Open the deck** in browser (Playwright MCP or manually)
2. **Resize** to 1280x720 (standard presentation aspect ratio)
3. **For each slide:**
   - Navigate to it (press ArrowRight)
   - Take a screenshot
   - Visually inspect for:
     - Text overflowing or overlapping other elements
     - Too much text on a single slide (wall of text)
     - Broken layout or misaligned columns
     - Unreadable text (too small, low contrast)
     - Empty or nearly-empty slides
4. **Fix any issues found** – edit the HTML directly, then re-check
5. **Repeat** until all slides pass visual inspection

This step is MANDATORY. Do not skip it.

### Step 4: Save & Deliver

Save to your preferred directory.

Tell user:
```
Deck saved: [filename].html
Open in browser -> Cmd+P -> Save as PDF for sharing.
Arrow keys to navigate slides.
```

## Content Guidelines

### For Consulting Proposals:
- Lead with client's problem, not your services
- Include 1-2 case studies (anonymized if needed)
- Pricing: show as investment with expected ROI
- CTA: clear next step (call, meeting)

### For Investor Decks:
- Problem -> Solution -> Market -> Traction -> Team -> Ask
- Lead with traction numbers
- TAM/SAM/SOM if relevant

### For Client Reports:
- Executive summary first (1 slide)
- Data -> Insight -> Recommendation pattern
- End with clear next steps and owners

## Rules

- Zero external dependencies in HTML
- Show outline FIRST, then generate
- Max 15 slides per deck (typical: 8-12)
- Every slide must pass the "5-second test" – key message clear in 5 seconds
