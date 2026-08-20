# Bodge Wire

Restoration logs for dead computers. A Hugo site with a hand-written AmigaOS
Workbench theme.

Built and deployed by GitHub Actions on push to `main`, same as the other Hugo
sites in this workspace.

## Running locally

```bash
hugo server -D
```

Requires Hugo 0.158 or newer. Built and verified against 0.165.

CI installs `latest`, so keep the local binary on latest too (`brew upgrade hugo`)
— that way a breaking Hugo release surfaces in `hugo server` rather than in a red
deploy.

## Structure

```
themes/workbench/            The theme. See its own README for the full contract.
content/machines/<slug>/     One page per machine (narrative).
content/log/                 Restoration diary entries.
data/machines/<slug>/        The structured record for each machine.
data/resources/              One YAML file per resource category.
archetypes/                  Front matter templates for `hugo new`.
```

The theme is in `themes/` in this repo rather than as a submodule, since it was
written for this site. It is self-contained, so if it ever becomes worth
publishing it can move to its own repo and come back as a submodule without any
other changes here.

## Content model

The important decision here: **the narrative and the data are separate.**

Prose goes in `content/`. Anything measured, tested, replaced or looked up goes in
`data/machines/<slug>/` as YAML, and is rendered into tables by the machine
template. That means the restoration record is queryable and exportable from day
one, without having to build anything, and if the schema turns out to be wrong you
find out for free rather than after writing an application around it.

### Adding a machine

1. Create `content/machines/<slug>/index.md` with `dataKey: "<slug>"`.
2. Create `data/machines/<slug>/` containing `machine.yaml` and whichever of
   `faults.yaml`, `measurements.yaml`, `nets.yaml`, `repairs.yaml` and
   `parts.yaml` apply. Empty sections are simply not rendered.

### Adding a log entry

```bash
hugo new content log/2026-08-20-cleaning-the-board --kind log
```

That creates a page bundle (a directory with `index.md`), because log entries hold
photos. Set `machine:` to the machine's `dataKey`, and `outcome:` to how it went.

### Adding photos

Photos live in the bundle of the log entry that describes when they were taken.
Every other page that shows them — machine pages, chip reference pages — references
them in place. **An image has exactly one home and is never copied.**

Requires `exiftool` and ImageMagick (`brew install exiftool imagemagick`).

#### The workflow

**1. Name them properly, before copying anything.** The filename becomes both the
`src` reference and part of the public URL, so renaming later breaks links.
kebab-case, descriptive, and *check the spelling* — including chip names, which are
easy to get wrong (it is `gary`, not `garry`). Pick one extension and stick to it.

```
corrosion-under-battery.jpeg     good
full-motherboard.jpeg            good
IMG_4471.JPG                     useless in six months
```

**2. Copy them into the log entry's bundle**, keeping your originals somewhere
outside the repo — step 4 overwrites in place.

```bash
cd content/log/2026-08-17-out-of-the-cupboard
cp ~/somewhere/*.jpeg .
```

**3. Strip the GPS data.**

```bash
exiftool -gps:all= -overwrite_original *.jpeg
exiftool -gps:all -s *.jpeg          # verify: should report nothing
```

**4. Bake in the rotation and downscale.**

```bash
mogrify -auto-orient -resize '2500x2500>' -quality 88 *.jpeg
```

**5. Reference them.** In the log entry itself:

```
{{< photo src="corrosion-under-battery.jpeg" alt="..." caption="..." >}}
```

On a machine or reference page, via `photos` in front matter — pointing at the log
bundle, never a copy:

```yaml
photos:
  - page: "/log/2026-08-17-out-of-the-cupboard"
    src: "under-gary.jpeg"
    alt: "..."
    caption: "..."
```

**6. Build.** A filename that does not match anything in the bundle fails the build
with the filename and line number, so a typo cannot ship as a missing image.

#### Why each step

**GPS** — phone photos are geotagged by default. Hugo's derivatives drop EXIF, but
if the repo is public the *originals* are downloadable from it regardless of what
the page serves, which publishes wherever you did the work.

**`-auto-orient`** — phones record orientation in an EXIF tag rather than in the
pixels. Once that tag is stripped, a portrait shot renders sideways. Baking the
rotation in before Hugo sees the file avoids the problem entirely.

**`'2500x2500>'`** — the `>` means shrink only, never enlarge, so already-small
images pass through untouched. 2500px is comfortably more than the largest
derivative needs. Git does not delta-compress JPEGs, so anything committed here
stays in history forever; keep the true originals in your own backup instead.

