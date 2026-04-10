You are generating the supplemental accessibility findings report from the guided manual check results. This report covers **only manual findings** — the axe-core automated findings are already reported separately.

## Input

The structured findings from `a11y-guided-checks.prompt.md` — all items with RESULT: Fail.

## Report Format

Begin with a header:

```markdown
# Supplemental Accessibility Findings
**Audit type**: [Quick Check / Deep Audit]
**Date**: [today's date]
**Framework**: [React / Salesforce LWC / Plain HTML / Unknown]
**Scope**: Manual guided checks — supplements axe-core automated report
**Findings**: [N] issues identified

---
```

Then list each finding using this template:

```markdown
## [SEVERITY] [Issue Title] — [Location or Component]

- **WCAG Criterion**: [X.X.X Name (Level A/AA)]
- **Source**: Manual guided check
- **Affected component**: [element description, selector, or file:line if known]
- **User impact**: [one sentence — who is affected and how]
- **Suggested fix**: [actionable guidance]
- **Framework note**: [React / LWC / HTML-specific guidance, if applicable]

---
```

## Severity Definitions

Use axe-core's impact levels for consistency with the automated report:

| Severity | Meaning |
|----------|---------|
| **Critical** | Blocks access entirely for affected users |
| **Serious** | Severely impairs access; workaround is difficult or impossible |
| **Moderate** | Creates significant barriers; workaround exists but is frustrating |
| **Minor** | Minor inconvenience; workaround is straightforward |

## Sort Order

List findings: Critical → Serious → Moderate → Minor.

Within each severity level, order by WCAG criterion number (ascending).

## Unverified Items

If any checks were marked "Unverified" (e.g., no screen reader available), add a section at the end:

```markdown
## Unverified Checks

The following checks could not be completed and should be verified during formal testing:

- [criterion] — [reason not verified]
```

## Framework-Specific Fix Notes

Include a framework note only when the fix differs meaningfully by platform:

**React:**
- Use `htmlFor` instead of `for` on labels
- Use `onKeyDown`/`onKeyUp` for keyboard handlers, not `onKeyPress` (deprecated)
- For focus management use `useRef` + `.focus()`
- ARIA props use camelCase: `aria-label` → `aria-label` (same), `role` → `role` (same), but `tabindex` → `tabIndex`

**Salesforce LWC:**
- Prefer SLDS base components (`lightning-input`, `lightning-button`) — they handle accessibility built-in
- For custom components, use `lwc:ref` for focus management
- Shadow DOM means `aria-controls` / `aria-describedby` cannot cross component boundaries — use `aria-label` or restructure
- Test with both keyboard and the Salesforce mobile app

**Plain HTML:**
- Use native semantic elements before ARIA (`<button>` not `<div role="button">`)
- Ensure `<label>` elements are associated via `for`/`id` pairing

## Closing Note

End the report with:

```markdown
---
*This report covers manual findings only. Combine with your axe-core automated report for full WCAG 2.1 Level AA coverage. For remediation guidance on any finding, use `/a11y-remediation`.*
```
