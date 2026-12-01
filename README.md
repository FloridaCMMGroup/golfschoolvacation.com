# golfschoolvacation.com

Instant Golf Improvement landing page for golfers planning a vacation golf school. A static one-page site served by a Cloudflare Worker, with no form and no server code.

## Deploy

The site is a Cloudflare Worker named `golfschoolvacation-com`, set up like the other John Hughes Golf and IGI sites. No environment variables. `worker.js` only sends www to the bare domain; `.assetsignore` keeps internal files private.

1. First deploy: `npx wrangler deploy` from this folder. The custom domains in `wrangler.jsonc` are attached and their DNS records are created automatically. The domain must be active on Cloudflare in the same account, with no old A or CNAME records for the bare domain or www.
2. Automatic deploys: Cloudflare dashboard > Workers & Pages > `golfschoolvacation-com` > Settings > Builds > Connect, pick the repository and branch `main`. Leave the build command empty; the deploy command is `npx wrangler deploy`.
3. Turn on Cloudflare Web Analytics for the Worker.

`images/hero.jpg` is in place.

## Links

| Button | Goes to |
| --- | --- |
| See school dates and tuition | https://orlandogolfschool.com/#dates |
| Give a golf school | https://instantgolfimprovement.com/products/igi-golf-school-gift-certificate |
| Golf school checklist (in text) | https://golfschoolsinflorida.com/#checklist |

## Redirects

`redirects.csv` has 20 domains plus www, including golfschoolvacation.net and destinationgolfschool.com.

## Google Tag Manager

Container `GTM-K4Z5RZ25` is loaded in the `<head>`. The setup code is in `analytics.js` because the content security policy in `_headers` does not allow inline scripts; `_headers` also allows the Google Tag Manager and Google Analytics domains. If the container adds tags from other services (for example a Meta pixel), add their domains to `_headers` too. Keep these when applying a new client zip.
