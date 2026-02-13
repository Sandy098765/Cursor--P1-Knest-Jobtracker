# KodNest Premium Build System - Design Overview

## Design Philosophy

**Calm, Intentional, Coherent, Confident**

This design system is built for serious B2C products. It prioritizes clarity and purpose over visual effects.

### Core Principles

1. **Calm**: No visual noise, no unnecessary animations, no distractions
2. **Intentional**: Every element serves a clear purpose
3. **Coherent**: Consistent patterns throughout the entire system
4. **Confident**: Strong typography, generous spacing, clear hierarchy

### What We Avoid

- ❌ Gradients
- ❌ Glassmorphism
- ❌ Neon colors
- ❌ Animation noise (bounce, parallax, excessive transitions)
- ❌ Flashy or playful elements
- ❌ Hackathon-style design
- ❌ Random spacing values
- ❌ Decorative fonts
- ❌ Heavy shadows

## Color System

**Maximum 4 colors across the entire system:**

1. **Background**: `#F7F6F3` (off-white)
2. **Primary Text**: `#111111` (near-black)
3. **Accent**: `#8B0000` (deep red)
4. **Success/Warning**: Muted green (`#4A6741`) and muted amber (`#B8860B`)

No color variations beyond these. Use opacity for subtle variations when needed.

## Typography

### Headings
- **Font**: Serif (Georgia, Times New Roman)
- **Size**: Large, confident (3rem for h1, scaling down)
- **Spacing**: Generous letter-spacing (-0.02em)
- **Line-height**: 1.2

### Body Text
- **Font**: Clean sans-serif (system fonts)
- **Size**: 16-18px (1rem - 1.125rem)
- **Line-height**: 1.6-1.8 (relaxed reading)
- **Max Width**: 720px for text blocks

### Rules
- No decorative fonts
- No random font sizes
- Consistent line-height throughout

## Spacing System

**Only use these values:**
- `8px` (--space-xs)
- `16px` (--space-sm)
- `24px` (--space-md)
- `40px` (--space-lg)
- `64px` (--space-xl)

**Never use:** 13px, 27px, 33px, or any other random values.

Whitespace is a critical part of the design. Use it generously and consistently.

## Global Layout Structure

Every page must follow this exact structure:

```
┌─────────────────────────────────────────┐
│  TOP BAR                                │
│  [Project Name] [Progress] [Status]    │
├─────────────────────────────────────────┤
│  CONTEXT HEADER                         │
│  [Large Serif Headline]                 │
│  [1-line subtext]                       │
├─────────────────────────────────────────┤
│  PRIMARY WORKSPACE (70%) │ SECONDARY    │
│                          │ PANEL (30%)  │
│  [Main Interaction]     │ [Step Info]  │
│                          │ [Prompts]    │
│                          │ [Actions]    │
├─────────────────────────────────────────┤
│  PROOF FOOTER (Fixed Bottom)            │
│  □ UI Built □ Logic □ Test □ Deployed  │
└─────────────────────────────────────────┘
```

### Top Bar
- **Left**: Project name (serif, confident)
- **Center**: Progress indicator (Step X / Y)
- **Right**: Status badge (Not Started / In Progress / Shipped)

### Context Header
- Large serif headline
- 1-line subtext
- Clear purpose statement
- No hype language

### Primary Workspace (70% width)
- Main product interaction area
- Clean cards
- Predictable components
- No crowding

### Secondary Panel (30% width)
- Step explanation (short, clear)
- Copyable prompt box (monospace font)
- Action buttons: Copy, Build in Lovable, It Worked, Error, Add Screenshot
- Calm, minimal styling

### Proof Footer
- Persistent bottom section
- Checklist style: □ UI Built □ Logic Working □ Test Passed □ Deployed
- Each checkbox requires user proof input

## Component Rules

### Buttons
- **Primary**: Solid deep red background, white text
- **Secondary**: Outlined, transparent background
- Same hover effect everywhere (subtle opacity change)
- Same border radius everywhere (4px)

### Inputs
- Clean borders (subtle, not heavy)
- No drop shadows
- Clear focus state (2px accent border)
- Consistent padding

### Cards
- Subtle border (1px, rgba)
- No drop shadows
- Balanced padding (24px)
- White background

### Badges
- Minimal styling
- Border-based (not filled)
- Status colors: success (green), warning (amber), in-progress (accent red)

## Interaction Rules

### Transitions
- **Duration**: 150-200ms (175ms standard)
- **Easing**: ease-in-out
- **No bounce**: Linear or ease-in-out only
- **No parallax**: Static, predictable interactions

### Hover States
- Subtle opacity changes (0.9)
- Background color shifts (rgba overlays)
- No scale transforms
- No color shifts (except opacity)

## Error & Empty States

### Error States
- Explain what went wrong
- Provide clear fix instructions
- Never blame the user
- Use accent color for emphasis (left border)

### Empty States
- Provide next action
- Never feel dead or abandoned
- Clear call-to-action
- Helpful guidance

## Consistency Rules

1. **One Mind Design**: Everything must feel like one person designed it
2. **No Visual Drift**: Same patterns, same spacing, same colors everywhere
3. **Predictable**: Users should know what to expect
4. **Professional**: Serious, confident, premium feel

## Implementation Checklist

When building with this system:

- [ ] Only use defined spacing values
- [ ] Only use 4 colors (background, text, accent, success/warning)
- [ ] Follow the exact layout structure
- [ ] Use serif for headings, sans-serif for body
- [ ] Keep transitions at 175ms ease-in-out
- [ ] No gradients, glassmorphism, or neon
- [ ] Consistent border radius (4px)
- [ ] Consistent hover effects
- [ ] Max 720px for text blocks
- [ ] Proof footer on every page
