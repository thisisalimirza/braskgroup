# braskgroup.com

Static site for Brask Group. No build step. Edit the HTML, commit, and push.
Vercel serves it. `braskgroup.com` redirects to `www.braskgroup.com`.

## Pages

| Path | What it is |
| --- | --- |
| `index.html` | First impression: the statement, the practice, a register of the companies |
| `company.html` | Who the company is, the principles, and the particulars |
| `companies.html` | The four holdings, each on its own terms |
| `contact.html` | Correspondence |
| `founders.html` | Redirects to `company.html`. Also redirected in `vercel.json` |
| `partners.html` | Kept so the old address resolves. Not in the navigation |
| `rounds.html` | Rounds, with its privacy policy and terms |
| `privacy-policy.html`, `terms-of-service.html` | Company legal pages |
| `404.html` | Not found |
| `binaural-synth.html`, `pearls.html`, `doctor-notes.html`, `doc-what.html` | Older product pages. Not in the navigation, and marked `noindex` |

## Design

Ivory paper, near-black ink, one deep green used for small labels. Hairline rules.
Cormorant Garamond for the wordmark and headings. EB Garamond for text.
Both are self-hosted under `assets/fonts/` and licensed under the SIL Open Font License.

The wordmark is type, not a picture. Older logo files remain in the repo and are not used.

The photograph on the front page is a colonnade, Pexels photo 12695669, cropped and toned. The Pexels license allows that use without attribution.

Holdings are Rounds, Sitr, Byline Blogs, and Capital Alpha Fund. Capital Alpha Fund is a name only: no link, no claims.

## Local preview

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.
