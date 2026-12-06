# TradeQuote

Quotes and invoices for tradespeople, from the phone in under a minute.
It's a free installable web app (PWA) that runs on iPhone, iPad, Android and desktop, with no app store.

**Live:** https://luismomarques.github.io/tradequote/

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
- The Payment Link redirects to `https://luismomarques.github.io/tradequote/?paid={CHECKOUT_SESSION_ID}` after payment, and the app then unlocks Pro on that device.
- `CONFIG.checkoutUrl` in `index.html` holds the link. **Before launch, replace the `test_` link with the live-mode link.**
- Free plan: 3 documents, with a "Created free with TradeQuote" footer on PDFs.
