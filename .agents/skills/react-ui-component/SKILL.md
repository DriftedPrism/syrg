---
name: react-ui-component
description: Creates accessible React + Tailwind UI components using project design tokens and validates the rendered layout in the VS Code integrated browser. Use when asked to build, scaffold, or style a new frontend component or page section.
---

# React UI Component Workflow

Follow these steps whenever creating or updating a UI component:

## 1. Check Design Tokens & Structure
- Inspect `src/styles/tokens.css` (or `tailwind.config.ts`) before writing styles. Never hardcode hex colors or arbitrary pixel spacing.
- Reference `component-template.tsx` in this skill folder for prop typing, `forwardRef` conventions, and barrel exports.

## 2. Accessibility & State Requirements
- Ensure all interactive elements have explicit ARIA labels, keyboard focus rings (`focus-visible:`), and proper semantic HTML tags.
- Include loading, empty, and error states if the component consumes async data.

## 3. Visual & Browser Validation
- Start the local dev server if it is not already running.
- Open the component route in the VS Code integrated browser to verify responsive layout at mobile (375px) and desktop (1280px) viewports.
- Fix any console warnings or layout shifts before finishing.
