# ThriverDriver — Prototype

A 6-screen clickable prototype for a clinical-trials matching product: an AI-guided
patient intake, a doctor portal, a consultation calendar, a trial detail page, a
"Find Trials" search/map, and a patient's trial tracker.

This is a **design/product prototype, not production code**. It exists to test the
product idea end-to-end with real interaction (chat flow, search, map clicks, form
submission) before anything is built against a real backend. See
[**Known limitations & handoff plan**](#known-limitations--handoff-plan) before
building on top of it.

## Live site

https://resplendent-torte-47ef88.netlify.app

## Running locally

```
netlify dev
```

Requires the [Netlify CLI](https://docs.netlify.com/cli/get-started/) and a login
linked to the `resplendent-torte-47ef88` project (for the `/api/claude` function —
see below). Without that link the site still runs; only the AI intake chat falls
back to its scripted responses (see `netlify/functions/claude.js`).

## File map

| File | Screen | Notes |
|---|---|---|
| `index.html` | Sign up → AI intake chat → results → booking → confirmation | Single-page app: five `.screen` divs shown/hidden via JS, not five real pages. Entry point for all three sign-in paths (Patient / Doctor / Internal). |
| `trials.html` | Find Trials | Card view + a functional interactive US map (inline SVG, public-domain state paths, no external map API/key). Doctor sign-in lands here. |
| `trial.html` | Trial detail | Inclusion/exclusion criteria, locations, and a "compare with a patient" panel. Reached from `trials.html` cards/map or from `doctor.html` patient matches. |
| `tracker.html` | My Trials | A patient's (or, contextually, a doctor's) trial list. Includes the "Upload a clinical trial" form. |
| `doctor.html` | Doctor / physician portal | Patient queue, per-patient AI intake summary, trial matches. Reached via **Internal sign in** only. |
| `calendar.html` | Doctor's consultation calendar | List view + calendar view of upcoming/pending/completed patient calls. |

There is no build step. Each page still has its own inline `<script>`, but the
shared visual foundation now lives in two linked stylesheets instead of being
copy-pasted six times:

| File | Contains | Linked from |
|---|---|---|
| `css/tokens.css` | All color/type/radius variables (`:root`), one canonical value per token | All 6 pages |
| `css/components.css` | The shared nav + sidenav shell (confirmed byte-identical across pages before extraction) | `doctor.html`, `calendar.html`, `trials.html`, `trial.html`, `tracker.html` |

`index.html` links only `tokens.css` — its nav and screen layout are a
genuinely different design (the sign-up/intake flow, not the app shell), not
duplication, so it isn't forced into `components.css`.

`trials.html` layers one small, **documented** local override on top of
`tokens.css`: its "Conditions" badge uses an indigo (`#5458A6`) sourced
directly from the team's Figma file, distinct from the navy `--blue`
(`#1A5276`) used everywhere else. That's an intentional design decision, not
drift — see the comment at the top of `trials.html`'s `<style>` block.
`trial.html`'s own Conditions badges still use the shared navy, so the two
pages don't yet visually match each other on that one detail — worth a design
call, not something this refactor should decide silently.

## The three sign-in paths

`index.html`'s top nav has three entry points, each simulating a different user
role (there is no real authentication — these are just different landing pages):

- **Patient? Sign in** → the AI intake chat (`s-intake` screen, same file)
- **Doctor? Sign in** → `trials.html` (search/browse trials, drill into `trial.html`)
- **Internal sign in** → `doctor.html` (the physician's own patient queue —
  the admin-style view; not intended for a doctor who's just browsing trials)

## What's real vs. mocked

| Feature | Status |
|---|---|
| AI intake chat | **Real** — calls `netlify/functions/claude.js`, a serverless proxy to the Claude API. Falls back to a scripted conversation (`fallbackMsg()` in `index.html`) if the call fails, so the demo works without an API key. |
| Booking a specialist call | **Real** — embeds a live Calendly widget (`index.html`, `#s-booking`). |
| Everything else (patients, trials, matches, calendar entries, PDF download) | **Mocked.** Hardcoded JS objects per file — see the data-duplication note below. |
| "Upload a clinical trial" (`tracker.html`) | Functional client-side only: writes to `localStorage['thriverdriver_customTrials']`, which `trials.html` reads on load and merges into its trial list/map. Nothing is sent to a server. |

## Current mock data (where it lives today)

There is no single "Patient" or "Trial" model yet — see finding #4 below. Until
Phase 3 consolidates them, here's where each shape actually lives:

| Object | File | Shape | Keyed by |
|---|---|---|---|
| `PATIENTS` | `doctor.html` | `{name, age, initials, status, callLabel, location, diagnosis, matchTotal, intake: [[label, value], …], matches: [{nct, name, site, fit, tags}]}` | short id, e.g. `sarah` |
| `PATIENTS_MINI` | `trial.html` | `{name, diagnosis, intake: [[label, value], …]}` — a trimmed re-copy of `PATIENTS`' intake array, for the "compare with a patient" panel | same short ids as `PATIENTS` |
| `TRIAL_DB` | `trial.html` | `{title, sponsor, phase, status, locations, inclusion: [string], exclusion: [string], …}` | NCT number, e.g. `'NCT04812340'` |
| `TRIALS` | `trials.html` | `[{nct, title, site, city, state, phase, status, spots, conditions: [string]}]` | flat array, no key |
| `APPTS` | `calendar.html` | `[{id, name, initials, dx, status, date, time, duration, platform}]` | flat array; `id` overlaps `PATIENTS`' keys but the roster itself doesn't fully match |

Same patient (`sarah` / "Sarah Martinez"), same trial (`NCT04812340`), three
different field names for similar data (`diagnosis` vs `dx`, `intake` array vs
nothing) depending which file you're in. **This is what Phase 3 fixes.**

## Known limitations & handoff plan

A full technical audit (semantic HTML, CSS/JS architecture, accessibility, data
model) was done alongside this README. Headline findings:

1. ~~No shared foundation~~ — **done.** The nav, sidenav, and design tokens
   were independently re-implemented 4–6 times; they now live in
   `css/tokens.css` / `css/components.css` (see [File map](#file-map)).
2. **Zero semantic HTML** — no `<h1>`–`<h6>`, no landmark elements
   (`<main>`/`<header>`/`<footer>`/`<section>`), no `aria-label`/`role`
   anywhere in ~4,000 lines. 21 elements are clickable `<div onclick>` instead
   of `<button>`/`<a>`. *Not yet started.*
3. ~~Design tokens drift~~ — **done**, resolved as part of #1 above.
4. **Mock data duplicated into 4 incompatible shapes** — the same patient
   (e.g. Sarah Martinez) and the same trial (e.g. `NCT04812340`) are hardcoded
   independently in `doctor.html`'s `PATIENTS`, `trial.html`'s
   `PATIENTS_MINI`/`TRIAL_DB`, `trials.html`'s flat array, and
   `calendar.html`'s `APPTS` — with different field shapes and, in
   `calendar.html`'s case, a patient roster that doesn't even match
   `doctor.html`'s. **This is the thing to fix first when wiring up a real
   API** — there's no single "Patient" or "Trial" model to point a backend at.
   *Not yet started.*
5. **All 54 event handlers are inline `onclick=""`** — zero
   `addEventListener` calls, no modules. Porting any screen into a framework
   means rewriting every handler from scratch. *Not yet started.*
6. No linter, no tests, no `package.json`. This README is the first piece of
   documentation. *In progress.*

Proposed order of work (each phase ships independently, nothing below requires
a rewrite of a working screen):

1. ✅ Extract `tokens.css` + `components.css`, resolve the token drift.
2. Fix semantics: real headings, landmark elements, `<button>` instead of
   `<div onclick>`, `aria-label` on icon-only controls, visible focus states.
3. Consolidate mock data into one `patients.js` + `trials.js` module each page
   imports — the prep step for swapping in a real API.
4. Replace inline `onclick` with `addEventListener` in small per-page scripts.

## Netlify

`netlify.toml` publishes the repo root and proxies `/api/claude` to
`netlify/functions/claude.js`. Deploy with `netlify deploy --prod` from this
directory (requires being logged in and linked to the `resplendent-torte-47ef88`
project — check with `netlify status`).
