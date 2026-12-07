# Starter prompts

Paste a prompt into your AI tool. Ask it to show proof. Each prompt ends with a PASS or FAIL answer.

## Prompt: security headers
Check my website's response headers for HSTS, Content-Security-Policy, X-Content-Type-Options, frame blocking, Referrer-Policy and Permissions-Policy. Show the exact header lines you found. List which are missing. For each missing one, give the line to add in a `_headers` file. Put the Content-Security-Policy in report-only mode first. Answer PASS or FAIL for each header.

## Prompt: forms and login
Review my form and login code. Tell me if any form lacks a bot check or rate limit, if any key, token or password appears in client code, and if any error message reveals private details. Answer PASS or FAIL for each form with the file name and line.

## Prompt: public files
Request these paths on my site and tell me the status code and content type for each: /.well-known/security.txt, /.env, /.git/config, /backup.zip, /robots.txt, and one made-up URL. A made-up URL must return 404. Answer PASS or FAIL for each.

## Prompt: privacy and DPDP
Read my privacy page and my forms. List every kind of personal data I collect, the reason, and how long I keep it. Check that there is a notice, a consent step, a way to withdraw and a way to ask for access or deletion. Answer PASS or FAIL for each duty and say what is missing in plain words. Do not give legal advice; tell me what to ask a lawyer.

## Prompt: database
List my database tables. For each one, say who can read it and who can write to it, and whether any public page or API can return personal data from it. Then check that a backup exists and show me how to restore it to a test copy. Answer PASS or FAIL for each table.

## Prompt: SEO and AI search
For each important page, check the title, meta description, number of H1 tags, canonical link and structured data. Check sitemap.xml, robots.txt and llms.txt. Tell me which AI bots my robots.txt allows or blocks. Answer PASS or FAIL for each page and list the fixes in order of importance.

## Prompt: accessibility
Check my pages for: page language, alt text on images, heading order, form labels, colour contrast, and keyboard-only use. List each problem with the page and the element. Answer PASS or FAIL per page.

## Prompt: speed
Measure page size, image sizes, cache headers and compression on my home page and one inner page. List the three changes that would help most on a slow phone connection. Answer PASS or FAIL for size under 1 MB, cache rules present and compression on.

## Prompt: testing and release
Write a short smoke test that opens my home page, a form page and the sign-in page and checks that each loads and shows its main heading. Then list the steps to release a change safely: preview, check, go live, and how to roll back. Do not submit real forms in tests.

## Prompt: email
Check my domain's email records. Show me the SPF, DKIM and DMARC records you find. Tell me if there is more than one SPF record, if SPF uses more than 10 lookups, and what my DMARC policy is. Give me the exact DNS lines to fix each problem. Answer PASS or FAIL for each of SPF, DKIM and DMARC.

## Prompt: AI helpers
List every AI tool or agent that can change my website, and what access each one has (read, write, publish, send, pay). Mark any that have more access than they need. Check that none can send, delete or pay without a person approving. Answer PASS or FAIL for each tool and say how to reduce its access.

## Prompt: incident plan
Write a one-page incident plan for my NGO website in plain words. Include: who decides, who fixes, who tells donors and the public, a list of key accounts and owners (no passwords), how to switch to a notice page, and a short after-incident review form. Keep it under one page.

## Prompt: backups
List what is backed up on my site (database, files, settings), where each copy is stored, and when it last ran. Check the 3-2-1 rule. Then show me the steps to restore the latest backup to a test copy without touching the live site. Answer PASS or FAIL for each item.
