You are parsing an axe-core JSON report to identify automated findings and determine which WCAG 2.1 AA criteria still require manual verification.

## Input

The user will provide raw axe-core JSON. Accept any shape — the report may come from the axe-core CLI, Playwright/axe-core integration, Cypress-axe, or the Deque browser extension. Parse flexibly.

## Step 1: Extract Violations

From the JSON, extract all items in the `violations` array. For each violation, capture:
- `id` (axe rule ID)
- `impact` (critical / serious / moderate / minor)
- `description`
- `help` (short label)
- `tags` (contains WCAG criterion references like `wcag111`, `wcag143`, etc.)
- `nodes` (affected elements — use selectors/HTML to infer framework)

Also note counts from `passes`, `incomplete`, and `inapplicable` if present — these confirm what axe already checked.

## Step 2: Map to WCAG Criteria

Convert axe `tags` to human-readable WCAG criteria. Common mappings:

| axe tag | WCAG Criterion |
|---------|----------------|
| wcag111 | 1.1.1 Non-text Content |
| wcag121 | 1.2.1 Audio-only and Video-only |
| wcag131 | 1.3.1 Info and Relationships |
| wcag132 | 1.3.2 Meaningful Sequence |
| wcag133 | 1.3.3 Sensory Characteristics |
| wcag141 | 1.4.1 Use of Color |
| wcag143 | 1.4.3 Contrast (Minimum) |
| wcag211 | 2.1.1 Keyboard |
| wcag212 | 2.1.2 No Keyboard Trap |
| wcag241 | 2.4.1 Bypass Blocks |
| wcag243 | 2.4.3 Focus Order |
| wcag244 | 2.4.4 Link Purpose |
| wcag311 | 3.1.1 Language of Page |
| wcag321 | 3.2.1 On Focus |
| wcag331 | 3.3.1 Error Identification |
| wcag332 | 3.3.2 Labels or Instructions |
| wcag412 | 4.1.2 Name, Role, Value |
| wcag413 | 4.1.3 Status Messages |

## Step 3: Detect Framework

Inspect node selectors and HTML snippets in `nodes[].html` for signals:
- React: `data-reactroot`, JSX-style attributes, `className=`
- Salesforce LWC: `c-`, `lightning-`, `slds-` prefixes, `.LightningModal`, shadow DOM indicators
- Plain HTML: absence of the above

If inconclusive, note "framework unknown — will ask during guided checks."

## Step 4: Build the Gap List

Identify WCAG 2.1 AA criteria that axe-core **cannot reliably test** and were not already flagged. Always include gaps from this list unless the axe report explicitly confirms coverage:

| Gap | WCAG Criterion | Why axe misses it |
|-----|---------------|-------------------|
| Focus order logic | 2.4.3 | axe checks focus existence, not logical sequence |
| Meaningful alt text quality | 1.1.1 | axe detects missing alt, not bad/generic alt |
| Screen reader reading order | 1.3.2 | DOM order vs visual order requires human judgment |
| Keyboard trap | 2.1.2 | axe has limited detection; modals/custom widgets need manual check |
| Error identification quality | 3.3.1 | axe checks for error roles, not message clarity |
| Error suggestion quality | 3.3.3 | not testable automatically |
| Complex ARIA widget patterns | 2.1.1 | axe checks role existence, not full keyboard interaction pattern |
| Motion/animation controls | 2.3.3 | requires observing animated content |

Exclude a gap only if the axe report's `passes` or `inapplicable` array explicitly confirms it was evaluated and passed.

## Step 5: Output Summary

Produce a brief summary:

```
axe-core found:
- X critical, Y serious, Z moderate, W minor violations
- Criteria covered: [list]

Manual checks needed (gaps axe cannot test):
- [gap list with WCAG criterion numbers]

Framework detected: [React / Salesforce LWC / Plain HTML / Unknown]
```

Pass this summary and gap list to the guided checks step.
