# Roamly: Travel Agency Website

**Web Dev I, Lab Assignment 5 (Capstone: Responsive Website Project)**
**Theme:** Travel Agency Website

A fully responsive static site built with only HTML5 and CSS3 (no JavaScript, no frameworks).

## Sections implemented

| Section | Description |
|---|---|
| Header / Nav | Logo, brand name, internal navigation links, "Skip to main content" link, CSS-only hamburger menu on mobile |
| Hero banner | Large banner image with title, tagline and two CTA buttons, with a slide/fade-in keyframe animation |
| Stats | Four key numbers in a Grid strip |
| Popular Destinations | Four destination cards (CSS Grid) with images |
| Tour Packages | Three package cards with inclusion lists, prices and Book Now buttons |
| Itinerary | Day-by-day accordion using semantic `<details>` / `<summary>` |
| How It Works | Ordered list of four steps |
| Reviews | Three traveller reviews using `<figure>` / `<blockquote>` |
| Inquiry form | Labelled fields with `required`, placeholders, select, date, number and checkbox |
| Footer | Navigation links, contact details, SVG social icons, copyright |

## Breakpoints and layout techniques

| Breakpoint | Behaviour |
|---|---|
| 1440px and above | Larger root font size and wider container |
| Up to 1024px | Card grids drop from 3-4 columns to 2 |
| Up to 768px | Grids become single column, header stacks into a hamburger menu, form fields stack |
| Up to 480px | Smaller root font size, stacked buttons and prices |

- **Flexbox:** header, navigation, buttons, price rows, review captions, footer social icons
- **CSS Grid:** all card layouts, stats, form rows, itinerary and contact layouts, footer columns
- **CSS variables** in `:root` for colours, fonts, spacing, radius and shadows
- **Relative units** (`rem`, `em`, `%`, `vw`) with `clamp()` for fluid headings
- **Semantic HTML:** `header`, `nav`, `main`, `section`, `article`, `figure`, `footer`
- **Accessibility:** descriptive `alt` text on all images, `aria-label` on the menu toggle and social links, a label for every form field, visible focus outlines, reduced-motion support

## How to run

1. Download or clone this repository.
2. Open `index.html` in any modern browser (just double-click it).
3. No build step or install is needed.

Optional: publish with **GitHub Pages** (Settings, then Pages, then deploy from the `main` branch) and add the link here.

## Project structure

```
index.html
style.css
README.md
images/
  hero.svg
  dest-maldives.jpg
  dest-paris.jpg
  dest-bali.jpg
  dest-newyork.jpg
```
