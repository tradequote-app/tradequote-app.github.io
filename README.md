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

## Turning on paid Pro (optional)
1. Create a free account at lemonsqueezy.com (it takes a % per sale and handles EU VAT; there's no monthly fee).
2. Create a subscription product (e.g. €6.99/month) and enable **license keys**.
3. Set the checkout's redirect URL to `https://luismomarques.github.io/tradequote/#pro-activated`.
4. In `index.html`, set `CONFIG.checkoutUrl` to the product's checkout link and commit.

Users then see a 3-document free limit, buy through the link, and paste their license key in Settings.
