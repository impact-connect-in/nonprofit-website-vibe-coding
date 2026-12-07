# Email that does not land in spam

<img src="images/email.svg" alt="Five steps to set up email so it does not land in spam" width="100%">

When your contact form or donation receipt goes to spam, donors think you ignored them. Three DNS settings help: **SPF**, **DKIM** and **DMARC**. DNS is the address book of the internet, where your domain's settings live. Checked 7 Dec 2026.

- **SPF** lists the services allowed to send mail for your domain.
- **DKIM** adds a digital seal to each mail so people know it was not changed.
- **DMARC** tells receivers what to do if SPF or DKIM fail. You can start with a gentle setting that only watches (`p=none`).

Gmail asks every sender to set up SPF or DKIM. Bulk senders need SPF, DKIM and DMARC, and the From address must line up with them ([Google rules](https://support.google.com/mail/answer/81126?hl=en)). Google also says to always set up DMARC ([Google help](https://support.google.com/mail/answer/14289100?hl=en)).

## Steps
1. **Pick your mail service.** Your email provider or form service shows the exact SPF and DKIM records to add.
2. **Add the records** at the place that manages your domain's DNS.
3. **Add a DMARC record** starting with `p=none`. Tighten it later once mail flows well.
4. **Check it with a free tool:** [Google Check MX](https://toolbox.googleapps.com/apps/checkmx/) or [MXToolbox](https://mxtoolbox.com/dmarc/dmarc-email-tools).
5. **Send a test to a Gmail address.** See if it lands in the inbox or in spam. Repeat monthly.

## Free email for NGOs
- **Cloudflare Email Routing (receive only):** make addresses like `contact@yourdomain` and forward them to a Gmail you already use. Free. Your domain's DNS must be on Cloudflare ([docs](https://developers.cloudflare.com/email-service/get-started/route-emails/), [product page](https://www.cloudflare.com/products/email-routing/)). Impact Connect uses this. It does not give you a mailbox, and sending needs a separate service.
- **Zoho Mail free plan:** up to 5 users on one custom domain, 5 GB each, in the US, EU and India data centres, with no IMAP/POP ([Zoho](https://www.zoho.com/mail/compare/overview.html)).
- **Google Workspace for Nonprofits:** free if you qualify. You must be a registered charity and be verified by Goodstack ([Google](https://www.google.com/nonprofits/about/eligibility/), India eligibility on [this page](https://support.google.com/nonprofits/answer/3215869?co=GENIE.CountryCode%3DIN&hl=en)).

## Honest limits
- If your mailboxes come with a hosting plan, they can disappear when the plan ends. Export or forward the old mail before the end date, and check the copy opens.
- Free email plans have limits. Read them first.
- A custom-domain email needs your own domain, which is not free (see [COSTS.md](COSTS.md)).
- SPF, DKIM and DMARC reduce spam problems. They cannot promise inbox delivery.
