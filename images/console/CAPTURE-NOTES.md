# Console screenshot capture notes

Interim captures for the Get Started pages, taken against the local dev Console
(`app.apologist.test`). Intended to be replaced by staging captures later.

## Method

Capture **light and dark at every step**, not one full pass per theme. Console data
changes as you move through a workflow (creating an Agent adds activity records and
populates the Agents list), so a theme-per-pass approach produces mismatched pairs.

Theme is driven by `localStorage.theme` (`light` | `dark`) plus an `fi dark` class on
`<html>`. Set the value, then navigate — the class is applied on load.

## Fixed capture state

Viewport 1440x900. Before each shot, inject:

```css
.environment-indicator { display: none !important; }   /* green "Local" dev badge */
.fi-ta { display: none !important; }                   /* see below */
*, *::before, *::after {
  transition: none !important; animation: none !important; caret-color: transparent !important;
}
```

then `await document.fonts.ready`.

`.fi-ta` is Filament's table component. Hide it **only** on the Dashboard and the Agent
Summary page, where it renders the "Recent Activity" and "History" audit tables. Those
show the signed-in user's real name and relative timestamps ("1 minute ago"), which the
Phase 1 plan excludes. Do **not** hide it on the Agents list, where `.fi-ta` is the
content being documented.

Assert before each capture that the rendered text contains no
`/Christine|Abernathy|ago\b/` match.

## Shots

| File | Route | Crop |
| ---- | ----- | ---- |
| `console-dashboard-{light,dark}` | `/1` | full viewport |
| `agents-list-{light,dark}` | `/1/agents` | full viewport |
| `agent-create-name-{light,dark}` | `/1/agents/create` | `.fi-page` |
| `agent-create-domain-{light,dark}` | `/1/agents/create` | `.fi-page` |
| `agent-created-summary-{light,dark}` | `/1/agents/1/edit?tab=summary::data::tab` | `.fi-page` |
| `agent-live-site` (single) | `https://seeker.apologist.test:3000/` | full viewport |

Form field ids are `form.name`, `form.slug` (subdomain), `form.root_domain`.
Fixture: Agent named **Seeker** at **seeker.apologist.test**.

`.fi-page` crops the content area with no trailing whitespace; the full viewport is used
where the left-hand navigation is part of the point.

## Getting back to an Agent-free state

The Agents list and Dashboard shots must be taken with no Agent present. `Archive` on the
Agent edit page is a Laravel soft delete with a matching `Restore` action, so it is
reversible: archive to capture the empty states, then restore for the Summary shot.
There is no hard-delete action in the Agents list row.

## The running Agent site (apg-agent, port 3000)

Served by the Next.js frontend, not Console. `<html>` is hardcoded `class="dark"` with no
theme key in localStorage: the site's appearance comes from the Agent's branding config,
not a visitor toggle. So this is a **single image with no light/dark variants**, and it
stays dark even when the docs are viewed in light mode.

Do **not** apply the blanket `animation: none` rule here. The intro headline fades in from
`opacity: 0`, so killing the animation captures an empty hero. Instead wait for the
headline text to be visible, pause ~1s, then disable transitions only.

The browser tab title reads "Aquinas". That is the default `agent_frontends.meta_title`
inherited by a newly created Agent, not a different Agent being served: the page really is
Seeker (`agents.id = 1`), confirmed by matching `meta_description`. Playwright screenshots
exclude browser chrome, so the title does not appear in the image. Worth flagging to the
product owner as a branding default.

Note `handleMissingAgent()` in `apg-agent/app/lib/db.js` falls back to `getDefaultAgent()`
when a host does not match any Agent, so a wrong-host capture would silently show some
other Agent. Verify identity against the database rather than trusting the rendered page.

## Known gaps

- Root Domain is a native `<select>`; its open option list is drawn by the OS and cannot
  be screenshotted. Document the available root domains in text if needed.
- Navigating away from a filled create form raises a native "unsaved changes" dialog.
  Accept it before continuing.
- Activity/History tables are suppressed rather than populated with synthetic data. Once
  the test user is renamed to a synthetic identity, these can be shown instead of hidden.
