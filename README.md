# Fretling — user guide and support site

The public site for **Fretling**, a guitar workstation for Mac and iPad: scales, chords,
triads, chord identification, and practice tools on an interactive fretboard.

This folder is the source for the published site. It carries all three of the App Store
listing's URLs: the **Marketing URL** is the site root (`index.html`, the product page), the
**Support URL** is `guide.html` (the user guide's home), and the **Privacy Policy URL** is
`privacy.html`.

## Pages

| File | Page |
|------|------|
| `index.html` | Home — the product page. The App Store **Marketing URL** |
| `guide.html` | The user guide's home — what Fretling does, screen anatomy, quick start, keyboard shortcuts, requirements. The App Store **Support URL** |
| `learning-modes.html` | Scales, Chords, Triads, and identifying a chord |
| `fretboard.html` | Markers, chip bars, timeline, overlays, chord shapes, fret range, tap-to-play |
| `gestures.html` | Every gesture with no button of its own: folding and moving a panel, resetting a slider, sliding the fret window, holding a note, the drum sequencer |
| `practice-tools.html` | Tuner, metronome, drum sequencer, amp, looper, mixer, Live Detect |
| `settings.html` | Every option in the settings sidebar |
| `free-and-pro.html` | What is free for good, and what the one-time Pro unlock adds |
| `privacy.html` | Privacy policy |
| `es/*.html` | The same nine pages in Latin American Spanish — see below |
| `sitemap.xml`, `robots.txt` | Sixteen URLs with `hreflang` alternates, and a crawl-everything robots file |

`css/styles.css` is the whole visual system, written from the app's own design tokens —
the interval wheel, the header accents, the warm canvas and elevated islands, the chip
grammar of the bars that bracket the neck. No framework, no CDN, no webfont. `js/site.js`
is the only script: it runs the appearance control, the marker display bar on the home
page, and the fretboard it draws. There is no build step — the pages are plain HTML and
open directly in a browser.

The home page's interactive neck is pre-rendered into `index.html` so it is correct with
scripting turned off. If you change the renderer in `js/site.js`, regenerate it (the command
requires `site.js` in node, which is why the file guards its one `document` read at module
scope):

```sh
node -e 'const f=require("./docs/website/js/site.js"),s=require("fs");
  const h=s.readFileSync("docs/website/index.html","utf8");
  s.writeFileSync("docs/website/index.html", h.replace(/<div class="fretboard" data-fretboard>[\s\S]*?<\/div>/, `<div class="fretboard" data-fretboard>${f.renderFretboard({})}</div>`));'
```

To preview the site locally, serve this folder and open it — the pages use relative paths,
so `file://` works too, minus the pre-render check:

```sh
python3 -m http.server 8765 --directory docs/website
```

`markdown/` holds a plain-Markdown mirror of the same content, for reading in an editor or
on GitHub.

## The Spanish mirror

Every page has a Spanish twin under `es/`, reached from the **Español** switch in the header
(and back through **English** on the Spanish side). The Spanish pages are **generated, never
edited by hand**: `scripts/site/build-es-pages.py` in the app repo rewrites the English pages
through the translation table `i18n/es-419.json`, keeps every id and anchor identical, and
refuses to build while any English string has no Spanish — so the two trees cannot drift.
Each page declares its twin with `hreflang` alternates. One Latin American Spanish serves
every Spanish-speaking region, the same way the app's own catalog does.

The Spanish pages carry their own screenshots, captured from the app running in Spanish
(`scripts/site/capture-guide.sh --language es-419`, written under `screenshots/es-419/`),
so a panel's labels in the picture match the words beside it.

## The favicon

The site's mark is the app's **Fret Monogram** icon — one of the fourteen in the app's icon
picker, not a separate drawing. It is not the shipping `AppIcon`: that one is a magnifier
over a fretboard, and below roughly 64px it collapses into a beige smudge, so a browser tab
would show nothing recognizable. The monogram is a few large shapes and still reads as F,
bar and marker at 16px.

`favicon.ico` (16/32/48), `favicon-16.png`, `favicon-32.png` and `apple-touch-icon.png`
(180px, from the full-bleed iOS art so iOS can apply its own corner mask) are all generated.
Never edit them by hand — rebuild them from the icon set:

```sh
./scripts/make-favicon.sh                  # or pass another AppIcon* set name
```

## Screenshots

The guide ships 33 screenshots (numbered to 34; 13 was retired and 35 was never taken), each in a light and a dark version, as WebP in
`screenshots/`, plus the same set captured in Spanish under `screenshots/es-419/` for the
Spanish pages. They are **generated, never taken by hand**:

```sh
./build.sh debug
scripts/site/capture-guide.sh
```

The script stages the app through launch arguments, captures both themes, crops
to the region each section describes, converts to sRGB and encodes. Raw captures
land in `screenshots/raw/` and are gitignored — regenerate rather than keep them.
[`screenshots/CAPTURE.md`](screenshots/CAPTURE.md) documents the shot list, the
flags, the crop-rect workflow, and the `<figure class="shot">` markup.

The pages carry both versions and swap them in CSS, so screenshots follow the
reader's theme. The Markdown mirrors in `markdown/` are deliberately **text-only**:
Markdown has no theme mechanism, so a light-only image would render wrong for
readers on a dark GitHub.

## Publishing

`scripts/publish-site.sh` in the app repo copies the public subset of this folder into the
public site repo and pushes it. Only the files listed above are published — the App Store
prep notes, plans, specs, design-review captures and backlog that live beside it under
`docs/` in the app repo stay private.

It refuses to publish on a broken link. Two checks run against the staged copy: every
`src`/`href` (and every Markdown link target) must be a file in the public subset, and
every `#anchor` must resolve — `scripts/site/check-anchors.py`, which understands both
the explicit ids the HTML pages use and the heading slugs the Markdown mirrors rely on.
Run `./scripts/publish-site.sh --dry-run` to exercise both without publishing.

## Keeping it accurate

In the app repo, run `/check-site` before a release, or after landing anything that adds or
renames a mode, a setting, a practice tool, or a platform requirement. It runs three
mechanical checks (`scripts/site/check-freshness.py`, `check-anchors.py`,
`check-spelling.py`) and then reads the prose for drift they cannot see. It reports; it
never edits. `docs/website/MAINTENANCE.md` there is the runbook: what to re-capture when,
and why the screenshot pipeline is built the way it is. Neither is published with the site.

The guide describes the shipping build. When a feature lands, changes shape, or moves
between surfaces, update the page that covers it in the same change — a guide that describes
last quarter's app is worse than no guide, because it is believed.
