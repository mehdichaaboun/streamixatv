# StreamixaTV.space SEO update

## Files added or updated
- Homepage SEO cleanup, updated navigation, 22 visible FAQs and matching FAQ structured data.
- Shared `styles.css` and responsive mobile navigation.
- New `/subscription/`, `/devices/`, `/applications/`, `/guides/` hubs.
- Ten individual guide articles under `/guides/<slug>/`.
- `/about/`, `/disclosure/`, `/contact/`, `/privacy/`, `/terms/` pages.
- Updated `sitemap.xml`, `robots.txt` and styled `404.html`.
- Original image assets, CNAME, favicon, hero artwork and llms.txt retained.

## Deploy
Upload the contents of this ZIP to the root of the GitHub Pages repository, preserving folders. Keep the CNAME file at repository root.

## Google indexing
1. Verify `streamixatv.space` in Google Search Console.
2. Submit `https://streamixatv.space/sitemap.xml`.
3. Inspect the homepage and key new URLs; request indexing where appropriate.
4. Monitor Page indexing and search performance. Sitemap submission does not guarantee indexing or ranking.

## GA4 / Google Tag Manager
The supplied website already had GTM container `GTM-MCPN8LFT`. The site now pushes these events to `dataLayer`:
- `trial_click`
- `partner_plan_click`
- `whatsapp_click`
- `provider_support_click`

Provider referral links include UTMs: `utm_source=streamixatv.space`, `utm_medium=referral`, `utm_campaign=organic_seo`.

IMPORTANT: A GTM container ID is not a GA4 Measurement ID. No `G-XXXXXXXXXX` ID was present in the supplied source, so none was fabricated. To make GA4 reporting live:
1. Create/open the GA4 web data stream and copy its Measurement ID (`G-...`).
2. In GTM container `GTM-MCPN8LFT`, create a Google tag with that Measurement ID and trigger it on all pages.
3. Create GA4 Event tags for each event above, with Custom Event triggers matching the exact event names.
4. Add `event_label` and `link_url` as Data Layer Variables / event parameters.
5. Preview and publish GTM, then verify GA4 Realtime and DebugView.
6. Implement an appropriate consent banner / Consent Mode setup for target jurisdictions before enabling analytics storage where required.

## Lead attribution limitation
This site records referral clicks, not completed trial requests or purchases. To confirm leads, the provider must support a referral ID/sub-ID, conversion postback, webhook, shared analytics or partner conversion reports. Ask the company to preserve UTMs or assign a unique referral identifier and report confirmed trial/sale statuses. Do not count an outbound click as a completed lead.

## Before publishing
- Verify plan prices, trial conditions and compatibility with the provider.
- Verify distribution rights for each target country; do not claim worldwide licensing without documentation.
- The service review intentionally does not claim independent test results that were not supplied.
- Review policy pages against your actual business details and applicable law.
- Previous catalogue statistics were removed because they were not substantiated by the supplied source.
