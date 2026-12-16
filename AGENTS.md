# AGENTS.md

This repository is the website for the **Cobb Bridge Club**, a friendly (and slightly fictional)
beginner bridge club in Cobb, California. It is a hand-built Jekyll site with a deliberately retro,
late-1990s look: neon colors, beveled panels, a scrolling ticker, a chalkboard bulletin, and
original SVG artwork.

The night-hike almanac has its own guide: **[NIGHT.md](NIGHT.md)**. It covers the generator, the sky
panels, the live conditions, the Milky Way rules, and how the forecasts and estimates work.

## Deployment model

- The site is deployed by a **custom GitHub Actions Jekyll workflow**
  (`.github/workflows/pages.yml`). The workflow installs the small Node build-tooling dependency,
  regenerates the 90-day night-hike almanac and sky forecast (every three days, and on every push),
  builds the site with Jekyll, and deploys the result to GitHub Pages. See [NIGHT.md](NIGHT.md) for
  the almanac itself.
- This switch was made because the night-hike chart is generated at build time, which the native
  GitHub Pages build cannot do. The workflow uses GitHub's official Pages actions
  (`configure-pages`, `upload-pages-artifact`, `deploy-pages`) and still uses **no Jekyll plugins**.
- The build installs a **pinned Jekyll** (`gem install jekyll -v 4.4.1`) on Ruby 3.4 instead of
  using `actions/jekyll-build-pages`. That action wraps the `github-pages` gem, which is still on
  Jekyll 3.10.0 and Ruby 3.3, forces `safe: true`, and injects the Pages default theme and plugins.
  A one-off comparison built this site with both and produced identical output, but the two Jekyll
  majors drift on Sass modules (`@use`), any plugin, and markdown pages without front matter. Pages
  only serves static artifacts here, so matching the local version is the safer default.
- Keep the workflow's Jekyll version in step with the local `jekyll -v`. When upgrading Jekyll
  locally, bump the `gem install jekyll -v` line in the same commit; a mismatch reintroduces the
  silent local-vs-CI drift the pin is meant to prevent.
- The repository also contains a committed copy of `assets/data/night-hikes.json` so a plain local
  `jekyll serve` has data even before the generator is run. Details in [NIGHT.md](NIGHT.md).
- Use Jekyll's **`relative_url` filter** for internal links and assets (for example
  `{{ '/assets/css/style.css' | relative_url }}`). `baseurl` is empty because the site is served
  from the domain root; `relative_url` keeps links and assets working even on deep 404 URLs. Keep
  this rule under any deployment model.
- Do **not** add a `.nojekyll` file. It would disable the Jekyll build.
- Deploying is a **human/operator task**, not an agent one. A person must push the default branch
  and configure the repository under **Settings → Pages → Build and deployment → Source: GitHub
  Actions**. Agents cannot change repository settings: just report what is needed and leave the
  click-through to the human.

## Repository layout

