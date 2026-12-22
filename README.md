# Will Nattrass — Geography Tutoring Website

Live site: `https://cumbriangeographer.co.uk`

A simple, static informational website (HTML and CSS) for geography tutoring, featuring a contact form powered by Formspree.

## Where Everything Lives
- **Code:** GitHub (this repository — plain HTML and CSS)
- **Hosting:** Netlify (simple hosting site — access information about your site here)
- **Domain & DNS:** Namecheap (`cumbriangeographer.co.uk`)
- **Contact Form:** Formspree (submissions are emailed directly to `cumbriangeographer@hotmail.com`)

## Ongoing Costs & Renewals
- **Netlify Hosting:** **£0/month** (Starter / Free plan)
- **Formspree:** **£0/month** (Free plan — includes up to 50 contact form submissions per month)
- **Domain (`.co.uk`):** Renews annually via **Namecheap**.
  - *Check renewal date:* Log in to Namecheap → **Domain List** → find `cumbriangeographer.co.uk` (check the expiration date and renewal status).
  - Make sure **Auto-Renew** stays turned on and your payment card in Namecheap is kept up to date so the domain never expires.

## Netlify Deployment Settings
If the site ever needs to be reconnected or redeployed on Netlify:
- **Branch to deploy:** `main`
- **Build command:** *(leave blank)*
- **Publish directory:** `/` *(root folder)*

## Domain & DNS Settings (Namecheap)
If the domain ever needs to be reconnected to Netlify:
- Log in to Namecheap → **Domain List** → **Manage** (next to `cumbriangeographer.co.uk`) → **Advanced DNS**.
- Ensure these two records are set under **Host Records**:
  - **A Record:** Host = `@`, Value = `75.2.60.5`, TTL = `Automatic`
  - **CNAME Record:** Host = `www`, Value = *(your Netlify subdomain, e.g. `your-site-name.netlify.app`)*, TTL = `Automatic`

## How to Update the Site (For future developers who may work on this)
- Any changes saved (committed/pushed) to the `main` branch on GitHub automatically trigger Netlify to update the live website (usually takes under 1 minute).
- To keep edits safe, make a copy or preview changes on a separate branch before merging to `main`—or reach out to me for updates.

## Contact Form (Formspree)
- The contact form sends messages through Formspree directly to `cumbriangeographer@hotmail.com`.
- To view past submissions, check spam filtering, or change the recipient email address, log in to **Formspree** and open the form settings.

## Developer Contact
- **Name:** Hari Pillai
- **Email:** pillaiharichand@gmail.com
