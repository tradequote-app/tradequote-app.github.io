# TradeQuote

Quotes and invoices for tradespeople, from the phone in under a minute.
It's a free installable web app (PWA) that runs on iPhone, iPad, Android and desktop, with no app store. Available in Portuguese (pt-PT) and English, picked automatically from the phone language.

**Live:** https://tradequote-app.github.io/

## How customers install it
- **iPhone/iPad:** open the link in Safari → Share → *Add to Home Screen*
- **Android:** open in Chrome → *Install app* (or the Install button in the app)

## How it works
- A static site with no server: data is stored on the user's device (localStorage), and Settings has backup and restore
- Works offline (`sw.js`)
- PDFs come from the device's own *Print → Save as PDF / Share*
- Free documents carry a "Created free with TradeQuote" footer, so every PDF sent advertises the app

## Paid Pro (Stripe)
- Product **TradeQuote Pro**, €6.99/month, sold through a Stripe Payment Link with Managed Payments (Stripe is merchant of record and handles VAT).
- The Payment Link redirects to `https://tradequote-app.github.io/?paid={CHECKOUT_SESSION_ID}` after payment, and the app then unlocks Pro on that device.
- `CONFIG.checkoutUrl` in `index.html` holds the link. Live link: https://buy.stripe.com/fZu6oA2o7cKPc736qNcZa01 (test-mode link: https://buy.stripe.com/test_cNifZabZq8OGfkk7wsao800).
- Free plan: 3 documents, with a "Created free with TradeQuote" footer on PDFs.
