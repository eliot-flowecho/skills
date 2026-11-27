# UI review

Every screen needs the owner's approval before the first release. Review runs
alongside development: screens wait in review while building continues.

## Preview

- **A dev-only route inside the real app**, compiled out of production builds.
  It renders the real page inside the real shell, with full navigation at real
  width, using the production components. Only the data sources change: a
  mock server or fixture responses injected at the existing service
  boundaries, so no real request leaves. Clicks, keys and input run the real
  logic.
- **A floating preview panel**, top-right, collapsible to a small button. One
  row of buttons per dimension, the current option highlighted, one click to
  switch:
  - page
  - state
  - role
  - language
  - light / dark
  - variant
- **Every combination is a URL** (search params), so a link opens the exact
  page, state and variant.
- **States cover whatever applies to the screen**: typical data, empty,
  loading or in progress, offline, error, extreme content (long text, CJK and
  mixed scripts, right-to-left), extreme counts, differences by role or
  permission, each language, light and dark, wide and narrow. A screen is
  ready for review when every state the spec gives it has a switch.

## Direction first

The first slice with UI settles the visual direction (palette, type, spacing,
density, corner radius, app shell) before other screens multiply. Add rows to
the panel for the direction tokens, so the owner chooses by switching rather
than by describing. If the spec names a reference product, the owner decides
how closely the look follows it.

## Variants

Offer variants where neither the spec nor a reference product decides the
design: the app shell, first-run and setup flows, screens the reference lacks,
admin pages. Make them structurally different (layout, navigation model, where
information sits), not restyled copies. They switch in the same panel. When
the owner picks one, delete the rest.

## Pending list

Keep the review list outside the code repo: screen, state, variant, URL,
status (pending, changes requested, approved) and the owner's notes. The owner
approves in chat; record it when they do. A screen that changes after approval
goes back to pending. Screenshot baselines per screen and state (Playwright)
make that automatic.

## Reports

For each screen handed over: the URL, what changed since the owner last
looked, and the one decision needed, if any. At the end of each slice: the
whole pending list.