| Path                            | Purpose                                                                                                                                 |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `_config.yml`                   | Jekyll configuration; excludes repo-only files from the published site.                                                                 |
| `_layouts/default.html`         | Shared page shell: banner, masthead, navigation, ticker, footer.                                                                        |
| `_layouts/plain.html`           | Minimal standalone shell: no site chrome, optional per-page `page_style`, loads only analytics.                                         |
| `_layouts/session.html`         | Renders one session's notes from the `_sessions` collection.                                                                            |
| `_layouts/redirect.html`        | Minimal moved-page shell: canonical link, instant redirect, and a fallback link.                                                        |
| `_sessions/`                    | Session notes as Markdown, one `YYYY-MM-DD.md` file per session.                                                                        |
| `study/`                        | The study hall at `/study/`, prep at `/study/prep/`, and thin pages that expose a session at `/study/N/` and `/study/YYYY-MM-DD/`.      |
| `study/distr.html`              | Suit Distributions reference at `/study/distr/`: suit-split odds by number of missing cards.                                            |
| `s/`                            | Redirect stubs that keep the old `/s/`, `/s/prep/`, `/s/N/`, and `/s/YYYY-MM-DD/` URLs working.                                         |
| `bidding/`                      | Bidding landing page at `/bidding/` and the SAYC reference page at `/bidding/sayc/`.                                                    |
| `index.html`                    | The homepage content.                                                                                                                   |
| `404.html`                      | GitHub Pages 404 page.                                                                                                                  |
| `intro.html`                    | Redirect to `/study/prep/`, kept so the old `/intro/` URL keeps working.                                                                |
| `assets/css/style.css`          | All styling (plain CSS, no Sass).                                                                                                       |
| `assets/js/retro.js`            | Small vanilla-JS enhancements: visitor counter, webring joke, click sparkles, and an autoplaying, toggleable chiptune "MIDI" tune.      |
| `assets/js/analytics.js`        | Shared GA4 helpers (`window.clubTrack`, `window.clubTrackFailure`), the YouTube `video_watch` listener, and the outbound-link listener. |
| `assets/js/session-comments.js` | Text-selection comments on session notes, backed by Firebase.                                                                           |
| `assets/js/pbn-deal.js`         | Draws static deal diagrams from `pbn` code blocks in session notes.                                                                     |
| `movie-nights.html`             | The movie-night planning board at `/movie-nights/`: movie and date proposals, votes, trailers.                                          |
| `assets/js/movie-nights.js`     | Movie-night proposals and votes, backed by the same Firebase database as the session comments.                                          |
| `assets/images/*.svg`           | Original artwork: hero scene, card fan, construction sign, badges, favicon, moon-hike and movie-night scenes.                           |
| `assets/images/robson.webp`     | Robson Level 1 course thumbnail used on the prep page.                                                                                  |
| `.github/workflows/pages.yml`   | Regenerates the almanac, builds Jekyll, and deploys to GitHub Pages.                                                                    |
| `package.json`                  | Build-tooling dependencies (`astronomy-engine`, `satellite.js`) and the generator and moon-sun scripts.                                 |
| `scripts/moon-sun-cli/`         | Standalone terrain-aware and sea-level sun/moon rise/set CLI; not used by the website build.                                            |
| `NIGHT.md`                      | The night-hike guide: almanac rules, sky panels, forecasts, estimates.                                                                  |
| `ANALYTICS.md`                  | Catalog of every GA4 event: when it fires, its parameters, and the privacy rules.                                                       |
| `AGENTS.md`                     | This guide.                                                                                                                             |
| `pbn/`                          | Local PBN tooling for checking deals; `pbn/README.md` explains it. The downloaded tools inside are git-ignored.                         |

The night-hike page and generator files (`night-hikes.html`, `assets/js/night-hikes*.js`,
`assets/data/night-hikes.json`, `scripts/night-hikes*`) are listed in [NIGHT.md](NIGHT.md).

## Session notes

Session notes are Markdown files in `_sessions/`, named for the date of the session
(`YYYY-MM-DD.md`). Each file starts with front matter:

```yaml
---
session: 1
date: 2026-11-12
title: Session 1
description: What the session covered, in one line.
---
```

`session` is the short number used in `/study/N/`; `date` is the date of that session, used in
`/study/YYYY-MM-DD/`. The collection itself is not output. To publish a session, add two thin pages
in `study/`:

- `study/N.html` with `layout: session`, `session: N`, `body_class: session-page`, and
  `permalink: /study/N/`
- `study/YYYY-MM-DD.html` with the same values and `permalink: /study/YYYY-MM-DD/`

Both pages render the same collection document, so do not put note text in them. The session layout
exposes the session number and date as data attributes for features that need a stable page key. Old
`/s/N/` and `/s/YYYY-MM-DD/` addresses stay published as redirect stubs in `s/`.

