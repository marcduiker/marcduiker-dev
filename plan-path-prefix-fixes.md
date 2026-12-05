# Plan: fix path-prefix handling (Codeberg Pages) without double-prefixing URLs

## Goal

Make the site work both at the domain root (GitHub Pages / custom domain, no prefix) and
under a path prefix (Codeberg Pages, `ELEVENTY_PATH_PREFIX=<repo-name>`), with every URL
prefixed exactly once, and with fonts/icons loading in both modes.

## Root cause (verified by test builds)

Two mechanisms interact:

1. **Eleventy's html-base URL transform is active in this repo.** `@11ty/eleventy-plugin-rss`
   (registered in `src/_config/plugins.js`) internally enables `@11ty/eleventy/html-base-plugin`
   (`node_modules/@11ty/eleventy-plugin-rss/src/rssPlugin.js:15-16`). When `pathPrefix` is set,
   that plugin rewrites **every root-relative URL attribute in the final HTML output**, prepending
   the prefix. Verified by instrumenting `htmlTransformer.addUrlTransform`: e.g.
   `/feed.xml -> /marcduiker-dev/feed.xml`.

2. **The Nunjucks `url` filter also prepends the prefix** (`pathPrefix` from
   `eleventy.config.js:125`). In Eleventy v3.1.6 `page.url` / collection `item.url` do **not**
   include the prefix (verified with a probe page: `page.url` renders as `/zz-debug/`).

So any template that applies `| url` gets prefixed twice: once by the filter, once by the
post-render transform. Verified: with the current uncommitted changes, a prefixed build emits
`<base href="/marcduiker-dev/marcduiker-dev/">` and 23 double-prefixed hrefs on the homepage.
At HEAD the same elements are correctly single-prefixed, because plain root-relative URLs are
handled by the transform alone.

CSS is separate: the html-base transform does not rewrite `url()` inside inlined `<style>`
blocks (verified), and in production the CSS is inlined (`src/_includes/head/css-inline.njk`
uses `{% getBundle %}`), so relative `url('../fonts/...')` resolves against the page `<base>`
and 404s (`/fonts/...` does not exist; fonts live at `/assets/fonts/`).

## Phase 1 — revert the uncommitted `| url` template changes

The working tree has 10 `.njk` files modified only by `| url` additions. Restore them to HEAD:

```bash
git restore src/_includes/head/preloads.njk \
  src/_includes/partials/footer.njk \
  src/_includes/partials/header.njk \
  src/_includes/partials/main-nav.njk \
  src/_includes/partials/post-tags.njk \
  src/_layouts/base.njk \
  src/_layouts/post.njk \
  src/common/tagList.njk \
  src/common/tags.njk \
  src/pages/index.njk
```

After this, root and prefixed builds behave as at HEAD: nav, preloads, tags, footer links are
correctly prefixed by the html-base transform alone. (`| url` is a no-op at the root, so the
root deployment is unchanged either way.)

## Phase 2 — fix the double-prefixed URLs that exist at HEAD

At HEAD, a prefixed build still double-prefixes these (all use `| url` on top of the transform):

| Location | Current code | Fix |
|---|---|---|
| `src/_includes/partials/card-blog.njk:3` | `{{ item.url \| url }}` | `{{ item.url }}` — transform prefixes it |
| `src/_includes/partials/card-tag.njk:3` | `{{ item.url \| url }}` | `{{ item.url }}` |
| `src/_includes/head/meta-info.njk:91-94` | `{{ '/favicon.ico' \| url }}` etc. (favicon, svg, apple-touch-icon, manifest) | drop `\| url` → `{{ '/favicon.ico' }}` etc. |
| `src/_layouts/post.njk:46` | `{{ page.url \| url \| absoluteUrl(meta.baseUrl) }}` | `{{ page.url \| absoluteUrl(meta.baseUrl) }}` — `meta.baseUrl` already contains the prefix (`src/_data/meta.js`), so `\| url` double-prefixes the absolute URL |
| `src/_layouts/post.njk:54` | `{{ meta.author.avatar \| url \| absoluteUrl(meta.baseUrl) }}` | same: drop `\| url` |

Leave `src/_includes/partials/edit-on.njk:6,8` alone: it applies `| url` to `pkg.repository.url`,
a full `https://...` URL which the `url` filter returns unchanged — harmless no-op.

Expected result under `ELEVENTY_PATH_PREFIX=marcduiker-dev`: no `marcduiker-dev/marcduiker-dev`
anywhere in the HTML output; card links render as `/marcduiker-dev/articles/<post>/`.

## Phase 3 — CSS: revert relative `../` paths, make `url()` prefix-aware at build time

1. Revert the two CSS files to HEAD (absolute `/assets/...` URLs):

   ```bash
   git restore src/assets/css/global/base/fonts.css \
     src/assets/css/global/blocks/external-link.css
   ```

