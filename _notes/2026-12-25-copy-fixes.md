# Copy and markup fixes, 2026-12-25 (branch fix/copy-cleanup)

Status: merged into main (424ecc1) and live on forever-scents.com, 2026-12-29.

Changed:
- "Over 60 fragrances" is now "over 50" on the order, FAQ and Why Soy pages (the order dropdown lists 53).
- "Frasier Fir" is now "Fraser Fir", including the value sent to PayPal.
- Homepage "50% slower" is now "50% longer", matching the rest of the site.
- Emojis, check/cross symbols and em dashes removed from all HTML pages.

Checked, no change made:
- Order page front matter: not in the repo or on the live page.
- Scent list separators: the list is a dropdown with one scent per option.
- PayPal Add to Cart button: displays on the live page. No test order was placed.

Checked after going live, 2026-12-29:
- All 8 live HTML pages match the repo.
- Add to Cart: the live form's values (9 oz. Soy Candle, Fraser Fir) gave a PayPal cart with the right item at $10.00. The button's own popup was blocked by the test browser, so the cart was opened directly with the same values. No order was placed.

Open:
- Wax Melt ($8.00) needs a size. Left as is; Nate will send it later.
