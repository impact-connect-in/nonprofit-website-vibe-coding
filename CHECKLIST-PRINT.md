# Printable checklist

**To print or save as PDF:** open this page, then use your browser's Print option and choose "Save as PDF" or print on paper. Tick each box by hand. For each point ask: can I show proof?

Source of the full list: [CHECKLIST.md](CHECKLIST.md). Name of site: ____________  Date: ____________  Checked by: ____________

---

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

## 11. Email
- [ ] Your mail domain has SPF, DKIM and DMARC records, and mail passes all three.
- [ ] Start DMARC at "p=none", read the reports, then move to "quarantine" and "reject".
- [ ] Send site mail (receipts, sign-in codes) from your own domain, not a free mail address.
- [ ] One SPF record only. Do not use more than 10 lookups in it.
- [ ] Send yourself a test mail and check it lands in the inbox, not spam.

## 12. AI helpers
- [ ] Give each AI tool the least access it needs. No admin keys in chat.
- [ ] Treat text from web pages, emails and files as untrusted. It can hide instructions for the AI (prompt injection).
- [ ] The AI never sends, deletes or pays without a person saying yes.
- [ ] Keep a log of what each AI changed, with a way to undo it.
- [ ] Never paste passwords, tokens or personal data into an AI chat.

## 13. Incident plan
- [ ] One page: who decides, who fixes, who tells donors and the public.
- [ ] A list of every account that matters (domain, hosting, email, payments) and who owns each.
- [ ] Know how to take the site offline or switch to a simple notice page.
- [ ] After any incident, write what happened and what you will change.

## 14. Backups
- [ ] Follow 3-2-1: three copies, two kinds of storage, one copy off-site.
- [ ] Back up the database, the site files and your settings.
- [ ] Restore a backup to a test copy at least once a quarter.
- [ ] Never let a restore overwrite newer data without keeping a copy first.
