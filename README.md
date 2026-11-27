# space.saske.sk — Department of Space Physics, IEP SAS

Website of the Department of Space Physics (SPACE::LAB), Institute of Experimental
Physics, Slovak Academy of Sciences, Košice.

Static HTML, CSS and two small vanilla JavaScript files. No build step, no framework,
no dependencies. To preview, open `index.html` in a browser — it works straight from disk.
The one generated part is the partners map on the home page; its generator lives in
`tools/partners-map/` and is only needed when partners change.

## Deploying to space.saske.sk

The production site runs on our own web server at `https://space.saske.sk/`. Copy the
site files to the server's document root (the site must sit at the domain root, because
`404.html` uses root-relative paths):

- all `*.html` pages, `css/`, `js/`, `assets/`, `pdfs/`, `papers/`
- `robots.txt`, `sitemap.xml`

Not needed on the server: `.git/`, `tools/`, `README.md`, `.gitignore`, `.nojekyll`.

Server configuration:

- Serve `404.html` for missing pages (Apache: `ErrorDocument 404 /404.html`;
  nginx: `error_page 404 /404.html;`).
- Canonical links, social-sharing tags (`og:`), `robots.txt` and `sitemap.xml` all use
  `https://space.saske.sk/`. Update them if the domain changes.
- After changing CSS or JS, visitors may see the old file until their cache expires;
  a hard reload (Cmd/Ctrl + Shift + R) shows the new version immediately.

## Pages

| File | Contents |
|---|---|
| `index.html` | Home — hero, pillars, partners map, public teaser |
| `about.html` | Mission, history, team, PhD students, cooperators |
| `research.html` | Space science, missions, Lomnický štít, services |
| `lomnicky-stit.html` | Lomnický štít — history, instruments, science, data, publications |
| `results.html` | Publications, projects by funder, data, conferences |
| `infrastructure.html` | Hub for the two partner-facing facilities |
| `facility-cleanroom.html` | Space cleanroom — specifications, equipment, access |
| `facility-lomnicky.html` | Space Physics Laboratory at Lomnický štít |
| `public.html` | Media, education, SPACE::TALK, theses, open positions |
| `contact.html` | Addresses, cooperation contacts, travel, social |
| `mission-juice.html` | Mission detail — ACM for JUICE PEP/JDC |
| `mission-bepicolombo.html` | Mission detail — PICAM electronics-box structure |
| `project-km3net.html` | Research detail — KM3NeT neutrino telescopes and our simulation work (linked from Neutrino Science) |
| `theses.html` · `spacetalk.html` · `summer-school.html` · `media.html` | Detail pages linked from For the Public |
| `404.html` | "Page not found" page served by the web server |

All eleven filenames from the previous version are unchanged, so links already shared
in papers, ESA reports and emails keep resolving.

## Structure

```
css/site.css      original stylesheet — untouched, so the two files can be merged
css/redesign.css  additions for the 2026 redesign, loaded second; the rules at the
                  end cover references, source lines and mobile layout fixes
js/site.js        nav, mobile menu, scroll-spy, filter chips, hero starfield,
                  partners-map detail card
js/edit.js        inline content editing for copy review
assets/           logos, icons, photographs, video; img/og-default.jpg is the
                  1200 × 630 image for link previews
pdfs/, papers/    theses and papers, same paths as on the previous site
tools/            partners-map generator (Node + Python), see its README
```

The site is fully readable with JavaScript off: mission and project disclosure rows use
native `<details>`, and filter chips degrade to showing every group. All animation is
disabled under `prefers-reduced-motion`.

## E-mail addresses (spam protection)

No page contains a complete e-mail address. Write every address as

```html
<a data-u="mackovjak">mackovjak [at] saske.sk</a>
```

`js/site.js` turns it into a normal `mailto:` link showing `mackovjak@saske.sk`. The
domain defaults to `saske.sk`; add `data-d="example.org"` for another domain. Without
JavaScript the `[at]` form stays visible. An address written as a plain `mailto:` link
still works but is not protected.

## Inline editing (for copy review)

The editor is opt-in: it loads only when a page is opened with `?edit=1`
(e.g. `index.html?edit=1`), and stays active while clicking through the site in that
tab. `?edit=0` or a new tab exits it, so the public site shows no editing UI.

In review mode the "Edit content" button appears in the bottom right and turns the page
into a live editor — click any text block to change it. Edits are stored in that visitor's own `localStorage` and
never leave the browser. "Export content (JSON)" downloads every edit made across all
pages so it can be handed back to a developer.

Keys are derived from each element's position in the document, so no special markup is
needed. Because they are positional, restructuring a page's markup orphans the edits made
on it — export before a layout change. Navigation labels are deliberately not editable.

To remove the feature, delete `js/edit.js` and its `<script>` tag from the 17 pages.

## Before launch

- Ten staff research-focus lines still read "Research focus" as a placeholder.
- Eight VEGA grant numbers read "2/0xxx/yy".
- The `200+` publications figure on the home page is unverified.
- The Košice cathedral photograph on Contact is credited to Košice Region Tourism and
  needs written permission.
- Slovak translation is not done; the SK/EN switch is hidden in `css/redesign.css`
  (`.nav-right .lang{display:none}`) until it is.
- The Lomnický štít facility page still lacks stated access terms and two photographs.
- About has no portrait yet for Samuel Štefánik, Jana Štetiarová, Ján Villim, Lukáš Randuška
  and Lukáš Kostár; their cards show initials.
- Photographs are 1800 px JPEGs, ~7 MB in total. Re-exporting as WebP with 800 px
  variants and `srcset` is a worthwhile optimisation.