Neither thin page repeats the `description`. For a page with `session` front matter,
`_layouts/default.html` looks up the collection document with the same `session` number and uses its
`description` for `<meta name="description">`, so the study-hall card and the page metadata cannot
drift apart. An explicit `description` on a page still wins over that lookup, which is how every
non-session page supplies one. The value is YAML, so keep it on one line and quote it if it contains
a colon: an unquoted `: ` makes Jekyll fail to read the whole front matter.

Every session page carries `<link rel="canonical">` pointing at `/study/N/`, so search engines fold
the dated URL into the short one. The layout derives it from the page's `session` front matter (an
explicit `canonical:` in front matter still wins), and builds the absolute URL with `site.url` from
`_config.yml`, which must stay in step with the `CNAME` file.

`study/index.html` (permanent URL `/study/`) is the study hall: one column of learning material,
newest first. It loops over `site.sessions` sorted by the `session` number, newest first, so the
latest session is at the top, and puts the prep page `study/prep.html` (`/study/prep/`) at the
bottom. That ordering is deliberate: read down from the top for a refresher, or start at the bottom
and work up to go through everything from the beginning. Each card is a date, a title, and one line
about the session; the title itself is the link, so there is one name and one tab stop per card.
Sessions link their short `/study/N/` address only. The dated `/study/YYYY-MM-DD/` addresses are
still published and canonicalized for old links and search, but the study hall does not list them.
The list is plain Liquid, not a collection document, so it needs no per-session edit.

The `session` number is the ladder: the study hall and the previous/next links both order by it, so
the site cannot disagree with itself about which session comes first. `date` is display data only,
and it must still increase with the number; a session dated out of order shows up as an
out-of-sequence date on the study hall, not as a broken ladder. A document needs an explicit `date:`
in its front matter, because Jekyll does not read the date from a collection file name (a document
without one would be dated at build time).

Every session page ends with previous and next links, built by `_layouts/session.html` from
`site.sessions` sorted by `session`, so publishing a session needs no edit to the layout or to its
neighbors. The first session has no previous link and the newest session has no next link; a missing
link is left out entirely rather than rendered as a disabled control, and the link that does exist
keeps its own side of the row on wide screens. Both links point at the short `/study/N/` address.

The bidding system is deliberately off that ladder. `bidding/sayc.html` (`/bidding/sayc/`) holds the
two ACBL SAYC booklets — one laid out for Letter paper, one for printing as a booklet — and is where
the club's own system notes can grow. `bidding/index.html` (`/bidding/`) is a deliberately short,
jokey placeholder for bidding material in general, with a single link to SAYC and room for
conventions and cheat sheets later. The study hall links straight to `/bidding/sayc/` from a
separate "Reference Shelf" panel (`panel--alt`), visually apart from the sequence; for now the only
link to `/bidding/` is the "← Bidding" crumb on the SAYC page.

The main navigation is deliberately minimal: Home, Study hall, Night hikes, and Movie nights. The
study hall itself routes to prep (its bottom card) and the latest session (its top card), so the
menu never needs to list individual sessions. `/intro/` is a minimal redirect page with a canonical
link to `/study/prep/`, so old links and search results still land in the right place.

Session pages also load `assets/js/session-comments.js` through the `scripts:` front matter; no
other page loads it. A session that includes a deal also loads `assets/js/pbn-deal.js`, listed
before the comments script so the diagram exists before comment anchors are measured.

A deal is written as a fenced `pbn` code block in the session Markdown. On the page, `pbn-deal.js`
replaces the block with a four-hand diagram and auction, highlights the declaring side's eight-card
fit and the opening leader, and leaves the PBN text as the source of truth and as the fallback when
JavaScript is off. It reads the standard `Deal`, `Auction`, `Dealer`, `Declarer`, and `Contract`
tags.

The diagram is interactive, and the same behavior applies to every deal on any page:

