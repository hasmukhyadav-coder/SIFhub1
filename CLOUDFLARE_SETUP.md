# Cloudflare deployment

This project uses Cloudflare Workers static assets, a Worker with a daily cron, and Workers KV; it is not a Netlify Drop deployment. Create a Cloudflare account and verify its email before starting. A computer with Node.js 22 and a terminal is recommended. No GitHub account is necessary for the CLI deployment.

1. Unzip the source; in a terminal enter that folder and run `npm install`.
2. Run `npx wrangler login` and sign in to your Cloudflare account in the browser.
3. Run `npx wrangler kv namespace create SIFHUB`. Copy the actual namespace ID printed by Cloudflare into `cloudflare/wrangler.jsonc` in place of REPLACE_WITH_YOUR_KV_NAMESPACE_ID. Do not leave the placeholder.
4. Run `npm run build`.
5. Run `npx wrangler deploy --config cloudflare/wrangler.jsonc`. This publishes the site and Worker; the output gives the workers.dev URL. Complete any account setup or billing prompts Cloudflare requires.
6. Run `npx wrangler secret put GEMINI_API_KEY --config cloudflare/wrangler.jsonc` and paste your Google Gemini API key when prompted. Enable Google Gemini API and verify quota/billing separately. Do not commit the secret.
7. Run `npx wrangler secret put SIFHUB_ADMIN_TOKEN --config cloudflare/wrangler.jsonc`. Use a unique random secret of 32+ characters; keep it private. Visit /admin on your published site to view/delete consented callback leads. The page does not remember this secret.
8. The cron runs daily at 18:30 UTC / 00:00 IST. The /live-nav page populates after the first successful cron. Verify /sync, the actual NAV dates, and Worker logs. AMFI may block requests or publish later, and holidays/weekends can delay NAVs. KV is eventually consistent. The old fund matrix is NOT updated by this sync; AUM, returns, holdings and NFOs remain historical/unverified. Do not advertise those as live.
9. For a custom domain, add the domain to Cloudflare and configure a Worker custom domain in Cloudflare dashboard. Pointing your current Netlify domain requires access to its DNS.

SIFa sends chat text to Gemini; the UI discloses this and advises against sensitive data. Callback form stores name and contact in KV with consent. Before public use add Cloudflare rate limiting/bot protections and request-size controls, monitor Gemini costs and logs, review the privacy notice and retention obligations, and establish a lead deletion workflow. No notification is sent on new leads. Free-plan quotas and account availability depend on Cloudflare terms. No deployment has been performed from this workspace.
