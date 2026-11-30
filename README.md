# AI Hair Style — website

Static landing site for the **AI Hair Style** Android app on Google Play (`com.fashion.hair.ai.aistyle`).
Plain HTML + CSS, no build step. Deploy the repository root as-is.

| File | Purpose |
|---|---|
| `index.html` | App landing page |
| `policies.html` | Privacy Policy |
| `terms.html` | Terms of Use |
| `app-ads.txt` | Ad sellers file |
| `404.html` | Not-found page |
| `assets/` | `style.css`, app icon and screenshots |
| `site.json` | Metadata used to generate the site (edit, then regenerate) |

## Deploy

**Cloudflare Pages:** Workers & Pages → Create → Pages → Connect to Git → choose this repo.
Framework preset **None**, build command empty, output directory `/`. Add your domain under *Custom domains*.

**Vercel:** Add New → Project → import this repo. Framework **Other**, no build command, output directory `.`.
Add your domain under *Settings → Domains*.

## Store checklist

- `app-ads.txt` must be reachable at `https://<your-domain>/app-ads.txt`, and that domain must match the developer
  website declared on Google Play.
- Privacy Policy URL for the store listing: `https://<your-domain>/policies.html`.
- Once the domain is known, set `siteUrl` in `site.json` and regenerate to add `sitemap.xml` and the sitemap line in
  `robots.txt`.