- A toolbar labeled **Show/Hide** toggles the auction, both hands of a partnership, or any single
  hand. Hidden hands show a **Show** button in their place, and the N–S and E–W toggles report
  `mixed` when only one of the pair is hidden.
- **Play deal** deals the cards back out in play order, starting with the player on declarer's left.
  Only cards legal at that moment are enabled: the hand on turn must follow suit when it can, and
  the other three hands are disabled. The center panel counts tricks as a quiet `Trick 2 of 13`
  label, and once a trick is complete that line becomes a yellow `<seat> won trick N` band on top of
  the table, which stays there until it is collected.
- The same center panel carries the turn indicator: a yellow badge with the seat letter, and an
  arrow that points at the hand to play next, so the table itself says whose turn it is. It is shown
  for the whole of the play, whether or not a trick is on the table, and the active hand's header is
  outlined to match. The arrow is aimed by measuring where that hand actually sits on screen, so it
  still points at the right hand when the narrow layouts stack the hands instead of placing them
  around the table; when that hand is hidden and playing itself, it falls back to the compass
  direction. The indicator is decorative (the status line already announces who plays), so it stays
  out of the accessibility tree, and it disappears when the play ends.
- Hidden hands play a random legal card for themselves after a short pause, so a lesson can hide
  three hands and still play the deal through.
- **Undo** takes back the last human card together with any automatic cards that followed it.
  **Restart** puts every card back.
- A finished trick is collected under the table by clicking it, or automatically when the next card
  is led. Collected tricks run from left to right as face-down cards, each one overlapping the trick
  to its left. A pile shows a single card back even though all four cards of the trick are in it,
  and N–S tricks lie upright while E–W tricks lie on their side, so the two sides can be told apart.
  The whole trick, including who won it, is in the pile's accessible label.