**Derivatives** — Hugo generates WebP at 600/1000/1600px with a `srcset`, and only
at widths the original can supply, so a small image is never upscaled. Detail-heavy
board macros land around 450–600KB at 1600px; phones only ever fetch the 600px
variants. Quality is `q82`, set in `themes/workbench/layouts/_partials/photo-figure.html`.

#### Other people's images

Don't. Pinout diagrams, annotated boards and schematics from wikis and forums are
their work, and republishing them removes the reason to visit the site that
compiled them. Link out, credit them, and mention it if they take donations — see
the note on the Reference index. If you want an annotated board diagram, annotate
your own photograph.

### Adding a resource

Append to the relevant file in `data/resources/`, or add a new file to create a
new category — the template picks it up automatically, ordered by each file's
`order` field. Entries with `verified: false` render a `?` next to the name, so an
unchecked URL is visible on the page rather than silently trusted.

## Status vocabulary

One shared set of verdicts across measurements, tests, nets, repairs and log
outcomes, mapped to colours in
`themes/workbench/layouts/_partials/verdict-class.html`:

| Verdict | Renders |
| --- | --- |
| `ok` `pass` `good` `in spec` `continuity` `closed` | green |
| `low` `high` `warn` `marginal` `suspect` `out of spec` | amber |
| `bad` `fail` `dead` `open` `short` `no continuity` | red |
| anything else, or empty | grey, as `pending` |

Unrecognised values deliberately render grey rather than green: nothing on this
site should be able to look like a pass by accident.

## Shortcodes

```
{{< window title="DF0:Diagnostics" >}} ... {{< /window >}}
{{< requester title="Software Failure" >}} ... {{< /requester >}}
{{< measurement point="5V rail" expected="5V" measured="4.72V" verdict="low" >}}
```

## Machine-readable output

Machine records are published as JSON at `/machines/index.json` and
`/machines/<slug>/index.json` — see the theme README for the shape. This is the
part of the site worth consuming programmatically, and doubles as the export path
if the restoration record ever outgrows a static site.

## Later, deliberately not now

**`llms.txt` / `llms-full.txt`.** Hugo can generate both via a custom output
format on the home page plus a plain-text template using `.RawContent` (so the
output is real Markdown, not stripped HTML) — roughly 30 lines, and much less work
than the Node generator in `wiremock-inc/public-api-docs`, since Hugo already has
the content graph that script has to rebuild.

Not added yet because there is nothing to index: the value of these files is a
curated map of a substantial body of documentation, and this site currently has one
log entry. Worth revisiting at twenty or so. Note also that as of writing,
publishing-side adoption is common but consuming-side adoption is unproven — no
major crawler has committed to fetching `/llms.txt`, and Google has said it does
not use it. Check the current state before assuming benefit.

## Deployment

`bodgewire.dev`, built by `.github/workflows/gh-pages.yml` on every push to `main`
and published to the `gh-pages` branch by `peaceiris/actions-gh-pages`.

The custom domain lives in `static/CNAME`, not in the Pages settings. It has to:
the deploy action replaces the whole contents of `gh-pages` on every run, so a
`CNAME` written there by the GitHub UI would survive exactly until the next push
and the domain would silently unset itself. Keeping it in `static/` means Hugo
copies it into `public/` on every build. The same is true of the other three sites
in this workspace.

DNS at the registrar, for the apex:

    A     @   185.199.108.153
    A     @   185.199.109.153
    A     @   185.199.110.153
    A     @   185.199.111.153
    AAAA  @   2606:50c0:8000::153
    AAAA  @   2606:50c0:8001::153
    AAAA  @   2606:50c0:8002::153
    AAAA  @   2606:50c0:8003::153
    CNAME www leeturner.github.io.

`.dev` is on the HSTS preload list, which browsers ship with. There is no HTTP
fallback for this domain — until GitHub has issued the certificate, the site does
not load at all rather than loading insecurely. That is a few minutes to a few
hours after DNS resolves, and *Enforce HTTPS* in Settings → Pages has to be ticked
once it becomes available.

Settings → Actions → General → Workflow permissions must be *Read and write* for
the deploy step to push to `gh-pages`.

## Still to do

- [ ] Rewrite the seeded first log entry and About page in your own words.
- [ ] Check `measurements.yaml` — the PSU rail figures are assumptions, not readings.
- [ ] Fill in the Gary reference page's open *Failure modes* section and drop
      `stub: true` once it stands on its own.
