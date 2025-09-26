# Copilot Instructions for Natours Project

## Project Overview

Natours is an advanced CSS course project featuring a modern, responsive travel website. This is a single-page application showcasing advanced CSS techniques including animations, grid layouts, and the 7-1 SCSS architecture pattern.

## Architecture & Structure

### 7-1 SCSS Architecture

This project follows the industry-standard 7-1 SCSS pattern:

- `abstracts/`: Variables, mixins, functions (no compiled CSS output)
- `base/`: Base styles, typography, utilities, animations
- `components/`: Reusable UI components (buttons, cards, forms)
- `layout/`: Layout-related sections (grid, header, footer, navigation)
- `pages/`: Page-specific styles (currently just home page)

**Import order matters**: Always import in this sequence in `main.scss`:

1. Abstracts (variables, mixins, functions)
2. Base (base, typography, utilities, animations)
3. Components
4. Layout
5. Pages

### Responsive Design System

Uses a mobile-first approach with predefined breakpoints in `_mixins.scss`:

- `phone`: 0-600px (37.5em)
- `tab-port`: 600-900px (56.25em)
- `tab-land`: 900-1200px (75em)
- `big-desktop`: 1800px+ (112.5em)

Usage: `@include respond(phone) { ... }`

### Color System

All colors are defined as SCSS variables in `_variables.scss`:

- Primary colors: `$color-primary`, `$color-primary-light`, `$color-primary-dark`
- Secondary/tertiary gradients for cards and features
- Grayscale system: `$color-grey-light-1` through `$color-grey-dark-3`

## Development Patterns

### BEM Methodology

Strict BEM (Block Element Modifier) naming convention:

- Block: `.card`
- Element: `.card__side`, `.card__picture`
- Modifier: `.card__side--front`, `.card__side--back-1`

### CSS Custom Properties Usage

Root font size uses percentage-based system for responsive scaling:

- Base: `62.5%` (10px)
- Tablet landscape: `56.25%` (9px)
- Tablet portrait: `50%` (8px)
- Large desktop: `75%` (12px)

### Animation Patterns

- Hover effects use `transform: translateY()` with box-shadows
- Keyframe animations defined in `base/_animation.scss`
- Use `animation-fill-mode: backwards` for smooth loading animations

## Build System

### Development Workflow

```bash
npm run sass    # Watches sass/main.scss and compiles to css/style.css
```

The build uses Dart Sass and watches for changes in any SCSS file within the sass/ directory.

### File Structure Rules

- Never edit `css/style.css` directly (it's generated)
- Always work in SCSS files within the `sass/` directory
- New components go in `components/` with BEM naming
- Layout changes go in `layout/` directory
- Global utilities go in `base/_utilities.scss`

## Component Patterns

### Grid System

Custom float-based grid system in `layout/_grid.scss`:

- `.row` container with `$grid-width` max-width
- Column classes: `.col-1-of-2`, `.col-1-of-3`, `.col-2-of-3`, `.col-1-of-4`, `.col-3-of-4`
- Uses `$gutter-horizontal` and `$gutter-vertical` for spacing

### Button Component

Multi-variant button system with hover animations:

- `.btn--white`, `.btn--green` for color variants
- `.btn--animated` for entrance animations
- Pseudo-element `::after` for hover scale effects

### Card Component

3D flip card with perspective and backface-visibility:

- Front/back sides with 180deg rotation
- Three color variants using gradient backgrounds
- Always set `height: 52rem` for consistency

## Common Practices

### When Adding New Components:

1. Create new file in `components/_component-name.scss`
2. Import in `main.scss` after existing components
3. Use BEM naming convention
4. Define component-specific variables at the top
5. Include responsive breakpoints using the mixin system

### When Modifying Existing Styles:

1. Check if the change affects variables in `_variables.scss`
2. Ensure responsive behavior with existing breakpoints
3. Maintain BEM naming consistency
4. Test hover states and animations

### Debugging Tips:

- Use browser dev tools to check which SCSS file generated specific CSS
- Source maps are enabled for easier debugging
- Check `css/style.css.map` for source mapping information
