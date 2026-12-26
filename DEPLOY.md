# AI Money Map deploy prep

Status: prepared 2026-12-24. Not deployed by this prep. No ad spend.

## What changed
Meta Pixel 1857656071854220 (Netrovert Updates Pixel) installed in the site files.
Events: PageView on load, Lead once when a visitor completes the map.
No handle or personal data is sent with the Lead event.
Google Analytics G-TKZ4FK3T4Y and the og-image preview are preserved.
index.html and ai-money-map.html are now identical, so either source is safe.

## Bundle
public/index.html
public/og-image.jpg
wrangler.toml is a reference config for the existing static Worker named aimoneymap.

## Deploy, only on Netrovert approval
1. Deploy the static bundle to the existing aimoneymap Worker. Do not touch the aimoneymap-api Worker or the aimoneymap.netroverthq.com/api/* route.
2. If using Wrangler from this folder: npx wrangler deploy
   Confirm the account and Worker name on screen before confirming.
3. Verify live: open https://aimoneymap.netroverthq.com and view source. Search for 1857656071854220.
4. Verify events: Meta Events Manager, Netrovert Updates Pixel, Test Events. Load the site for PageView, complete the map for Lead.
5. Verify nothing broke: homepage loads, og-image.jpg loads, map still generates, GA realtime still shows the visit.
6. Selar side is separate: paste the same Pixel ID in Selar Integrations, Meta Pixel, then test ViewContent, InitiateCheckout and Purchase there. Purchase must fire only after payment.

## Buyer file for Selar
Upload one file: ai-money-map-buyer-pack.zip from the ai-money-map-product folder.
It contains START-HERE.txt, the playbook PDF and the full bonus-pack folder.
