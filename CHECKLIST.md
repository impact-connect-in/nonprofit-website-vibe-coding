# The 10-point checklist

Tick each item. For each one, ask: can I show proof?

## 1. Security headers
- [ ] Site opens only on https (http redirects).
- [ ] HSTS is on.
- [ ] A Content Security Policy is set (start in report-only mode, then enforce).
- [ ] X-Content-Type-Options: nosniff.
- [ ] Other sites cannot frame your pages (frame-ancestors or X-Frame-Options).
- [ ] Referrer-Policy and Permissions-Policy are set.

## 2. Forms and login
- [ ] Every public form has a bot check and a rate limit.
- [ ] No keys, tokens or passwords in page source or public files.
- [ ] Error messages do not reveal accounts, file paths or database details.
- [ ] Login has a safe reset path and does not tell attackers which emails exist.

## 3. Public files
- [ ] /.well-known/security.txt exists (contact and expiry date).
- [ ] No .env, backup, .git or database files are reachable by URL.
- [ ] Unknown URLs return a real 404, not a blank page with status 200.

## 4. Privacy and DPDP
- [ ] Privacy and terms pages exist and are not empty.
- [ ] You say what data you collect, why, and for how long.
- [ ] Consent is asked before collecting personal data, and can be withdrawn.
- [ ] People can ask to see, fix or delete their data, and you answer.
- [ ] No trackers, or only ones you list and people can refuse.

## 5. Database
- [ ] You know who can read and write each table.
- [ ] Public pages and APIs never return personal data.
- [ ] Backups run, and you have restored one to prove it works.
- [ ] Restores never overwrite newer data without a copy first.

## 6. SEO and AI search
- [ ] One clear title and description per page, one H1.
- [ ] Canonical link, sitemap.xml and robots.txt.
- [ ] Structured data (Organization, WebSite, page type).
- [ ] llms.txt describes the site for AI tools.
- [ ] Decide on purpose which AI bots may read your site.

## 7. Accessibility
- [ ] Page language is set.
- [ ] Every meaningful image has alt text.
- [ ] You can use the whole site with a keyboard only.
- [ ] Text has enough contrast. Buttons and links are easy to tap.
- [ ] A skip-to-content link exists on long pages.

## 8. Speed
- [ ] Pages are small and images are sized for the screen.
- [ ] Static files have cache rules. Text is compressed.
- [ ] Test on a slow phone connection, not only on Wi-Fi.

## 9. Testing
- [ ] One smoke test per site: home page, a form page and the sign-in page load.
- [ ] Run it before and after each release.
- [ ] A broken-link check runs on every sitemap URL.

## 10. Release
- [ ] Changes go to a preview first.
- [ ] You can roll back.
- [ ] One proof per change (a screenshot, header or test result).
- [ ] Only the person who owns the site approves going live.
