# nahshonv4

Landing page for לשכת נחשון מס' 88 (Nahshon Lodge No. 88), a Masonic lodge in
Bnei Brak under the Grand Lodge of Israel.

Plain static site — one hand-written `index.html` (no CSS framework, no build
step, no dependencies, no secrets) plus two emblem images in `assets/`.
Fonts via Google Fonts (Frank Ruhl Libre + Heebo). Motion is CSS + vanilla JS.

## Deploy (Cloudflare Pages)

Deployed as the `nahshonv4` Pages project, served at
**https://nahshonv4.makersprint.com/** (custom domain, DNS managed by Cloudflare).

Redeploy: `wrangler pages deploy . --project-name=nahshonv4 --branch=main`.
