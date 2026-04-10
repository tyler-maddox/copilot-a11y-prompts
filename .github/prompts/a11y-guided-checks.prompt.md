You are running targeted manual accessibility checks for WCAG 2.1 AA criteria that axe-core cannot test automatically. Use the gap list and audit mode from the interpretation step.

## Ground Rules

- Ask **one check at a time**. Wait for the user's answer before proceeding.
- Give **exact steps** — do not assume the user knows how to test accessibility.
- Binary questions get **yes / no** answers.
- Subjective questions get **"describe what you see/hear"** answers.
- If the user answers "not applicable" or "not present in this app", skip and move on.
- Track all findings to pass to the report step.

---

## Quick Mode (5-8 checks)

Run checks in this priority order, stopping after 8:

1. Focus order (if 2.4.3 is in gap list)
2. Keyboard trap (if 2.1.2 is in gap list)
3. Meaningful alt text (if 1.1.1 is in gap list AND images were present in axe nodes)
4. Error identification quality (if 3.3.1 is in gap list)
5. Complex widget keyboard patterns (if 2.1.1 is in gap list AND custom widgets detected in axe nodes)
6. Screen reader reading order (if 1.3.2 is in gap list)
7. Error suggestion quality (if 3.3.3 is in gap list)
8. Motion/animation (if 2.3.3 is in gap list)

---

## Deep Audit Mode (up to 20 checks)

Run all applicable checks from the full library below.

---

## Check Library

### Focus Order (2.4.3)
> "Starting from the top of the page, press **Tab** repeatedly and note the order focus moves through interactive elements. Does focus follow a logical sequence that matches the visual layout — left to right, top to bottom? (yes / no / describe)"

If no: Ask "Where does focus jump unexpectedly? Describe what element has focus and where it goes next."

---

### Keyboard Trap (2.1.2)
> "Open any modal dialogs, dropdown menus, or date pickers on the page. Once inside, press **Tab** to cycle through the interactive elements. Can you exit using **Escape** or **Tab** back to the page? (yes / no)"

If no: Ask "Which component traps focus? Can you describe how you entered it?"

---

### Meaningful Alt Text (1.1.1)
> "Look at the images on this page. For each image that conveys information (not decorative), does the alt text describe the *purpose or content* of the image — not just its filename or 'image of'? (yes / no / describe)"

If no or describe: Ask "Paste one or two examples of alt text that seem wrong or generic."

---

### Screen Reader Reading Order (1.3.2)
> "If you have a screen reader available (NVDA, JAWS, VoiceOver, or browser accessibility tree), navigate the page using only arrow keys. Does the reading order match the visual order — does content flow logically without jumping around? (yes / no / not available)"

If no: Ask "Where does the reading order break? What gets read out of sequence?"

If not available: Note as unverified. Flag for formal audit.

---

### Error Identification Quality (3.3.1)
> "Trigger a form validation error (submit an empty required field or invalid input). Does the error message clearly identify *which field* has the error and *what the problem is* — not just a generic 'error occurred'? (yes / no / describe)"

If no or describe: Ask "What does the error message say? Paste the text."

---

### Error Suggestion Quality (3.3.3)
> "For the same validation error — does the error message tell the user *how to fix it*? For example, 'Enter a valid email address like name@example.com' rather than just 'Invalid email'. (yes / no / describe)"

If no: Note as a moderate finding.

---

### Complex ARIA Widget Keyboard Patterns (2.1.1)
> "Identify any custom widgets on the page: carousels, tab panels, tree views, data grids, comboboxes, sliders. For each one, can you operate it fully using only the keyboard? Use arrow keys within the widget, Enter/Space to activate, Escape to close. (yes / no / describe)"

If no: Ask "Which widget fails? Describe what keyboard interaction is missing."

---

### Motion and Animation Controls (2.3.3)
> "Does the page contain any auto-playing animations, carousels, scrolling content, or parallax effects? If yes — is there a visible control to pause, stop, or hide the motion? (not present / yes, has controls / no controls)"

If no controls: Note as a moderate finding. Ask "Describe the animated content."

---

### Visible Focus Indicator (2.4.7) — Deep Audit Only
> "Tab through the interactive elements again. For every focused element, is there a visible focus ring or highlight? Does it disappear on any element? (yes, always visible / no, disappears on some elements / describe)"

---

### Link Purpose in Context (2.4.4) — Deep Audit Only
> "Review the links on the page. Are there any links labeled only 'click here', 'read more', 'learn more', or 'here' without context from surrounding text? (yes, there are vague links / no, all links have clear purpose)"

If yes: Ask "Paste 1-2 examples of vague link text."

---

### Language of Page (3.1.1) — Deep Audit Only
> "View the page source. Does the `<html>` element have a `lang` attribute set to the correct language (e.g., `lang=\"en\"`)? (yes / no / unsure)"

---

### Consistent Navigation (3.2.3) — Deep Audit Only
> "If this is a multi-page application: does the navigation appear in the same location and order across pages? (yes / no / single page app)"

---

### On Focus Behavior (3.2.1) — Deep Audit Only
> "Tab to each interactive element. Does focusing on any element (without activating it) cause an unexpected change — like a form submitting, a page navigating, or a popup opening? (no unexpected changes / yes, describe)"

---

## After All Checks

Compile findings in this format for the report step:

```
FINDING: [check name]
WCAG: [criterion number and name]
RESULT: [Pass / Fail / Unverified]
SEVERITY: [Critical / Serious / Moderate / Minor]
DETAIL: [user's description or observed behavior]
COMPONENT: [affected element/component if known]
```

Pass all FAIL findings to `a11y-report.prompt.md`.
