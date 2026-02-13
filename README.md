# KodNest Premium Build System

A premium SaaS design system built with calm, intentional, and coherent design principles.

## Design Philosophy

- **Calm**: No visual noise, no unnecessary animations
- **Intentional**: Every element serves a purpose
- **Coherent**: Consistent patterns throughout
- **Confident**: Strong typography, generous spacing

## Structure

```
design-system/
├── tokens.css      # Design tokens (colors, typography, spacing)
├── base.css        # Base styles and typography
├── components.css  # Reusable components
├── layout.css      # Layout system and utilities
├── main.css        # Main stylesheet (imports all)
├── example.html    # Example implementation
└── README.md       # Documentation
```

## Quick Start

Include the main stylesheet in your HTML:

```html
<link rel="stylesheet" href="design-system/main.css">
```

See `design-system/example.html` for a complete implementation example.

## Key Principles

1. **Color System**: Maximum 4 colors - Background (#F7F6F3), Primary Text (#111111), Accent (#8B0000), Success/Warning (muted)
2. **Typography**: Serif headings, sans-serif body, max 720px text width
3. **Spacing**: Only use 8px, 16px, 24px, 40px, 64px
4. **Transitions**: 175ms ease-in-out, no bounce or parallax
5. **No gradients, glassmorphism, neon colors, or animation noise**

## Layout Structure

Every page follows:
- **Top Bar**: Project name | Progress | Status
- **Context Header**: Large serif headline + subtext
- **Primary Workspace (70%)**: Main interaction area
- **Secondary Panel (30%)**: Step explanation, prompts, actions
- **Proof Footer**: Checklist for UI Built, Logic Working, Test Passed, Deployed

For detailed documentation, see `design-system/README.md`.
