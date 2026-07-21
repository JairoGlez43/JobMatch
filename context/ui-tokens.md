# UI Tokens

<!-- These are the ONLY colors, spacing, radii, and type styles allowed. If a value
     is not here, it does not exist. Declared once with @theme in app/globals.css
     (Tailwind v4, CSS-first). This is a STARTER set — refine values as the design
     matures, but always add here FIRST, then use. -->

## Colors (semantic names — reference the token, never the raw value)
| Token              | Value      | Use for                         |
|--------------------|------------|---------------------------------|
| `--color-bg`       | #ffffff    | page background                 |
| `--color-surface`  | #f8fafc    | cards, panels                   |
| `--color-border`   | #e2e8f0    | borders, dividers               |
| `--color-text`     | #0f172a    | primary text                    |
| `--color-muted`    | #64748b    | secondary text                  |
| `--color-primary`  | #4f46e5    | primary actions, links          |
| `--color-primary-fg`| #ffffff   | text/icon on primary            |
| `--color-danger`   | #dc2626    | destructive actions, errors     |
| `--color-success`  | #16a34a    | success states, high match      |
| `--color-warning`  | #d97706    | warnings, medium match          |

## Spacing scale (px — reference by scale, not arbitrary numbers)
4, 8, 12, 16, 24, 32, 48, 64

## Border radius
sm = 4px · md = 8px · lg = 16px · full = 9999px

## Typography
| Token         | Size / weight | Use for          |
|---------------|---------------|------------------|
| `text-display`| 32px / 700    | page titles      |
| `text-heading`| 20px / 600    | section headings |
| `text-body`   | 16px / 400    | body copy        |
| `text-caption`| 13px / 400    | captions, labels |

## Rule for the agent
Reference tokens by name. If a needed value is missing, ADD it here first (and to the
`@theme` block in app/globals.css), then use it. Never inline a raw hex or px value.
