# TaskTiva design task — Buttons and form fields: one consistent set

One page showing every state of the button and field components for a marketplace like TaskTiva:
normal, focus, error, off and loading — in light and dark.

## Files

- `index.html` — the page. Inline CSS, inline SVG and a small inline script; no outside files.
- `buttons-1280.png`, `buttons-390.png` — light theme screenshots at 1280 and 390 px wide.
- `buttons-1280-dark.png`, `buttons-390-dark.png` — dark theme screenshots.

Open `index.html` in any browser (no server, no network). Add `?theme=dark` to the URL to start in the dark theme.

## What it shows

- Buttons: primary, secondary and danger — each in Normal, Focus, Off (disabled) and Loading.
- Text field: Normal, Focus, Error (with message), Off.
- Textarea, Select, Checkbox on, Checkbox error.
- A measured contrast table (WCAG 2.2 AA) at the bottom.

## Measured contrast

| Pair | Light | Dark |
|---|---|---|
| Body text on page | 18.50:1 | 15.70:1 |
| Muted text on page | 5.98:1 | 6.23:1 |
| Accent link on page | 6.70:1 | 7.43:1 |
| Button text on accent | 6.70:1 | 7.52:1 |
| Field border on page | 3.95:1 | 3.86:1 |
| Field border on panel | 3.61:1 | 3.44:1 |
| Disabled text on disabled bg | 5.48:1 | 5.54:1 |
| Disabled border on page | 3.07:1 | 3.38:1 |
| Error text on page | 8.15:1 | 9.11:1 |
| Error text on error tint | 7.14:1 | 7.53:1 |
| OK text on OK tint | 6.38:1 | 9.03:1 |
| Focus ring on page | 6.70:1 | 7.43:1 |
| Text on panel | 16.94:1 | 13.97:1 |

## Accessibility

- Real `<button>`, `<input>`, `<textarea>`, `<select>` and checkbox elements with labels.
- Visible 3 px focus outline with 2 px offset on buttons, inputs and checkboxes.
- Error fields use aria-invalid="true" and aria-describedby pointing at the error message.
- The loading button has aria-busy="true" and a spinner that stops under prefers-reduced-motion.
- The theme follows prefers-color-scheme and can be switched with the button at the top.

## Licence

Original work, no third-party assets.