- Using the diagram sends GA4 events through `clubTrack`: `deal_play` (with `session`) when **Play
  deal** starts, and `deal_control` with `control` set to `show_hide`, `undo`, `restart`, or
  `collect_trick`. A show/hide event also carries `control_target` (`auction`, `ns`, `ew`, or a
  seat). Automatic play, automatic trick collection, and the initial render send nothing. See
  [ANALYTICS.md](ANALYTICS.md#events).

The auction table always keeps the seats in the order W, N, E, S and reads the way the bidding
happened: left to right, then the next row. A dealer other than West therefore starts the first row
partway along, with the cells before the dealer blank, and the calls wrap onto a new row after
South's cell. Never shift West's call to the front of the row to fill the gap.

The play engine keeps trump from the contract, so a deal needs a `Contract` with a denomination and
a `Declarer` before the play buttons enable.

The block is PBN 2.1 in **import** form, so it needs no tags beyond those five and no `% PBN`
directive. Write the ten as `T`, not `10`: the renderer accepts both and uses `T` throughout — in
the diagram, in `data-card="ST"`, and in the card's rank — while accessible names still say "ten of
spades". Other tools treat `10` as two cards. Before committing a deal, run it through the local
checker:

````bash
sed -n '/^```pbn$/,/^```$/p' _sessions/2026-11-19.md \
  | sed '1d;$d' | node pbn/check-pbn.mjs -
````

It verifies thirteen cards per hand, no duplicated cards, legal calls, and that the contract and
declarer match the auction. The other tools under `pbn/` — `bridge-wrangler` for conversion and
manipulation, the Node `pbn` parser for JSON inspection — are described in `pbn/README.md`. They are
local and git-ignored; the site itself uses none of them.

### Session comments

Readers can select a passage of the notes and attach a public comment to it. Comments are stored in
a Firebase Realtime Database at `https://brdg-lol-default-rtdb.firebaseio.com/`, under
`/comments/<session>/<comment>/` and `/replies/<session>/<comment>/<reply>/`. They are public and
immutable: the rules allow reads and create-only writes, so there is no edit or delete path from the
browser. The rules live in the Firebase console; there is no copy in the repository, because they
are not used at build time.

- A comment stores the session number (from front matter), the name, the body, the quoted passage,
  60 characters of context on each side, and zero-based offsets into a plain-text copy of the notes.
  The quote is the real anchor; the offsets are a fast path. Re-resolution tries the exact quote at
  the old offset, then the exact quote anywhere, then a whitespace-insensitive match, and otherwise
  shows the thread in a "Comments that lost their place" section. There is no fuzzy matching.
- The browser generates its own UUID key and issues `PUT` requests, because the rules grant write
  permission per comment rather than per collection.
- A hidden comment section makes no database requests at all. The toggle is the only thing that
  runs, and the first "Show comments" click fetches and renders. Hiding and showing again reuses
  everything that was already fetched and calculated; only a reload picks up new comments.
- Clicking a highlighted passage briefly flashes the comment it belongs to, and clicking a comment
  pulses the passage it was written on.
- Selecting text with a mouse offers the comment button on release. Touch browsers commit a
  long-press selection after the gesture ends, so the button is also driven by `selectionchange`
  (after a short settle) and follows the selection if the page scrolls. It activates on `touchstart`
  as well as `click`, because iOS Safari clears the selection before dispatching `click`.
- Preferences use `comments:<session>` in `localStorage` (`"hidden"` when hidden, absent when shown)
  and `user:name` for the remembered display name.
- A posted comment or reply sends a GA4 event with `session`: `comment_add` for a comment and
  `comments_reply` for a reply. It fires only after the write succeeds and never includes the name,
  body, or quoted passage. Hiding or showing the section sends `comments_toggle` with
  `comments_state` (`shown` or `hidden`). See [ANALYTICS.md](ANALYTICS.md#events).
- Comments print inline after their passage, and only while they are shown. The toggle, forms, and
  selection button are print-hidden.
- The session layout wraps `♥` and `♦` in `<span class="suit suit--red">` so the red suits render
  red; the Markdown keeps plain suit characters.
- Because the rules forbid deletes, test comments can only be removed from the Firebase console.

## Movie nights

`/movie-nights/` (`movie-nights.html` + `assets/js/movie-nights.js`) is a completely unofficial
planning board: propose movies with YouTube trailers, vote for them, propose dates, and mark
availability. Like the night-hike almanac, it is unrelated to bridge and exists for fun. It uses the
same public Firebase database as the session comments, under `/movie-nights/`.

- `movies/<uuid>` stores `{ v, title, videoId, name, pitch?, createdAt }`. `pitch` is an optional
  description of up to 2,000 characters; blank lines separate paragraphs on the board. The
  11-character YouTube video ID is stored instead of the URL; the canonical watch and embed URLs are
  reconstructed. The form accepts `watch?v=`, `youtu.be`, `/shorts/`, `/embed/`, `/live/`, `/v/`,
  and bare 11-character IDs, with the `www.`, `m.`, `music.`, and `youtube-nocookie.com` hosts.
  Playlists, channels, and non-YouTube hosts are rejected. Trailers open in a click-to-load
  `youtube-nocookie.com` dialog; no YouTube request is made until the reader presses play.
- `dates/<uuid>` stores `{ v, date, name, createdAt }`. There is deliberately no time: the board
  picks the evening, and the club agrees on the hour separately. Past dates are hidden from the
  board but are not deleted.
- `votes/<movie>/<nameSlug>` stores `{ v, name, createdAt }`; `dateVotes/<date>/<nameSlug>` stores
  `{ v, name, choice, createdAt }` with `choice` one of `yes`, `maybe`, `no`. Names are normalized
  to a lowercase slug (diacritics stripped) so one name is one vote per item. Votes are immutable:
  there is no change/unvote path, and the rules should allow create-only writes at each leaf.
- Counts are derived from the vote records, never stored. This avoids read-modify-write races. The
  movie list sorts by vote count, then earliest proposal; date votes are shown as a stacked meter
  with yes/maybe/no counts, and the leading date gets a badge.
- A successful write on the board also sends a GA4 custom event: `movie_vote` (`movie_id`,
  `movie_title`), `movie_propose` (`movie_title`, `has_pitch`), `movie_night_vote`
  (`movie_night_date`, `choice`), and `movie_night_propose` (`movie_night_date`). They fire only
  after the Firebase write succeeds, never for a duplicate the board rejected, and silently do
  nothing when analytics is unavailable. Opening a trailer is a separate `movie_trailer_open` event
  (`movie_id`, `movie_title`), sent when the dialog opens, so it counts curiosity even when nobody
  presses play. To see the parameters in GA4 reports, register them as custom event-scoped
  dimensions; the events themselves appear without that. See [ANALYTICS.md](ANALYTICS.md#events).
- Movie cards can be linked by current rank (`#3`) or by a title slug (`#silent-friend`); date cards
  use the date (`#2026-12-04`) or `#date-1`. The numeric rank follows the current sort order, so it
  can move when votes change; the title slug and date are stable. Sections, the ballot, and both
  proposal forms also have IDs.
- The proposal and vote keys are generated in the browser, and writes use `PUT`, as the comment
  system does. The board loads once and does not poll; reload the page to pick up votes from other
  browsers.
- The shared name field uses `localStorage` key `user:name`, the same key as the session comment
  form, and writes it back after a successful proposal or vote. Names are public; there are no
  accounts.
- Duplicate movie titles (normalized, punctuation-insensitive) and duplicate dates produce an inline
  warning and require a second, explicit "Propose anyway" click.
- The Firebase rules live in the console. The `movie-nights` subtree needs public reads and the
  create-only validation described above. If the rules are missing or wrong, the page shows its
  "projector jammed" error state.

## Local development

Ruby and Jekyll come from the Manjaro/Arch repositories. Installing them is a **one-time
human/operator task**; agents should not run the `sudo` install unless explicitly asked, and should
report missing tools instead:

```bash
sudo pacman -S jekyll tidy prettier
```

The night-hike generator needs Node 26 or newer. See [NIGHT.md](NIGHT.md) for installing and running
it, and for the summer-chart test recipe.

Agents can then serve the site with live reload:

```bash
jekyll serve --livereload
```

Note: During a development session/collaboration of a human and an agent, there is no need to stop
that server every time when the agent finished work for one human's prompt. Instad the agent should
keep that local dev server running and use it in the next steps in the development session.

Then open <http://localhost:4000/>. The almanac lives at <http://localhost:4000/night-hikes/>.

To build only:

```bash
jekyll build
```

The generated site goes to `_site/`, which is gitignored. There is no Gemfile or bundler step; npm
is only for the build-time night-hike generator, not for the browser.

## Checks

Build, then validate the generated HTML and check formatting:

```bash
jekyll build
tidy -qe _site/index.html _site/404.html _site/intro/index.html _site/night-hikes/index.html \
  _site/movie-nights/index.html _site/study/index.html _site/study/prep/index.html \
  _site/study/1/index.html _site/study/2026-11-12/index.html _site/s/index.html \
  _site/s/prep/index.html _site/s/1/index.html _site/bidding/index.html _site/bidding/sayc/index.html
prettier --check "assets/**/*.{css,js}" "scripts/**/*.mjs" "scripts/**/*.json" "scripts/**/*.md" "package.json" "*.md" "_config.yml"
```

If you changed the night-hike generator or its config, run its checks first; they are in
[NIGHT.md](NIGHT.md).

`tidy` may report HTML5-related warnings; treat actual errors as failures and review warnings.
`prettier` is configured in `.prettierrc` and ignores the Liquid-heavy pages, layouts, and includes
listed in `.prettierignore`; `tidy` covers the generated HTML. The generated
`assets/data/night-hikes.json` is deliberately not on the prettier list because it is
machine-written and large.

## What is real and what is invented

The site deliberately mixes three kinds of content. Match the writing to the kind:

- **Study material** — the study hall (`/study/`), prep (`/study/prep/`), the session notes
  (`/study/N/` and `/study/YYYY-MM-DD/`), and the bidding pages (`/bidding/`, `/bidding/sayc/`).
  This part is real: the sessions happen, the notes describe what was actually covered, and SAYC is
  a real system. Keep it factually correct, because a beginner will trust it, while keeping the
  playful voice and the jokes. A joke must never change a rule, a number, or a fact. Call the real
  gatherings **sessions** on these pages.
- **The fictional club** — `index.html` and the club fiction around it. The Cobb Bridge Club is a
  character, not a factual record of a real organization: the meeting time is a guarded secret, the
  regulars are invented, and the news is gossip. This copy can be as loose and silly as it likes,
  and it should not try to teach real bridge; the "Learn Bridge in Four Easy Bids" panel is a joke,
  and a small note points to the study hall for the real thing. The word **meeting** fits the
  fiction better here; keep the homepage light.
- **The night-hike almanac** — `/night-hikes/`. Unrelated to bridge and included purely for fun, but
  the data on it is real: the almanac, sky panels, weather, and air quality are computed from actual
  sources. Joke in the prose, never in the numbers. Details are in [NIGHT.md](NIGHT.md).

When a page crosses zones — a homepage joke that links into the study hall, or a session note that
mentions the club — keep the fiction in the club's voice and let the study page carry the accurate
detail. When in doubt about a number or a rule, the study pages win.

## Content and style rules

- Keep the voice playful, warm, and a little corny. Avoid mean-spirited jokes and real personal
  information.
- The club is a toy. Do not invent real contact details, street addresses, or claims that could
  mislead.
- All images must be original files committed to the repo. Do not hotlink images or add copyrighted
  artwork.
- Google Analytics 4 is loaded directly with gtag.js (measurement ID `google_analytics` in
  `_config.yml`, currently `G-Q5JZ38H0KW`) on every page through `_layouts/default.html` and
  `_layouts/redirect.html`. There is no Tag Manager container; events go straight to GA4. Aside from
  that, there are no other analytics, trackers, external fonts, CDNs, or third-party embeds
  (exceptions: the `/study/prep/` videos, the movie-night trailer player, which only loads after a
  click, the night-hike page's live weather/air fetches described in [NIGHT.md](NIGHT.md), and the
  SAYC page's links to the ACBL booklets, which are ordinary outward links rather than embeds). New
  trackers or embeds need explicit approval from the human/operator before they are added.
- GA4 events go through `window.clubTrack` and `window.clubTrackFailure` from
  `assets/js/analytics.js`, which the layout loads before the page scripts. Both are no-ops when
  gtag is missing, so analytics can never break a feature. [ANALYTICS.md](ANALYTICS.md) is the
  catalog of every event — when it fires, its parameters, the `action_failed` failure reasons, and
  the privacy rules. When you add or change an event, update that page and the feature section that
  describes the action.
- Keep the site accessible: meaningful `alt` text, semantic headings, visible focus styles,
  reduced-motion support, and readable contrast.
- Write in American English, including in code comments and generated copy: _organize_, _color_,
  _center_, _favorite_, _memorize_, _analyze_, and "card deck" rather than "card pack".
- Keep Markdown lines at 100 characters or fewer. Lines containing HTML tags may run longer when
  breaking the tag would hurt readability.
- Preserve the retro aesthetic, but do not sacrifice readability on mobile.

## Git

- **Do not commit unless explicitly asked.** **Do not push unless explicitly asked.**
- Follow the **50/72 rule** for commit messages: a subject line of at most 50 characters, a blank
  line, then body lines of at most 72 characters.
