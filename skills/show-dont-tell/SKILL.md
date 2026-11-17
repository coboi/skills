---
name: show-dont-tell
description: UI and UX design guidelines to enforce show dont tell principles. Audits interfaces to eliminate redundant labels, placeholder spam, narrative descriptions, and decorative icons so screens are immediately scannable.
---

# Show, Don't Tell

Audit and refactor UI so interfaces are immediately scannable through layout and visual affordances rather than explanatory text and decorative clutter.

## Workflow

1. **Recon**: Inspect design tokens, component patterns, and accessibility conventions.
2. **Audit & Propose**: Present findings directly in chat using this table (do not write reports/plans to disk):
   | # | Element | Before (Telling) | After (Showing) | Rationale |
   |---|---|---|---|---|
3. **Confirm**: Ask user approval before modifying code. Skip filler greetings.
4. **Implement & Verify**: Apply changes, ensuring accessible labels (`aria-label`, `sr-only`) remain intact.

## Core Rules

### Forms & Inputs
- **Placeholders**: Drop placeholders that repeat field labels. Use placeholders only for real format examples (e.g., `name@company.com`).
- **Constraints & Hints**: Replace sentence explanations with compact inline badges/counters (e.g., `3–20 chars`) or input masks.
- **Validation**: Show errors via inline state and styling, not narrative help text.

### Headers & Cards
- **Standalone Titles**: Titles must stand on their own without decorative icons or subtitles.
- **Explanatory Copy Exceptions**: Retain text only for permanent data loss warnings, legal/billing disclosures, and constraints input masks cannot handle.
- **Context via Badges**: If context is needed, place a compact status badge or metric directly in the header line.

### Buttons & Actions
- **Context-Based Density**:
  - *Compact spaces* (toolbars, table rows, mobile): Icon-only with accessible name (`aria-label` or `sr-only`).
  - *Spacious areas* (forms, dialogs): Clear text starting with an active verb (1–3 words, e.g., `Save`, `Deploy`) without decorative icons.
- **Existing Icon Buttons**: Keep existing icon-only controls (e.g., close, search, back) as icon buttons; ensure they have accessible names.
- **CTA Exception**: Only a screen's single primary CTA may combine both icon and text.
- **Secondary/Dismiss**: Never put decorative icons on secondary, cancel, or dismiss actions.

### Data & Status
- **Status**: Use concise tokens/badges (`Healthy`, `Failed`) instead of full sentences.
- **Timestamps & Numbers**: Keep compact and relative (`2h ago` instead of `Backed up 2 hours ago`).
- **Visual Hierarchy**: Emphasize primary identifiers in the first column; subordinate metadata visually.

### Empty States & Modals
- **Empty States**: Show a ghost wireframe/outline preview of the target layout + short heading (<5 words) + single primary action button. Eliminate welcome paragraphs.
- **Confirmation Modals**: Name the specific subject and action in the title and button (`Remove Sarah Chen?` / `Remove Member`), avoiding generic `Confirm` / `Yes` / `OK`. State irreversible consequences in one direct sentence.

## Verification Checklist

- [ ] No placeholder echoes its field label.
- [ ] No card or section header has decorative icons or filler subtitles.
- [ ] Accessible names (`aria-label`, `sr-only`) preserved on all icon controls.
- [ ] Mixed button icons eliminated in spacious areas; compact areas use icon-only + accessible label.
- [ ] Statuses displayed as badges/tokens, not prose sentences.
- [ ] Empty states use layout previews rather than greetings/marketing copy.
- [ ] Modals and destructive buttons name the explicit action and consequence.
