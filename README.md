# braskgroup.com

Static site for Brask Group. No build step. Edit the HTML, commit, and push.
Vercel serves it. `braskgroup.com` redirects to `www.braskgroup.com`.

## Pages

| Path | What it is |
| --- | --- |
| `index.html` | First impression: the statement, the practice, a register of the companies |
| `company.html` | About: structure, particulars, and principles |
| `companies.html` | The four holdings, each on its own terms |
| `contact.html` | Correspondence |
| `founders.html` | Redirects to `company.html`. Also redirected in `vercel.json` |
| `partners.html` | Kept so the old address resolves. Not in the navigation |
| `rounds.html` | Rounds, with its privacy policy and terms |
| `privacy-policy.html`, `terms-of-service.html` | Company legal pages |
| `404.html` | Not found |
| `binaural-synth.html`, `pearls.html`, `doctor-notes.html`, `doc-what.html` | Older product pages. Not in the navigation, and marked `noindex` |

## Design

Near-white paper, near-black ink, one deep blue used only for small accents. Hairline rules, a dark contact band and footer.
Schibsted Grotesk for everything; IBM Plex Mono for small uppercase labels.
Both are self-hosted under `assets/fonts/` and licensed under the SIL Open Font License.

The mark is a 2×2 grid of squares (inline SVG in the header and footer, `assets/favicon.svg`).
The share image `assets/og.png` is rendered from `assets/og-card.html`.

Positioning: a private holding company that builds and operates companies in healthcare, education, and technology.
Holdings are Rounds, Sitr, Byline Blogs, and Capital Alpha Fund. Capital Alpha Fund is a name only: no link, no claims.

## Local preview

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.
