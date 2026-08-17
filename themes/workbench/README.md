# Workbench

An AmigaOS Workbench homage for restoration logs.

All chrome is CSS — bevels, hatched title bars, Intuition window gadgets, drawer
icons, blocky progress bars and system requesters. There are no bitmap assets, no
webfonts and no AmigaOS assets of any kind in this theme, so it carries no
licensing baggage and nothing extra to download.

The bevel and gadget rules come from the [Amiga User Interface Style Guide]
(https://archive.org/details/amiga-user-interface-style-guide) (Commodore-Amiga
Inc., 1991), which specifies that light comes from the upper left with shadows cast
to the lower right — raised surfaces take light edges top and left, recessed ones
reverse it — and documents the close, zoom, depth and sizing gadget set.

The palette is **not** sourced. That style guide specifies no standard Workbench
palette (the only one it prints is a grey-scale A2024 sample whose values are
luminances, not colours), so the colours here are *flavoured* like Kickstart 2.04 /
Workbench 2.x rather than the blue-and-orange of Workbench 1.3, and are not
pixel-exact. Everything is a CSS custom property at the top of
`assets/css/workbench.css`, so it is easy to retune if a better source turns up.

Requires **Hugo 0.158 or newer**. It uses the current template layout
(`layouts/baseof.html`, `layouts/_partials/`, `layouts/_shortcodes/`, 0.146+),
`hugo.Data` (0.156+) and `.Language.Locale` (0.158+).

## Site configuration

```toml
theme = "workbench"

[params]
  author = "..."
  description = "..."   # fallback meta description
  chipRam = "1,024K"    # decorative, shown in the screen bar
  fastRam = "0K"        # decorative, shown in the screen bar
```

The screen-bar navigation is built from `menus.main`.

## Content contract

The theme separates narrative from data on purpose: prose lives in `content/`,
anything measured or tested lives in `data/`, and the templates join the two.

### Machines

`content/machines/<slug>/index.md`

```yaml
title: "Amiga 500+"
dataKey: "amiga-500-plus"   # -> data/machines/amiga-500-plus/
```

`data/machines/<dataKey>/` may contain any of the following. Files that are absent
or empty are simply not rendered, so a machine can start as nothing but
`machine.yaml`.

| File | Top-level key | Row fields |
| --- | --- | --- |
| `machine.yaml` | *(flat)* | `model` `revision` `serial` `kickstart` `acquired` `condition` `status` `progress` |
| `faults.yaml` | `faults` | `symptom` `status` `notes` `hypotheses[].theory` `hypotheses[].tests[].{test,result,verdict}` `resolution` |
| `measurements.yaml` | `readings` | `point` `expected` `measured` `verdict` `date` `notes` |
| `nets.yaml` | `nets` | `net` `from` `to` `continuity` `action` `source` `verified` |
| `repairs.yaml` | `repairs` | `date` `description` `outcome` `notes` |
| `parts.yaml` | `parts` | `ref` `part` `status` `source` `notes` |

### Log entries

`content/log/<date>-<slug>.md`

```yaml
machine: "amiga-500-plus"   # must match a machine's dataKey
outcome: "low"              # verdict vocabulary, below
tags: ["battery damage"]
```

Machine pages and log entries cross-link automatically from these two fields.

### Resources

A page with `layout: resources` renders every file in `data/resources/`:

```yaml
title: "Tools"
order: 10
blurb: "..."
items:
  - name: "AmigaPCB"
    url: "https://www.amigapcb.org/"
    description: "..."
    tags: ["reference"]
    verified: true    # false renders a visible "?" against the name
```

One file per category. Adding a file adds a category; `order` controls position.

## JSON output

Machine pages publish their record as JSON alongside the HTML, so the restoration
data is consumable by something other than this site — an export path if it ever
moves into an application, and a concrete schema for anyone who wants to keep
their own logs the same way. Advertised via `<link rel="alternate">` on the page.

| URL | Contents |
| --- | --- |
| `/machines/index.json` | `schemaVersion` `count` `machines[]` — id, model, revision, status, progress, and a link to each full record |
| `/machines/<slug>/index.json` | `schemaVersion` `id` `title` `url` `updated` `machine` `faults` `measurements` `nets` `repairs` `parts` `log` |

Opt in per page rather than site-wide, so nothing else grows a JSON twin:

```yaml
outputs: ["html", "json"]
```

Both templates build a map and hand it to `jsonify`, rather than assembling JSON
by hand where escaping can go wrong.

## Verdict vocabulary

Shared across measurements, tests, nets, repairs and log outcomes. Defined in
`layouts/_partials/verdict-class.html`.

| Verdict | Renders |
| --- | --- |
| `ok` `pass` `good` `in spec` `continuity` `closed` | green |
| `low` `high` `warn` `marginal` `suspect` `out of spec` | amber |
| `bad` `fail` `dead` `open` `short` `no continuity` | red |
| anything else, or empty | grey, as `pending` |

Unrecognised values render grey rather than green, deliberately: a typo in the
data must not be able to look like a passing test.

Two partials consume this vocabulary:

- `verdict-class.html` returns a colour class, for verdicts inside dense data
  tables where badges would be visual noise.
- `verdict-badge.html` returns a full badge, matching the status badges on
  listings. Used for log `outcome` everywhere it appears. It derives its colour
  from `verdict-class.html` rather than re-listing the vocabulary, so there is one
  place where "low means amber" is decided.

Machine and fault `status` uses a separate small vocabulary in
`_partials/status-badge.html`: `alive`/`working`/`restored`/`fixed`/`resolved`,
`dead`/`broken`/`unresolved`, `in progress`/`diagnosing`/`cleaning`/`investigating`.

## Photographs

Log entries are **page bundles**, and their photos live in the bundle:

```
content/log/2026-08-17-out-of-the-cupboard/
├── index.md
├── board-overview.jpg
└── corrosion-closeup.jpg
```

Referenced by filename from within that entry:

```
{{< photo src="board-overview.jpg" alt="..." caption="..." >}}
```

Machine pages show a small curated set via `photos` in front matter, referencing
images **in place** rather than copying them:

```yaml
photos:
  - page: "/log/2026-08-17-out-of-the-cupboard"   # omit for this machine's bundle
    src: "board-overview.jpg"
    alt: "..."
    caption: "..."
```

Both routes go through `_partials/photo-figure.html`, which emits WebP derivatives
at 600/1000/1600px with a `srcset` — but only at widths the original can actually
supply, so a small photo is never upscaled into a blurry fake. A missing file
fails the build with the filename and line number rather than rendering a broken
image.

## Shortcodes

```
{{< photo src="board.jpg" alt="..." caption="..." >}}
{{< window title="DF0:Diagnostics" >}} markdown {{< /window >}}
{{< requester title="Software Failure" button="Continue" >}} markdown {{< /requester >}}
{{< measurement point="5V rail" expected="5V" measured="4.72V" verdict="low" >}}
```

## Building a window in a template

Hugo partials cannot wrap inner content, so windows are assembled from three
pieces:

```go-html-template
<section class="wb-window">
  {{ partial "window-titlebar.html" "Restoration Log" }}
  <div class="wb-window-body">...</div>
  {{ partial "window-sizing.html" }}
</section>
```
