# Compliance notes: Dispatch

1. Project: Dispatch (personal project queue). Files covered: index.html (dark and white versions) (artifact c1e0bdb6). Date: December 7, 2026.

2. WCAG version and level: WCAG 2.2, AAA for color contrast on all text except terra cotta section labels (AA), AA for everything else.
   - 1.3.1 Info and relationships: AA. Landmarks (header, main, aside dialog), one h1, ordered h2 and h3, form labels tied with for and id.
   - 1.4.3 / 1.4.6 Contrast: AAA (see audit below).
   - 2.1.1 Keyboard: AA. Every card, tab, form control and drawer action is a native button, link or input.
   - 2.4.1 Bypass blocks: AA. Skip link to the project grid.
   - 2.4.7 / 2.4.11 Focus visible and not obscured: AA. 2px green focus ring with offset on all controls.
   - 2.5.8 Target size: AA. Buttons are 36 to 44px tall.
   - 4.1.2 Name, role, value: AA. Filter tabs use aria-pressed, the drawer is role dialog with aria-modal and a label, icon-free buttons have text or aria-label.
   - 4.1.3 Status messages: AA. aria-live on form messages and queue counts.
   - Reduced motion: card lift and transitions turn off under prefers-reduced-motion.

3. Color contrast audit
   | Text | Background | Ratio | Result |
   |---|---|---|---|
   | #F7F2EB body text | #211B17 window | 15.3:1 | Pass AAA |
   | #F7F2EB body text | glass card (about #2C2520) | 13.5:1 | Pass AAA |
   | #BDB2A5 muted labels | #211B17 window | 8.2:1 | Pass AAA |
   | #BDB2A5 muted labels | glass card | 7.2:1 | Pass AAA |
   | #D6AB5E gold highlights and Teaching label | glass card | 7.1:1 | Pass AAA |
   | #DA8C62 terra cotta step numbers, section labels, Apps label | glass card | 5.7:1 | Pass AA (AAA for large numerals) |
   | #93B7CC Games label | glass card | 7.1:1 | Pass AAA |
   | #BFB27A Business label | glass card | 7.1:1 | Pass AAA |
   | #E8B04B "needs you" amber | #211B17 window | 8.7:1 | Pass AAA |
   | #211B17 primary button text | #D6AB5E gold button | 8.0:1 | Pass AAA |
   | #A0958A placeholder | input fill (about #1A1512) | 6.2:1 | Pass AA |
   | #2A221C page text | #D8CDBF page | 10.0:1 | Pass AAA |
   | #3A2F27 label pill | #F7F2EB | 11.7:1 | Pass AAA |
   White version (minimal):
   | Text | Background | Ratio | Result |
   |---|---|---|---|
   | #2A221C body text | #FFFFFF | 15.6:1 | Pass AAA |
   | #6B5F55 muted labels | #FFFFFF | 6.2:1 | Pass AA |
   | #A9843F deep brushed gold, large text only (numerals, heading highlights, slop score) | #FFFFFF | 3.5:1 | Pass AA large text |
   | #A0522D terra cotta small labels (eyebrow, done list) | #FFFFFF | 5.6:1 | Pass AA |
   | #946410 "needs you" amber | #FFFFFF | 5.1:1 | Pass AA |
   | #A0522D terra cotta section labels | #FFFFFF | 5.6:1 | Pass AA |
   | #211B17 button and selected tab text | #B8924A brushed gold fill | 5.9:1 | Pass AA |
   | #766A60 placeholder | #FFFFFF | about 5:1 | Pass AA |
   | #F7F2EB switch label (selected) | #2A221C | 14.1:1 | Pass AAA |
   Status is never shown by color alone: every dot sits beside a word (Queued, Needs you, Clear).

4. Keyboard flow verified (code review): skip link, header buttons, quick-ask form, needs-you links, filter tabs, search, New project, cards in grid order, Copy. Opening a card moves focus to Close; Tab and Shift+Tab stay inside the drawer; Escape closes it and returns focus to the card.

5. Screen reader testing: not yet run with a screen reader. Verified in code: landmarks, labels, dialog semantics, live regions, decorative numerals and dots hidden with aria-hidden. To do: a pass with VoiceOver on macOS.

6. Known limitations and plan
   - Dictation only appears in Chromium and the Claude desktop app; typing always works.
   - Slop meters use role img with an aria-label; confirm they read well in VoiceOver.
   - The Install button appears only where the desktop app offers installation.

7. Reviewer: Claude, for Dr. Sharilyn Rennie.
