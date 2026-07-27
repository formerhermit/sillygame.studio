# sillygame.studio

Landing page for the studio. Plain HTML and CSS — no build step, no dependencies.
GitHub Pages serves the repo root as-is.

```
index.html        the landing page
404.html          custom not-found page
styles.css        all styling for both pages
assets/           favicon
CNAME             tells GitHub Pages this repo owns sillygame.studio
.nojekyll         skip Jekyll processing (faster, avoids surprises with _underscore files)
```

## Local preview

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Any static server works; opening `index.html`
directly via `file://` mostly works too, but the root-relative paths in `404.html`
won't resolve.

## Adding a game to the grid

Copy one `<li class="card ...">` block in `index.html` and change the hue class,
the thumbnail `src`, the `href`, the emoji, and the title/blurb. Drop the
`card--empty` class to make a placeholder card live. The grid reflows on its own.

Hue classes: `card--pink`, `card--peach`, `card--butter`, `card--mint`,
`card--sky`, `card--lilac`.

## Thumbnails

`assets/games/` holds one screenshot per game, each pre-cropped to **1200×750**
(16:10) and palette-quantized to 256 colours — that last step takes a flat-art
screenshot from ~250 KB to ~85 KB with no visible loss.

To add or replace one:

```bash
python3 - <<'PY'
from PIL import Image
im = Image.open('/path/to/screenshot.png').convert('RGB')
im = im.crop((0, 0, 1940, 1212))          # pick a box that is exactly 16:10
im = im.resize((1200, 750), Image.LANCZOS)
im.quantize(colors=256, dither=Image.FLOYDSTEINBERG).save(
    'assets/games/my-game.png', 'PNG', optimize=True)
PY
```

- Crop to 16:10 **yourself**. The slot is `object-fit: cover`, so anything not
  16:10 gets centre-cropped, and centre-cropping a game screenshot usually eats
  the header or the bottom row.
- Keep `alt=""`. The image sits inside a link that already contains the title
  and blurb, so alt text would be announced twice over.
- Skip quantizing if a screenshot has photographic gradients — check for banding
  first, and fall back to JPEG quality 85 if it appears.

## Working on the styling

The palette is six soft rainbow hues. Each one is a pair: a pastel (`--rb-mint`)
for fills, borders and shadows, and a deeper variant (`--rb-mint-ink`) for
anything you have to read. A card commits to one hue — that's what stops a
rainbow palette from turning garish.

Three things are easy to break and annoying to debug:

- **Set a card's hue with the class, never an inline `style`.** Inline styles beat
  every stylesheet rule, so an inline hue silently disables the dark-mode colour
  swap and you get dark text on a dark card.
- **The `.card--*` classes must stay below the `.card` rule in `styles.css`.**
  Same specificity, so source order decides; above it, every card falls back to
  lilac.
- **The `-ink` tones are darker than they strictly look nice.** Each one is tuned
  to clear 4.5:1 against its own tinted pill background. Lightening them is how
  this palette stops being readable.

### The hero

The hero title is white, so the gradient panel behind it has to stay dark
enough to carry white text. Two consequences worth knowing before you edit it:

- **The gradient skips yellow.** It runs rose → violet → indigo → blue → teal →
  green. A yellow dark enough for white text is olive-brown, and it drags its
  neighbouring stops into mud. The full six-hue rainbow still shows up on the
  rule under "The games" and across the cards, where light backgrounds let the
  pastels be themselves. Each hero stop is annotated in `styles.css` with its
  contrast against white.
- **The white highlights and bubbles are deliberately faint.** They sit behind
  the title and lighten it, which spends contrast. At the original alphas the
  tagline measured 4.32:1 — under AA purely because a decorative bubble sat
  behind its text box.

If you want yellow and orange in the hero, the title can't stay white; a dark
title on a pastel gradient is the version of this that works.

Every bit of text on both pages currently clears WCAG AA in light and dark
(worst case 4.2:1 on the large hero title, 4.5:1 on body text). If you change
colours, re-check the small bold text on tinted pills first — that combination
fails before anything else does.

---

## Domain setup

`sillygame.studio` is the apex domain and belongs to **this** repo. Each game
lives in its own repo on its own subdomain. GitHub Pages allows exactly one
custom domain per repo, so one repo per subdomain is the rule.

### 1. Verify the domain (do this first)

GitHub → Settings → Pages → **Add a verified domain** → `sillygame.studio`.
Add the `_github-pages-challenge-<username>` TXT record it gives you.

This stops anyone else from claiming a `*.sillygame.studio` subdomain on their
own repo — which matters most later, if you ever delete or rename a game repo
and leave a DNS record pointing at GitHub.

### 2. DNS records

At the registrar for `sillygame.studio`:

| Type  | Name     | Value                       |
|-------|----------|-----------------------------|
| A     | `@`      | `185.199.108.153`           |
| A     | `@`      | `185.199.109.153`           |
| A     | `@`      | `185.199.110.153`           |
| A     | `@`      | `185.199.111.153`           |
| CNAME | `www`    | `formerhermit.github.io`    |
| CNAME | `horses` | `formerhermit.github.io`    |
| CNAME | `robot`  | `formerhermit.github.io`    |

Optionally add AAAA records on `@` for IPv6:
`2606:50c0:8000::153`, `:8001::153`, `:8002::153`, `:8003::153`.

Two things worth knowing:

- The CNAME target is always `<username>.github.io` — **never** the repo name.
  GitHub routes to the right repo using the `CNAME` file committed inside it.
- Confirm `formerhermit` is actually the GitHub username before relying on the
  table above; it was taken from local git config, which doesn't always match.

### 3. Per-repo Pages settings

For this repo: Settings → Pages → Custom domain → `sillygame.studio` → Save,
then tick **Enforce HTTPS** once the certificate provisions (usually a few
minutes, occasionally up to 24 hours).

For each game repo, same thing with its own subdomain, e.g. `horses.sillygame.studio`.

### 4. Don't let deploys eat the CNAME file

Setting a custom domain in the UI commits a `CNAME` file to the repo. If a game
deploys through an Action that force-pushes to `gh-pages`, that file gets wiped
and the domain breaks silently — the site starts 404ing on the custom domain
with no error anywhere obvious.

Either commit `CNAME` into whatever directory gets published, or deploy with
`actions/upload-pages-artifact` + `actions/deploy-pages`, which preserves the
Pages configuration.

### Limits

Public repos get Pages for free; private repos need GitHub Pro. Soft limits are
1 GB per site, 100 GB/month bandwidth, and 10 builds/hour — fine unless a game
ships very large assets.
