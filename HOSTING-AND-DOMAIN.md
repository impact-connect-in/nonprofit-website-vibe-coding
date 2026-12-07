# Free hosting and your own domain

<img src="images/hosting.svg" alt="Six steps to put a site online for free" width="100%">

**Hosting** is the computer that keeps your site online. A **domain** is your address (like `yourngo.org`). Facts checked 7 Dec 2026.

## Easiest: publish inside your builder
Most builders have a Publish button and give you a free address. Use that first. Then download or sync a copy of your code (see [BUILDERS.md](BUILDERS.md)) so you are not locked in.

## Move to free hosting (Cloudflare Pages)
1. Get your site files from the builder (download, or send to GitHub).
2. Sign up free at Cloudflare and open **Workers & Pages**.
3. Pick one way to publish:
   - **Connect GitHub (better if you will keep changing the site).** Every push makes a preview on its own. This is how Impact Connect itself is published. You do not need to upload by hand each time.
   - **Direct Upload (simplest to start).** Drag and drop a zip or a folder of ready site files. You get an address like `<project>.pages.dev` ([docs](https://developers.cloudflare.com/pages/get-started/direct-upload/)). Impact Connect started this way, then moved to GitHub because repeated manual uploads were slow and easy to get wrong.
4. Open the preview address and click through every page. Only then make it live.

Things to know:
- Cloudflare now points *new* static sites to "Workers Static Assets". Pages still works and is in their docs today ([docs](https://developers.cloudflare.com/pages/get-started/direct-upload/)). Check which one the page shows when you sign up.
- If you choose Direct Upload, you cannot switch to automatic Git updates later. You would make a new project.
- Preview links are public by default. Anyone with the link can open them. You can lock them with Cloudflare Access ([docs](https://developers.cloudflare.com/pages/configuration/preview-deployments/)). Do not put private data in a preview.
- If a bad version goes live, use **Rollback** in Deployments to return to an earlier production version ([docs](https://developers.cloudflare.com/pages/configuration/rollbacks/)). Old deployments are deleted after 30 days, except the 100 most recent and the current one.
- Before each deploy, compare the page count with the last one. A deploy that carries fewer files than before can silently drop pages.
- Phones and browsers keep old copies for a while. After a fix, test on a phone you have not used for that site.
- The free plan allows 20,000 files per site, each up to 25 MiB ([limits](https://developers.cloudflare.com/pages/platform/limits/)).

## Alternative: GitHub Pages
Free for public repositories. Free HTTPS and custom domain are supported ([GitHub docs](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)). Not allowed for a site mainly built for taking payments. Your site code is public.

## Your own domain (optional, paid)
1. Buy it from a registrar. This is **not free**. See [COSTS.md](COSTS.md).
2. Turn on auto-renew and put the renewal date in your calendar.
3. In your host, add the custom domain first, then change the DNS. On Cloudflare Pages: Workers & Pages, your project, Custom domains, Set up a custom domain ([docs](https://developers.cloudflare.com/pages/configuration/custom-domains/)). If you add only the DNS record without this step, the site shows a 522 error.
4. A plain domain like `example.com` needs your nameservers to point to Cloudflare. A subdomain like `www.example.com` needs only a CNAME record.
5. Wait, then open the site. Check the padlock.

## Honest limits
- DNS changes can take time to show. Do not panic in the first hour.
- This guide cannot make a domain free.
- If you are unsure about DNS, ask a person who has done it once.