2. Add a small custom PostCSS plugin in `src/_config/events/build-css.js` that rewrites
   root-relative `url(/assets/...)` to `url(<pathPrefix>/assets/...)`, reading
   `process.env.ELEVENTY_PATH_PREFIX` (available because `buildAllCss` runs inside the
   Eleventy process on `eleventy.before`):

   ```js
   const prefix = (process.env.ELEVENTY_PATH_PREFIX || '').replace(/^\/|\/$/g, '');
   const prefixCssUrls = () => ({
     postcssPlugin: 'prefix-css-urls',
     Declaration(decl) {
       decl.value = decl.value.replace(/url\((['"]?)\/(assets\/[^)'"]+)\1\)/g,
         (m, q, p) => `url(${q}/${prefix ? prefix + '/' : ''}${p}${q})`);
     },
   });
   prefixCssUrls.postcss = true;
   // add `prefixCssUrls()` to the postcss([...]) pipeline in buildCss(), after postcssImport
   ```

   Place it **after `postcssImport`** so it sees the final inlined `url()` values, and apply it
   to all three build targets (global, local, components). Since the rewritten URLs are
   absolute paths, they resolve correctly both when inlined into `<style>` in production and
   when served as real files in `serve` mode (`/bundle/*.css`), and the html-base transform does
   not touch them. At the root (`ELEVENTY_PATH_PREFIX` unset) the rewrite is a no-op.

   Only `fonts.css` and `external-link.css` use root-relative `url()` in `src/assets/css`
   (verified by grep); also check `node_modules/lite-youtube-embed/src/lite-yt-embed.css`
   (passthrough-copied, not processed by this pipeline — leave it unless it has root-relative urls).

## Phase 4 — verification

For each of `ELEVENTY_PATH_PREFIX=` (empty) and `ELEVENTY_PATH_PREFIX=marcduiker-dev`:

```bash
ELEVENTY_ENV=production ELEVENTY_PATH_PREFIX=marcduiker-dev npx eleventy --output /tmp/out-prefixed
ELEVENTY_ENV=production npx eleventy --output /tmp/out-root
```

Assert on both outputs:

- `grep -r 'marcduiker-dev/marcduiker-dev' /tmp/out-prefixed` → no matches (double-prefix gone).
- Prefixed build: `<base href="/marcduiker-dev/…">` exactly once-prefixed; nav/logo/card/favicon
  hrefs are `/marcduiker-dev/...` (single).
- Root build: hrefs remain `/...`; base is `/`.
- Inlined CSS in both builds: `url(/assets/fonts/roboto-regular.woff2)` at root and
  `url(/marcduiker-dev/assets/fonts/roboto-regular.woff2)` prefixed — never `../fonts/`.
- The font file exists in the output dir and the URL in the CSS matches its location
  (`ls <out>/assets/fonts/`, `<out>/marcduiker-dev` is *not* a directory — the prefix is
  server-side only).
- Feeds/sitemap still correct: `meta.baseUrl + page.url` patterns unchanged (`feed-atom.njk`,
  `feed-json.njk`, `sitemap.njk` already handle the prefix via `meta.baseUrl` from commit 62bdd5c).
- Serve mode spot-check (`npm run dev:11ty` with the env var) to confirm the linked bundle CSS
  also resolves fonts.

## Implementation notes (2026-11-01)

- Phase 2 deviation: `src/_layouts/post.njk:46,54` were **kept at HEAD** (`| url` retained).
  The plan assumed `absoluteUrl(meta.baseUrl)` joins the base path, but the RSS plugin's
  `absoluteUrl` is standard `new URL(path, base)` resolution — an absolute path discards the
  base path. So `page.url | url | absoluteUrl(meta.baseUrl)` is correct in both modes (verified:
  prefixed build emits `https://marcduiker.dev/marcduiker-dev/articles/<post>/`); removing
  `| url` regressed the prefixed u-url to the unprefixed URL. `post.njk` is untouched.
- Verified after implementation: 0 occurrences of `<prefix>/<prefix>` in the whole prefixed
  build; base/nav/cards/favicons/preloads/tags single-prefixed; inlined CSS uses
  `url(/<prefix>/assets/...)` (root build: `url(/assets/...)`); sitemap `<loc>` values prefixed
  via `meta.baseUrl`; serve-mode built CSS (`src/_includes/css/global.css`, gitignored) also
  carries the prefixed URLs.
- Known remaining issue, pre-existing at HEAD and out of scope: feed entry `<id>`/`<link>` in
  `feed.xml`/`feed.json` are absolute URLs without the path prefix under
  `ELEVENTY_PATH_PREFIX` (`feed-atom.njk:19` / `feed-json.njk:21` use
  `post.url | absoluteUrl(meta.baseUrl)` without `| url`). Same behavior before and after
  this change.

## Out of scope (separate commit)

- `src/assets/og-images/using-codeberg-pages-with-forgejo-actions-preview.jpeg` (untracked) and
  the draft post `src/posts/2026/2026-07-26-using-codeberg-pages.md` — commit together, unrelated
  to this fix.

## Rollback

All changes are small and file-scoped: Phases 1–2 are `git restore` + 6 line edits;
Phase 3 is one new function in `build-css.js`. If anything regresses, `git restore` the touched
files and the site returns to current HEAD behavior.
