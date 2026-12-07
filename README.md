<p align="center"><img src="images/banner.svg" alt="Nonprofit Website Vibe Coding: a free, plain-English checklist for NGO websites built with AI help" width="100%"></p>

# Nonprofit Website Vibe Coding

**Build your NGO website with AI help, and know it is safe.**
A free, plain-English guide for people who are not programmers. Made by [Impact Connect](https://impact-connect.in), an Indian nonprofit platform. Licence: GPL v3.
🇮🇳 **हिंदी में शुरू करें:** [README.hi.md](README.hi.md)

## Start here: which path are you on?
<img src="images/start-here.svg" alt="Three paths: A no website, B WordPress or Wix, C already an AI-made site" width="100%">

| Your situation | Go to |
|---|---|
| I have **no website** yet | [Path A: start from zero](#path-a-start-from-zero) |
| I have a **WordPress or Wix** site and want to move | [Path B: move from WordPress or Wix](#path-b-move-from-wordpress-or-wix) |
| I **already have a site made with AI** | [Path C: check and fix an AI-made site](#path-c-check-and-fix-an-ai-made-site) |

Not sure? If you can open your site in a browser and a person (not an AI) built it on WordPress or Wix, pick B. If an AI tool built it, pick C. Otherwise pick A.

## Words used here, explained once
- **Vibe coding**: you tell an AI what you want in normal words, and it writes the website for you.
- **AI builder**: a website where you chat with the AI and it builds your site.
- **Prompt**: the message you type to the AI.
- **Preview**: a private test copy of your site. Only you see it.
- **Hosting**: the computer that keeps your site online.
- **Domain**: your web address, like `yourngo.org`.
- **Redirect**: a sign that says "this old address has moved to this new one".
- **Export**: download your content (texts, pictures) from a tool.
- **PASS / FAIL**: PASS means the check is fine. FAIL means something is missing and needs a fix.

## Path A: start from zero
<img src="images/path-a.svg" alt="Path A, 8 steps: pick a builder, type the first prompt, preview, improve, publish, domain, check, backup" width="100%">

1. **Pick one free AI builder.** Options checked on 7 Dec 2026: [Google AI Studio](https://aistudio.google.com) (build mode, no cost), [Lovable](https://lovable.dev) (free plan: 5 build credits a day, up to 30 a month), [Bolt](https://bolt.new) (free plan: 300K tokens a day, Bolt branding on your site). Free plans change, so read the plan page first.
2. **Type your first prompt.** Copy this and fill the brackets:
   > Build a simple website for [NGO name], an Indian nonprofit that [one line about your work]. Pages: Home, About us, Our work, Donate, Contact. Use clear, simple English and large readable text. It must work well on a phone. Put a contact form with a spam check. Do not add any password, key or secret inside the page code. Show me a preview.
3. **Preview.** Click every page and button, on your phone and your laptop. Write down what looks wrong.
4. **Improve by chatting.** Ask for one change at a time ("make the Donate button bigger"). Free builders stop when your daily credits end. Come back tomorrow or plan fewer changes.
5. **Publish on a free address.** Simplest: use the publish button inside the builder. Or download your project and host it free on [Cloudflare Pages](https://pages.cloudflare.com), which gives you an address like `yourngo.pages.dev`. Check that your builder lets you download or send your project out. If it does not, you cannot move later. Cloudflare now points new static sites to a newer product (Workers Static Assets). Pages still works. Step-by-step help and the details are in [HOSTING-AND-DOMAIN.md](HOSTING-AND-DOMAIN.md).
6. **Domain (optional).** A free address works, but looks less trusted. Your own domain is **not free**: you pay a registrar a yearly fee. This guide cannot make that free. If you already own a domain, you keep it and point it to the new site.
7. **Run our checklist.** Open [CHECKLIST.md](CHECKLIST.md). Paste the prompts from [PROMPTS.md](PROMPTS.md) into your builder one by one. Fix each FAIL (see Path C steps 3 to 5).
8. **Back up.** Download the project and save it in two places. A builder can change or close its free plan.

## Path B: move from WordPress or Wix
<img src="images/path-b.svg" alt="Path B, 8 steps: back up, export, list what you keep, rebuild with AI, compare, redirect, go live, way back" width="100%">

Do not delete or switch off your old site until the end. Work on a preview.

1. **Back up first.** Make a full copy of your old site (ask your host or use your backup plugin) and save it in two places.
2. **Export what you can.**
   - **WordPress:** go to Tools, then Export, and download the file. It holds your posts, pages and comments. Also save your pictures from the Media Library, because pictures may not come with the file. See the [WordPress export guide](https://wordpress.com/support/export/).
   - **Wix:** there is **no full export**. Wix says it cannot export blog posts to other platforms ([Wix help](https://support.wix.com/en/article/wix-blog-request-exporting-blog-posts-to-other-platforms)). You copy your texts and pictures by hand, page by page. This takes time. A free tool cannot fix that.
3. **List what you keep.** Write down: your domain, your texts, your pictures, your menu, and the **address of every page** (like `/about`). You will need the list for step 6.
4. **Rebuild with AI.** Use Path A, steps 1 to 4. Paste your own texts into the prompt and ask the AI to use them word for word. Keep the same page names where you can.
5. **Compare old and new.** Open both sites side by side. Check every page, every picture, every link, the donate and contact forms. Tick each page off in a list.
6. **Redirect old links.** If an old page address changes, add a redirect from the old address to the new one. On Cloudflare Pages, put a file named `_redirects` at the root of your site, one line per old address, like `/old-page/ /new-page/ 301` ([docs](https://developers.cloudflare.com/pages/configuration/redirects/)). This is how Impact Connect moved a site off WordPress. Google says permanent redirects (301) keep your ranking credit ([Google guide](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)). On Cloudflare Pages you put them in a plain file called `_redirects` ([how](https://developers.cloudflare.com/pages/configuration/redirects/)). Ask your AI: "Make a _redirects file from this list of old and new addresses."
7. **Go live, but keep the old site.** Point your domain to the new site only after step 5 is fully ticked. Keep the old site running until you have checked the new one for a few days.
8. **Know your way back.** If something breaks, point your domain back to the old site. This only works if you did not delete it. Then run our checklist ([CHECKLIST.md](CHECKLIST.md)) on the new site.

## Path C: check and fix an AI-made site
<img src="images/path-c.svg" alt="Path C, 5 steps: open the checklist, paste one prompt, read PASS or FAIL, fix, re-check" width="100%">

1. **Open [CHECKLIST.md](CHECKLIST.md).** It has 14 points. Start at point 1.
2. **Paste one prompt.** Open [PROMPTS.md](PROMPTS.md), copy the prompt for point 1, and paste it into the AI tool that built your site. Do one prompt at a time.
3. **Read the answer: PASS or FAIL.** PASS means that check is fine, move on. FAIL means something is missing. The AI should say what, and where.
4. **Fix.** Reply to the AI: "Fix this FAIL. Change a preview copy only. Show me proof." Proof is a line from your live site, a page, or a test result. "Done" without proof does not count.
5. **Re-check.** Paste the same prompt again. You want PASS. Then go to the next point.

AI tools can be wrong. If you do not understand an answer, ask the AI to explain it in simple words, or ask a developer friend to look.

## Why vibe coding can save time and money
Honest view. Prices and speed vary a lot, so there are no made-up numbers here. "Typical" below means what people usually see, not a promise.

| Option | Where it can save | What it still costs you |
|---|---|---|
| **Agency** | Nothing to learn, they do the work | Usually the highest cost. Every later change is a new quote or a new wait |
| **WordPress with a theme** | Ready designs, many plugins | Hosting, plugin updates, security upkeep, learning the dashboard |
| **Freelancer** | One person who knows the job | Their fee and their time. You depend on one person being free |
| **Vibe coding** | A first draft in hours, small changes in minutes, no developer fee for simple pages, free builders and free hosting exist | Your own time, careful review, and upkeep. Free plans have limits |

What vibe coding **cannot** save:
- **Your time.** You still write the content, test every page and read the answers.
- **Review.** The AI can be wrong or forget safety. This guide exists for that reason.
- **Upkeep.** Domain renewal, updates, backups and checks never go away.
- **Hard needs.** Payments, big databases and legal rules may still need a professional.

For a small NGO with a simple site, it is often a good first step. For a complex site, ask for expert help.

## What to understand, remember and learn
<img src="images/learn.svg" alt="Nine things to learn: domain, hosting, backups, logins, prompts, previews, proof, version history, costs" width="100%">

| Learn this | In one line | Why it matters |
|---|---|---|
| **Domain** | Your web address, rented each year | If it expires, your site disappears |
| **Hosting** | The computer that keeps your site online | You must know where your site lives and who pays |
| **Backups** | A spare copy in two places | It is the only thing that saves you from a big mistake |
| **Logins and 2FA** | Turn on two-step sign-in, save recovery codes | A lost login can lock you out of your own site |
| **Prompts** | Ask for one change at a time and say what must not change | Big vague asks make the AI change other things |
| **Previews** | Test on a private copy first | Mistakes stay away from your visitors |
| **Reading proof** | Ask for a header line, a page or a test result | "Done" from an AI is not evidence |
| **Version history** | Keep old versions so you can undo | One click takes you back |
| **Costs** | Note free-plan limits and renewal dates | Free plans change and end |

### Keep in mind while you do it
<img src="images/keep-in-mind.svg" alt="Nine things to keep in mind while vibe coding" width="100%">

1. **Start with the goal.** Say who the site helps and what a visitor should do. A clear goal gives a better first draft.
2. **Work in small steps.** One change, then check, then the next. Big asks make the AI change other things too.
3. **Repeat your rules.** The AI forgets earlier chat. Remind it what must never change (for example "keep the Donate page as it is").
4. **Review and test every time.** Click every page after each change. Do not accept a change you have not seen.
5. **Ask neutral questions.** An AI often agrees with you to be nice. Ask "what is wrong with this?" and not "this is fine, right?"
6. **Keep secrets out of the chat.** Never paste a password, key or donor data into an AI tool.
7. **Take more care when you hold personal data.** Donor details, forms and logins need more review than a plain "About us" page.
8. **Do not get stuck on one messy project.** If the AI keeps breaking things, start a clean copy from your last good version.
9. **Know when to ask a person.** Payments, legal rules and large data are worth an expert's time.

## When a vibe-coded site can break
<img src="images/breaks.svg" alt="Nine ways a vibe-coded site can break" width="100%">

| What happens | How to spot it | How to fix it |
|---|---|---|
| **The AI changes something else** while fixing one thing | Open every main page after each change | Ask it to list what it changed, then go back to the saved version |
| **Old files overwrite new ones** | A page you added last week is gone | Restore from backup. Always upload the full set of files, never an old copy |
| **Domain or padlock (SSL) expires** | Browser shows a warning, or the site is gone | Renew the domain. Turn on auto-renew and a calendar reminder |
| **A free plan limit is reached** | The builder stops, or the site is paused | Read the plan page. Wait for the reset, or move to a free host |
| **You forget a login** | You cannot sign in | Keep recovery codes safe. Give two trusted people access |
| **Parts the site depends on get old** | A feature stops after an update | Update on a preview copy, then re-run our checks |
| **A form or email stops** | Send yourself a test every month | Check spam, the form service and the email setup (checklist point 11) |
| **Cache shows an old page, or hides a deleted one** | You still see old content after a change | Hard refresh, wait a few minutes, test in a private window |
| **No backup exists** | You find out only when something breaks | Make a backup today and test one restore |

**A real example from our own work.** A deploy once replaced the live site with an older set of files. Some pages that existed before simply vanished. Nothing warned us. We found it by checking the pages after the change, and fixed it by uploading the full, current file set. The lesson: keep a backup, and check every page after every release.

<img src="images/checklist-14.svg" alt="The 14-point checklist: security headers, forms and login, public files, privacy and DPDP, database, SEO and AI search, accessibility, speed, testing, release, email, AI helpers, incident plan, backups" width="100%">

## More guides
Pick what you need. Each page has picture cards, plain English and honest limits. Facts were checked on 7 Dec 2026.

| Guide | What you get |
|---|---|
| [BUILDERS.md](BUILDERS.md) | Pick a free AI builder: limits, export, branding |
| [COSTS.md](COSTS.md) | What is free and what costs money |
| [HOSTING-AND-DOMAIN.md](HOSTING-AND-DOMAIN.md) | Free hosting and your own domain, click by click |
| [DONATIONS.md](DONATIONS.md) | Donations and payments, safely |
| [PRIVACY-DPDP.md](PRIVACY-DPDP.md) | Privacy and the DPDP law in plain words |
| [EMAIL-SETUP.md](EMAIL-SETUP.md) | Email that does not land in spam (SPF, DKIM, DMARC) |
| [GLOSSARY.md](GLOSSARY.md) | Words you will meet, explained |
| [MONTHLY-CARE.md](MONTHLY-CARE.md) | A 15-minute monthly care routine |
| [FIRST-PROMPTS.md](FIRST-PROMPTS.md) | First prompts for a school, health camp, donation drive or volunteer drive |
| [EXAMPLE-WALKTHROUGH.md](EXAMPLE-WALKTHROUGH.md) | A made-up sample, start to finish |
| [LESSONS.md](LESSONS.md) | What went wrong for us, and what we do now |
| [CHECKLIST-PRINT.md](CHECKLIST-PRINT.md) | Print-friendly checklist (Print, Save as PDF) |
| [README.hi.md](README.hi.md) | हिंदी: यहाँ से शुरू करें और तीन रास्ते |

## What good looks like
A site that passes the security-header check shows lines like these:

<img src="images/headers-pass.svg" alt="Example of a passing security header check with five green lines" width="100%">

## What is inside
| File | What you get |
|---|---|
| [CHECKLIST.md](CHECKLIST.md) | The 14-point checklist with tick boxes |
| [PROMPTS.md](PROMPTS.md) | 13 copy-paste prompts, each ends in PASS or FAIL |
| [NGO-NOTES.md](NGO-NOTES.md) | Donation trust, tax-exemption display, DPDP, India-only content |
| [FREE-TOOLS.md](FREE-TOOLS.md) | Free tools only, no paid tools needed |
| [CREDITS.md](CREDITS.md) | Sources and licence notices |

## What free tools cannot do
- Free AI builders have daily limits and may add their own branding.
- A free address (`.pages.dev`) is not your own domain. Your own domain costs a yearly fee.
- Wix cannot export your content for you. WordPress export does not always carry pictures.
- AI makes mistakes, even when it says "done". Always ask for proof.
- This guide gives no legal advice. For DPDP or tax questions, ask a qualified professional.

## Rules we follow
- ✅ Free tools only.
- ✅ Preview first, one proof per change.
- ✅ No secrets in code, chat or screenshots.
- ✅ Ask before you publish anything about real people.

## Contributing
Open an issue or pull request. Keep language simple. Do not add secrets, private data or paid-only advice.

## Licence and credits
GPL v3, see [LICENSE](LICENSE). Third-party notices and sources are in [CREDITS.md](CREDITS.md). Images in `images/` were made by Impact Connect for this guide. Tool plans and limits were checked on 7 Dec 2026 and can change.
