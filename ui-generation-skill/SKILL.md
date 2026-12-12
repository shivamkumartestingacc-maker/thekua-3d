# UI generation skill: Vudio onboarding workflow

Source: Vudio Onboarding Case Study (artifact C7SUq7bKtTeQLXcHFjohQA), Vudio Design System (PmmhWsL4kbRM16m8WCbCdm), Vudio Onboarding Screens (NbiHZfwhVrFCEwKw8VvGAf).
Not yet confirmed: the video itself and the exact prompts you gave. Items marked TODO need them.

## When to use
- Onboarding or first-run flow for a B2B SaaS app.
- Goal: users complete setup and first real output without a support call.

## Inputs to collect first
1. Product: what it does, who uses it, what "activated" means.
2. Problem signals: support tickets, repeat calls, drop-off points.
3. Brand and tokens: existing design system, or build one (see step 2).
4. Platforms or channels the product connects to.
5. TODO: any other input you always give.

## Steps

1. Problem and goals (write first, one page)
   - State the problem in 3 to 4 cards (e.g. new kind of product, manuals don't stick, support time grows).
   - Define activation as 2 to 4 concrete actions (e.g. see the product, connect one account, make first asset).
   - Every later screen must push toward an activation action.

2. Design system, atomic order
   - Tokens: brand, neutrals (50 to 950), tool/feature hues, status colors, type scale, spacing, radius, elevation.
   - Atoms: buttons (primary, upgrade, secondary, ghost, danger; S/M/L; disabled), status tags, inputs, switches, checkboxes, icon buttons, avatars, chips.
   - Molecules: form field, search, segmented control, tag input, nav item, account row, menu, toast, tool tile, post card, plan card, automation node, connector.
   - Organisms: sidebar, top bar, create grid, recent posts.
   - Templates: page scaffolds with gap markers where content goes.
   - Components never use raw hex or px; they reference tokens.

3. First-visit home (screen 1)
   - Show the primary action once. Put secondary links in the top bar.
   - Use a short ordered list of steps. Each card: outcome name, time estimate, status ring.
   - Reuse the same cards on the activated home so nothing is relearned.

4. Guided steps (screens 2 to 4)
   - Explain before asking: a "what it does" slide set before any input.
   - Put the hardest question early (e.g. business vs personal account before sign-in).
   - Each step: same layout, guide beside the control (never on top), permissions in plain words.
   - Creation step: full screen, numbered step bar, one input mode at a time, sensible defaults preselected.

5. Guided help rules
   - Show only at steps where users get stuck.
   - Two sentences max: title says what or why, one line of context.
   - Always optional: step count, back, next, close, and a "see how it works" docs link.
   - Each guide answers a question support used to get on calls.

6. Activated home (screen 5)
   - Shrink setup to a pill. Give space to next steps and to what the user already made.
   - Offer next features in order, each with its own guide.

7. Iterate
   - Keep every round. Name each as earlier iteration or redesign option (A, B, C, D...) and the final.
   - Compare options on hierarchy, clarity and logic, not taste.

8. Impact and learnings
   - Report business metrics (repeat onboardings, tickets, time to first asset). Use numbers only if real.
   - End with 4 to 5 learnings written as rules (e.g. "teach inside the task", "name outcomes, not features").

9. Deliver
   - Case study page: problem, goals, solution screens, impact, iterations, learnings.
   - Design system page and screens page as separate artifacts.
   - TODO: publish method you use (artifact, Figma, file).

## Output checks
- Every screen maps to an activation action.
- No raw hex or px in components.
- Guides never cover the control they explain.
- Empty, error and success states exist for each step.
- Mobile width works (16px gutter, no horizontal page scroll).
- TODO: your own checks from the video.

## Prompt pattern
TODO: exact prompts from the video. Need transcript or the prompts themselves.

## Source trail
- Case study: artifact C7SUq7bKtTeQLXcHFjohQA
- Design system: artifact PmmhWsL4kbRM16m8WCbCdm
- Screens: artifact NbiHZfwhVrFCEwKw8VvGAf
- Video: TODO link or file path
