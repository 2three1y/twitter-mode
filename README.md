# Twittermode client shell bundle

## File map
- `index.html` — social client entry page and semantic landmarks.
- `clients.html` — standalone client-selection page.
- `clients.js` — radio-group save/reload behavior.
- `app.css` — all 12 client skins; no per-era stylesheets.
- `app.js` — client picker, switch behavior, local persistence and minimal demo composer.
- `manifest.webmanifest` — PWA metadata.
- `sw.js` — shell asset cache for offline-first startup.
- `era-tokens.csv` — archived capture sources and token confidence by era.

Serve this directory from HTTPS or localhost to enable PWA installation and service workers. The service worker precaches both pages and their scripts. Opening `index.html` or `clients.html` directly works for the UI; browsers do not allow service workers/install prompts on `file://`.

## Client switch and persistence
The dedicated `clients.html` page is the switcher. Its real native radio group is ordered: **Native**, **2006**, **2007**, **2008**, **2009**, **2010**, **2011**, **2012**, **2015**, **2016**, **2018**, **Legacy (2019–2022)**. Native radios provide arrow-key movement, a visible focus ring, and an announced checked state. **Save** writes `looscid-client` to localStorage and announces the saved client. **Reload in this client** returns to `index.html`; the app boots in that client, focuses its main landmark, and announces the active client. Save alone does not apply the new layout until reload. Entry points: **Settings: Clients** in the main header/settings area and **Account Options > Clients (Appearance)** in the account menu; the timeline navigation also links to Clients (Appearance).

## Shared data layer; avoid duplicate features
This prototype keeps one timeline and composer DOM shared between shells. In the repo, keep classic and native shell renderers as separate presentation modules, but share one data/auth service outside them: normalized timeline records, chronological pagination, replies as separate pages, account/session state, post submission, and preferences. At boot, read `looscid-client`, initialize the selected renderer, then pass the same service interfaces/state into either. Shells own only presentation and navigation; never fork feed, auth, or feature logic. Persist switch preference in localStorage (or user settings through shared service when authenticated).

## Captured eras and token notes
The bundle's base token values are defined in `app.css` as custom properties and era selectors. Values were hand-mapped from archived captures; older values are explicitly approximations where CSS could not be fetched. Approximate sets: 2006 `#c6e2ee`, Georgia, 720px, 76px avatar; 2008 `#c0deed`, Arial, 780px, 72px; 2010 `#c0deed`, Arial, 780px, 72px. 2007/2009 share the early blue family; 2011/2012 use `#f5f8fa`; 2015/2016 use the flat `#f5f8fa`/`#1da1f2` palette; 2018 white surface and two-pane layout; legacy uses white surface, `#1d9bf0`, centered narrow timeline. The 2012 layout adds Discover/Connect; 2015–16 is flat and left-nav; 2018 has a context sidebar; legacy is centered/narrow. Exact source capture dates, URLs, asset status and approximated/extracted labels are recorded in the included token table if retained alongside this bundle.

## Earliest reference and what this is not
There is no 2001 or 2005 Twitter era: Twitter did not exist then. Odeo was founded in 2005; the first tweet was March 2006 and public launch July 2006. The earliest available reference here is the Wayback capture dated December 30, 2006, from the original twttr branding period. Historical notes such as “What are you doing?” are not a fabricated earlier client.

This is a hand-written reimplementation informed by archived rendered output, not Twitter's source repository. Wayback captured rendered HTML and compiled/minified CSS/JS bundles where available, not original pre-compile source or server-side code. No Twitter class names, private source, backend, or server are copied or regenerated. 2006, 2008 and 2010 tokens remain explicitly approximate; archived assets can be missing or blocked.

Use Control + Shift + m to toggle the tab key moving focus. Alternatively, use esc then tab to move to the next interactive element on the page.
