# Zone2Ledger — Legal & Support Site

Privacy policy and App Store support page for Zone2Ledger.
Deployed with GitHub Pages from the `main` branch, root folder.

## Files

- `index.html` — the whole site. No build step, no dependency.

## Publish checklist (before the site goes live)

1. Change the effective date in **two** places (page header and footer). Both currently read `7 December 2026`.
   Run this after you know the real launch date:
   ```
   grep -c "7 December 2026" index.html   # expect 2
   sed -i '' 's/7 December 2026/4 January 2027/g' index.html
   grep -c "4 January 2027" index.html    # expect 2
   ```
2. Confirm the contact address is `ask.adams@outlook.com` and the `mailto:` link works.
3. Open `index.html` in a browser and check the page renders on both a wide window and a narrow one.

## Decisions log

**2026-12-07 — Monetization: free for now.** Zone2Ledger ships as a fully free app with no in-app purchase. No StoreKit code, no RevenueCat, no third-party SDK. This keeps the privacy policy free of any purchase-data disclosure and lets App Store Connect's privacy questionnaire be answered as "Data Not Collected".

**Future in-app purchase (decided direction).** If a paid tier is added later, the preferred path is free download + a one-time non-consumable unlock using Apple StoreKit directly (`in_app_purchase` in Flutter), **not** RevenueCat. With StoreKit only, no third party receives data, so the privacy policy stays accurate as written — only a short "Purchases" section needs to be added. If RevenueCat is ever adopted, two things must change together before that release: a Purchases section here describing what RevenueCat receives, and `Purchase History` ticked in the App Store privacy questionnaire.

**Avoid price-only switch.** Do not change the app from free to paid download; that creates uncertainty for users who downloaded during the free period. Add a paid tier as an in-app unlock instead.

## Naming decision (2026-12-07)

**GitHub handle: `adams-hq` (was `AdamsY313`).** Display form is "Adams HQ" — no dot, no hyphen in prose.

Why this form and not the alternatives:

- `Adams.Yang` / `adams.yang` — impossible. GitHub usernames allow only letters, digits and single hyphens; dots are rejected. Also, when a dot form is used as a brand, visitors type it into a browser and it fails to resolve.
- `adams.hq` — same two problems: illegal as a username, and `.hq` is not a valid TLD, so it reads as a broken URL.
- `adamsyang`, `adamsy`, `adamsworks`, `adamsstudio`, `adamslabs`, `adamsdev`, `byadams`, `adamsapps` — already taken on GitHub at the time of checking.
- `adams-hq` — available, legal, reads cleanly as "Adams HQ", and has a matching domain form (`adams-hq.com` / `adams-hq.dev`) if a domain is bought later.

Design intent: `Adams` is the developer brand and must be able to cover multiple products later. `HQ` is neutral enough to hold them without implying a company the size of the word. Personal-name framing (`adams-yang`) was rejected because it makes the identity read as one person's homepage rather than a brand that products hang off.

The handle is infrastructure, not marketing copy — it only appears in URLs. The brand itself is carried by the visible layer: the page footer signature and the support mailbox (`ask.adams@outlook.com`, which already follows the `ask.<brand>` convention).

Note: the App Store *seller name* for an individual developer account is the legal name and cannot be replaced with a brand. "Adams HQ" therefore cannot appear as the developer name on the App Store unless the account is upgraded to an organization with a D-U-N-S number.
