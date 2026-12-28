# bizcard

Home page for **4dz.im** plus a premium digital business card at **4dz.im/bc**.

- `index.html` — the home page (photo, name, links to the card, WhatsApp, email and socials).
- `bc/` — the business card. All details come from [`bc/config.js`](bc/config.js), which the home page also reads.
- `masbah/` — short link: **4dz.im/masbah** opens the family tree app, which lives in the masbahtree repo.

The card is a premium digital business card — black metal with gold foil, a futuristic Orbitron/Rajdhani type, an animated holographic edge and shine,
and a 3D tilt that follows your finger or mouse.

- **Live:** https://4dz.im (home) and https://4dz.im/bc (card)
- **QR code:** [`qr.png`](qr.png) — scanning it opens https://4dz.im/bc/, where people tap
  **Save contact** to add you to their phone.
- **Edit your details** in [`bc/config.js`](bc/config.js) (`contactName` is the name saved to phones). The QR never needs to change,
  because it only holds the page link.
- **Social media icons** come from `socials` in `bc/config.js`; the logos are from [Simple Icons](https://simpleicons.org) (CC0).
- **Print** from the browser to get a standard 3.5 × 2 in card.

The QR library ([qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator), MIT)
is vendored in `vendor/`.
