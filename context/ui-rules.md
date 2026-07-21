# UI Rules

## Layout
- Max content width 1200px, centered.
- Consistent page padding using the spacing scale in ui-tokens.md.

## Components
- Every interactive element has a visible hover AND focus state.
- Buttons come in exactly these variants: primary, secondary, ghost, danger.

## States (never skip these)
- Loading: show a skeleton/spinner, never a blank screen.
- Empty: every list has a friendly empty state with a next action.
- Error: show a clear message + a retry option; never fail silently.

## Accessibility (minimum bar)
- All images have alt text; inputs have associated labels.
- Color is never the only signal (pair with icon/text) — matters for match scores.
- Keyboard navigable; visible focus ring.

## Content / tone
- Buttons use verbs ("Save job", "Generate resume" — not "Submit").
- Dates shown as "12 Mar 2026"; relative time for recent items.

## Responsiveness
- Mobile-first; test at 375px, 768px, 1280px.
