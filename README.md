# copilot-a11y-prompts

A prompt suite for VS Code Copilot that picks up where axe-core leaves off. Run an axe-core automated audit first, then use these prompts to cover the WCAG 2.1 AA criteria that automated tools cannot test — focus order, meaningful alt text quality, keyboard traps, screen reader reading order, error message clarity, and complex ARIA widget patterns.

## Why

axe-core catches roughly 30–40% of WCAG issues automatically. The rest require human judgment: does the tab order make sense? Does the error message explain how to fix the problem? Can a screen reader user navigate this modal? These prompts turn Copilot into a structured audit partner that walks you through exactly those gaps.

## Prompts

| Prompt | Purpose |
|---|---|
| `a11y` | Entry point. Collects your axe-core JSON, determines audit scope, and orchestrates the full workflow. |
| `a11y-interpret` | Parses the axe-core JSON report, maps violations to WCAG criteria, detects your framework (React, Salesforce LWC, or plain HTML), and builds the gap list for manual checks. |
| `a11y-guided-checks` | Runs targeted manual checks one at a time — asking exact steps, waiting for your answers, and tracking findings. Supports a Quick mode (5–8 checks, good for PRs) and a Deep Audit mode (up to 20 checks, good for formal 508 reviews). |
| `a11y-report` | Generates a structured supplemental findings report from the manual check results, sorted by severity (Critical → Serious → Moderate → Minor). Designed to pair with the axe-core report, not replace it. |
| `a11y-remediation` | Given any finding — from axe-core or the supplemental report — provides a before/after code fix with framework-specific guidance for React, Salesforce LWC, or plain HTML. |

## Usage

1. Run an axe-core audit against your page (CLI, Playwright, Cypress, or the Deque browser extension).
2. Open Copilot Chat in VS Code and invoke `/a11y`.
3. Paste your axe-core JSON when prompted.
4. Choose your audit mode: Quick Check or Deep Audit.
5. Answer the guided manual checks one at a time.
6. Receive a supplemental findings report to combine with your axe-core output.
7. Optionally invoke `/a11y-remediation` on any finding for a framework-specific fix.

## Placement

These prompts follow the VS Code Copilot prompt file convention and live in `.github/prompts/`. VS Code will pick them up automatically as slash commands in Copilot Chat.

## Coverage

The manual checks cover WCAG 2.1 Level AA criteria that axe-core cannot reliably test:

- **2.4.3** Focus Order
- **2.1.2** No Keyboard Trap
- **1.1.1** Meaningful Alt Text (quality, not just presence)
- **1.3.2** Meaningful Sequence / Screen Reader Reading Order
- **3.3.1** Error Identification (message clarity)
- **3.3.3** Error Suggestion
- **2.1.1** Complex ARIA Widget Keyboard Patterns
- **2.3.3** Animation from Interactions
- **2.4.7** Visible Focus Indicator *(Deep Audit)*
- **2.4.4** Link Purpose in Context *(Deep Audit)*
- **3.1.1** Language of Page *(Deep Audit)*
- **3.2.3** Consistent Navigation *(Deep Audit)*
- **3.2.1** On Focus Behavior *(Deep Audit)*
