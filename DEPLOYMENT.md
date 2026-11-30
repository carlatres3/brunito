# Brunito ecommerce demo

Public website: https://ecommerce.thelightorb.com/

The Vercel project is `lita6/brunito-ecommerce`. This repository contains the
generated static website, served from the domain root. `vercel.json` disables
framework builds and installation. No Shopify account, merchant API or payment
service is used. The local cart and wishlist remain interactive; checkout and
form submissions are demonstrations only.

The previous GitHub Pages address redirects to the matching path on the new
domain. Keep the small hostname-checked redirect in generated HTML so saved
GitHub Pages links continue to work.

The editable archive is `05_BRUNITO_WEB_TEMPLATE` in the owner's Brunito archive;
the November 2026 working copy is named `brunito-source`. Its offline build uses
`BASE=/` and `PUBLIC_URL=https://ecommerce.thelightorb.com/`. Copy the resulting
`site/` files here, preserving `.git`, this documentation and `AGENTS.md`.

Cart component styling belongs in `assets/theme/shadcn-ui.css`. The wishlist
recommendation heading is explicitly 17px instead of inheriting the page's 48px
heading style. Verify the drawer and cart page on desktop and mobile after edits.
