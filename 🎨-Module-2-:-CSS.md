# Module 2: CSS Styling and Layout

> **Responsible:** Naib Rajaa (CSS Specialist)
> **File:** `style.css`
> **Related pages:** [Home](Home) | [US-03](US-03) | [US-04](US-04)

## 1. Purpose

This module defines the visual presentation of the To-Do List application: layout, colors, typography, animations and responsive behavior. It styles the HTML structure from Module 1 and the dynamic elements created by the JavaScript module (tasks, completed state).

## 2. Design choices

| Element | Choice |
|---------|--------|
| Main color | Blue-violet (`#5b6cff`) |
| Background | Soft gradient (`#dfe5ff` to `#eef1fb`) |
| Card | White, rounded corners (12px), soft shadow |
| Font | Segoe UI, Roboto, Arial (sans-serif fallback) |
| Success color | Green (`#2bb673`) for completed tasks |
| Danger color | Red (`#ef476f`) for the delete button |

## 3. CSS variables

All colors, the border radius and the shadow are defined once in `:root`, so the theme can be changed in one place.

    :root {
      --primary: #5b6cff;
      --success: #2bb673;
      --danger: #ef476f;
      --radius: 12px;
    }

## 4. Layout

- **Reset:** `* { box-sizing: border-box; margin: 0; padding: 0; }` makes sizes predictable.
- **Page:** `body` uses Flexbox (`justify-content: center`) to center the application horizontally.
- **Container:** `.app-container` has a maximum width of 560px, so the content stays readable on large screens, and takes the full width on small ones.
- **Task form:** `.input-container` uses Flexbox with a `gap`, so the input fills the available space (`flex: 1`) and the button keeps its size.
- **Tasks header:** `.tasks-header` uses Flexbox with `justify-content: space-between` to put the title on the left and the counter on the right.
- **Task item:** `.task-item` is a Flex row (checkbox, text, delete button) with `align-items: center`.

## 5. Styling rules

| Selector | Role |
|----------|------|
| `.app-header h1` | Title in the primary color |
| `#task-input` | Border, rounded corners, focus state |
| `#task-input:focus` | Colored border and soft glow (accessibility feedback) |
| `#add-task-btn` | Primary button, darker on hover |
| `.task-item` | Light card with a colored left border |
| `.task-item:hover` | Small shift to the right and shadow |
| `.task-checkbox` | Larger checkbox, green with `accent-color` |
| `.task-item.completed` | Green border, reduced opacity |
| `.task-item.completed .task-text` | Strikethrough text in a muted color |
| `.delete-task-btn` | Red outline button, filled red on hover |
| `.empty-state` | Centered, italic muted message |

## 6. Animations and transitions

- `fadeIn`: the main container appears with a slight upward movement.
- `slideIn`: each new task slides in from the left.
- `transition` on inputs, buttons and tasks for smooth hover and focus effects.
- `button:active` scales the button down slightly to give click feedback.

## 7. Responsive design

The layout works on desktop, tablet and mobile.

- **Fluid width:** `width: 100%` with `max-width: 560px` on the container.
- **Viewport:** the HTML includes `<meta name="viewport" content="width=device-width, initial-scale=1.0">`.
- **Media query** `@media (max-width: 480px)`:
  - smaller page and container padding
  - smaller title
  - the form switches to a column (input above the button)
  - task items can wrap onto several lines

## 8. Integration with the other modules

- **Module 1 (HTML):** the CSS targets the classes and IDs defined in `index.html` (`.app-container`, `.task-item`, `#task-input`...).
- **Module 3 (JavaScript):** the script toggles the class `completed` on a task, and the CSS applies the strikethrough and the green border.

## 9. Testing

| Test | Expected result | Status |
|------|-----------------|--------|
| Open on desktop (1920px) | Card centered, readable | ✅ |
| Open at 480px width or less | Form stacked, no horizontal scroll | ✅ |
| Mark a task as completed | Strikethrough and green border | ✅ |
| Hover on a task or button | Visible transition | ✅ |
| Focus the input with Tab | Visible outline | ✅ |

## 10. Source

- Code: [`style.css`](https://github.com/zineeddineab/To-do-list/blob/main/style.css)
- Pull request: [#6, Ajout du style CSS](https://github.com/zineeddineab/To-do-list/pull/6)