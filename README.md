# 한민족 조선민족, han-minjok.org

A single-page static site. Two names for one people: 남에서는 한민족, 북에서는 조선민족.

No build step and no framework. One HTML file carries all markup, CSS and inline
SVG artwork; the only other runtime requests are the subset font, the icons and
the analytics tag.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole site: markup, CSS, inline SVG ridgeline and glyph diagrams |
| `404.html` | Matching not-found page. Vercel serves it for unmatched paths with no config |
| `hm-serif-2.woff2` | Noto Serif KR SemiBold, subset to the glyphs used in serif elements |
| `og.png` | 1200×630 link-preview card |
| `favicon.svg` | The 천지인 mark, with a dark-scheme swap |
| `favicon.ico`, `apple-touch-icon.png` | Legacy and iOS home-screen icons |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | PWA icons named by `site.webmanifest` |
| `site.webmanifest` | Install metadata |
| `robots.txt` | Crawl permissions. Names the major AI crawlers explicitly |
| `sitemap.xml` | The one canonical URL |
| `llms.txt` | Summary, verifiable claim list, citation formats and licence, for AI agents |
| `LICENSE` | CC BY 4.0 content, MIT code, SIL OFL font |
| `<32 hex>.txt` | IndexNow key file, see below |
| `vercel.json` | Security headers and Cache-Control |
| `.github/social-preview.png` | 1280×640 GitHub repo card, uploaded by hand, see below |
| `.github/social-preview.html` | Generator for that card, so it can be remade |
| `.github/og.html` | Generator for `og.png`: serve the repository and screenshot it at exactly 1200×630 |
| `.vercelignore` | Keeps `.github/` out of the deployment |

## Local preview

```sh
python3 -m http.server 8000
```

Open http://localhost:8000. Use a server rather than opening the file directly:
assets are referenced by absolute root paths (`/hm-serif-2.woff2`), which do not
resolve over `file://`.

## Deploy

Vercel, zero config. Import the repository at https://vercel.com/new and accept
the defaults:

- Framework preset: **Other**
- Build command: *(none)*
- Output directory: *(leave empty, the repository root is the site)*

`vercel.json` is picked up automatically. Pushes to the default branch redeploy;
other branches get preview URLs.

### Custom domain

`index.html` declares absolute canonical URLs on `han-minjok.org`, and so do
`robots.txt`, `sitemap.xml` and `llms.txt`. Social scrapers fetch `og:image`
from that host, not from the deployment they were handed, so until the domain is
attached in Vercel (Project → Settings → Domains) and resolving, link previews
on the `*.vercel.app` URL render without an image.

## Headers

`vercel.json` sets these on every response:

| Header | Value and why |
| --- | --- |
| `Content-Security-Policy` | `default-src 'none'` with narrow allowances. Tested against both pages with zero violations |
| `Strict-Transport-Security` | One year, `includeSubDomains`. `preload` is deliberately **not** set: it is hard to reverse and binds every future subdomain |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Cross-Origin-Opener-Policy` | `same-origin`. Isolates the page from any window that opens it |
| `Permissions-Policy` | Camera, microphone, geolocation, payment and USB all denied. The page uses none of them |

The CSP allows exactly what the page needs: inline styles (the whole stylesheet
is inline, and list items carry `style` attributes), `data:` images (the hanji
fibre texture), same-origin fonts and manifest, `cloud.umami.is` for
the analytics script, and `gateway.umami.is` for the beacon it posts. Those are
two different hosts, which is easy to miss: the script is served from one and
sends its data to the other, so a CSP that allows only the script host loads
analytics that silently record nothing. `frame-ancestors 'none'` blocks
embedding the page in someone else's frame. Sharing by link is unaffected; if
you ever want the page embeddable, drop that one directive.

**If you remove the analytics tag**, also drop `script-src` and the two
`umami.is` entries from `connect-src`. The page then needs no script origin at
all, and `connect-src` can go back to `'self'` alone.

Cache-Control: the font is immutable for a year, `og.png` for a day, the icons
and manifest for a week. HTML is left on Vercel's default so edits go live
immediately.

## Submitting the sitemap

`sitemap.xml` lists the one canonical URL and is referenced from `robots.txt`,
so any crawler that reads robots finds it unprompted. Submit it directly to
speed up first indexing. Each needs domain ownership verified once, usually by a
DNS TXT record or by an HTML meta tag in `index.html`.

| Where | URL | Notes |
| --- | --- | --- |
| Google | https://search.google.com/search-console | Add property, then Sitemaps → `sitemap.xml` |
| Bing | https://www.bing.com/webmasters | Can import the Google property wholesale |
| Yandex | https://webmaster.yandex.com | Sitemap files section |
| Naver | https://searchadvisor.naver.com | Worth it here: Korean-language search |
| Daum | https://register.search.daum.net/index.daum | Korean, separate index from Naver |

Do this only once the custom domain resolves. Verifying a `*.vercel.app` URL
indexes the wrong host.

### IndexNow

Bing, Yandex, Seznam and Naver accept IndexNow, which pushes a URL the moment it
changes instead of waiting for a crawl. The key file is already in the
repository at the root, named for the key it contains. To ping after a change:

```sh
KEY=$(basename "$(ls [0-9a-f]*.txt)" .txt)
curl -sS "https://api.indexnow.org/indexnow?url=https://han-minjok.org/&key=$KEY&keyLocation=https://han-minjok.org/$KEY.txt"
```

A `200` or `202` means accepted. One submission reaches every participating
engine, so there is no need to ping each separately.

## GitHub repo card

`.github/social-preview.png` is 1280×640 with every element at least 80px from
each edge, so nothing important is lost wherever GitHub crops it. GitHub does
**not** read it from the repository: upload it by hand at
Settings → General → Social preview. It is what renders when the repo link is
pasted into Slack, X, LinkedIn or Discord.

To remake it, serve the repository and screenshot `.github/social-preview.html`
at exactly 1280×640. It draws the ridgeline from the same symbol the site uses
and sets the Korean in the same subset font, so the card cannot drift from the
site's own artwork.

## Analytics

Umami, loaded deferred from `cloud.umami.is` in `index.html`. Cookieless, so no
consent banner is required for it. It is the only third-party request the page
makes and the only JavaScript on it, and it reverts in one commit if you would
rather the page stayed inert. See the CSP note above if you remove it.

## Two details worth keeping

- **The seals differ on purpose.** The one at the top reads 한민족 and the one in
  the footer reads 조선민족, so the page opens under one name and closes under
  the other. Neither side's name is the only one stamped on it.
- **The 태권도 row sits outside the list of five.** The five rows carry the five
  colours, and yellow belongs to the one joint listing. The sixth pair has a
  dashed line because it is not joined: UNESCO listed the North's Taekwon-Do in
  2026 and the South has applied separately. If the two are ever listed
  together, or the South's is listed, update that row and `llms.txt`.

The scroll fade is limited to `@media screen`. Without that, printing or saving
as PDF leaves the text invisible.

## Footer signature slot

The footer has a commented `<img>` ready for the rose mark, beside
"Made by Jesse James". `.credit img` already carries the alignment, so dropping
the file in and uncommenting one line is the whole job.

- **Format:** WebP, 40px tall on screen, supplied at 80px tall for 2x
- **Weight:** 6 KB or less
- **Attributes:** explicit `width` and `height` (set `width` to the real
  intrinsic ratio at 40px tall) so it cannot shift layout; `alt=""` because the
  credit line beside it already carries the meaning; `decoding="async"`

## Changing serif Korean text

`hm-serif-2.woff2` contains only the glyphs used inside serif elements (`h1`,
`h2`, `.sf`, `.seal`, `.coda`, `figcaption`). Adding a Korean character to any
of those without regenerating the subset makes it fall back to a different
serif, silently, on the one character. Regenerate from Noto Serif KR SemiBold
(SIL OFL, Google Fonts):

```sh
pyftsubset NotoSerifKR-SemiBold.otf --text-file=chars.txt --flavor=woff2 \
  --layout-features='*' --output-file=hm-serif-2.woff2
```

`chars.txt` must list every character used in serif elements, plus digits,
basic punctuation and the letters of "Two names, one people" for `og.png`.

**Give the regenerated file a new name** (`hm-serif-3.woff2` next) and update
every reference. The font is cached as immutable for a year, so returning
visitors would never fetch a changed file under the old name.

The 404 heading (`길을 잃었다`) contains three glyphs the subset does not carry,
so that page sets its heading in a system myeongjo on purpose rather than
regenerating the font for one error page.

## Licence

Three licences, one per kind of material, all spelled out in `LICENSE`:

- **Content** (the Korean and English prose, the ridgeline drawing, the marks,
  `og.png`, the icons, the repo card): **CC BY 4.0**. Anyone may quote,
  translate, adapt and republish, including commercially, as long as they credit
  the source. A link to `https://han-minjok.org/` is sufficient attribution.
- **Code** (markup, stylesheets, configuration): **MIT**.
- **Font** (`hm-serif-2.woff2`, a subset of Noto Serif KR SemiBold): **SIL OFL
  1.1**, and it stays under the OFL regardless of the other two grants.

The licence is declared in three places that have to agree: `LICENSE`, the
`license` field in the JSON-LD, and the Licence section of `llms.txt`. Change
one and change all three.

## AI crawlers and citation

The goal here is to be quoted accurately and credited, so every barrier to that
is removed rather than raised.

- `robots.txt` allows everything via `User-agent: *`, then names GPTBot,
  ClaudeBot, Google-Extended, PerplexityBot, Applebot-Extended, CCBot and the
  rest individually. The wildcard already covers them; naming them states the
  permission instead of implying it.
- `llms.txt` follows the llms.txt convention: an H1, a blockquote summary, then
  linked sections. It lists every factual claim the page makes so a model can
  check and quote them precisely, gives three ready-made citation formats, and
  states the licence inline.
- The JSON-LD carries `license`, `creditText`, `author`, `copyrightHolder`,
  `datePublished` and `isAccessibleForFree`, which is the machine-readable
  version of the same offer.

One honest limit: none of this makes a model cite you. It removes every reason
not to, and makes attribution the path of least resistance. That is the whole
of what is actually in your control.
