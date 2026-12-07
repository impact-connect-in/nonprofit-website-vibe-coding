# What went wrong for us, and what we do now

<img src="images/lessons.svg" alt="Six things that went wrong while building Impact Connect, and the fix for each" width="100%">

Impact Connect is built on free tools. Things broke along the way. Here are six, told calmly, so you can skip them. No site names. These are our own notes, not a promise that your site will behave the same.

## 1. An old file set replaced a good page
- **What happened:** a deploy carried an older set of files and replaced a page that had already been approved.
- **What we do now:** look at a preview first, compare the page count with the last version, go live only after a person says yes. If it still goes wrong, use Rollback ([docs](https://developers.cloudflare.com/pages/configuration/rollbacks/)).

## 2. Pages were lost in a move
- **What happened:** when an old WordPress site became a static site, about 100 pages were left behind.
- **What we do now:** list every old address before the move, rebuild each one on the same path, and add a `_redirects` file with one line per moved page, like `/old-page/ /new-page/ 301` ([docs](https://developers.cloudflare.com/pages/configuration/redirects/)).

## 3. A free daily limit stopped the site
- **What happened:** a free database hit its daily cap a few times. Data did not load until the limit reset.
- **What we do now:** look at the usage page monthly, keep requests small, and plan for the day the free plan is not enough.

## 4. Phones showed old copies
- **What happened:** phones kept an earlier version of a page for hours after a fix.
- **What we do now:** test fixes on a phone that has not opened the site before, and tell users to refresh once.

## 5. Sign-in emails did not arrive
- **What happened:** codes sent by email were not delivered for weeks.
- **What we do now:** set up SPF, DKIM and DMARC ([EMAIL-SETUP.md](EMAIL-SETUP.md)), and test a real sign-in on Gmail every month.

## 6. A shared data file exposed contact details
- **What happened:** a data file from a third party was public and held emails and phone numbers.
- **What we do now:** we took it offline, and now check public files with the prompts in [PROMPTS.md](PROMPTS.md) before each release.

## Honest limits
- We tested a restore from backup once, not on a schedule.
- These are our own experiences. Your tools and limits may differ. Check each tool's current page.
