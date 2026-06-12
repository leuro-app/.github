# Leuro

**Real prices from real receipts.** Leuro is a Bulgarian price-tracking app for iOS and
Android: scan a grocery receipt, get every product and actually-paid price extracted, and
watch your *personal* inflation rate — in euro, with lev history preserved (Bulgaria
adopted the euro on 2026-01-01 at the fixed rate of 1.95583 BGN/€).

## What it does

- 🧾 **Receipt scanning** — OCR + parsing of Bulgarian fiscal receipts into per-product
  price records. First scan is free, no registration.
- 🛒 **Promo monitoring** — ~1,500–2,000 offers parsed weekly from the brochures of
  Kaufland, Lidl, Billa and Fantastico (new brochures: Mon for Lidl/Kaufland, Thu for
  Billa/Fantastico).
- 📊 **Personal inflation** — your price history vs promo prices; honest answer to "is
  this promotion actually a deal?"

## Open weekly data

We publish part of the dataset for free, citable with attribution "Leuro data (leuro.app)":

- [leuro.app/promocii](https://leuro.app/promocii) — weekly promo hub (per-chain pages and categories)
- [leuro.app/indeks-na-koshnitsata](https://leuro.app/indeks-na-koshnitsata) — basket index: average discount this week
- [leuro.app/nay-evtin-supermarket](https://leuro.app/nay-evtin-supermarket) — cheapest supermarket ranking

## Get the app

[App Store](https://apps.apple.com/bg/app/leuro/id6757723642) ·
[Google Play](https://play.google.com/store/apps/details?id=com.leuro.financetracker) ·
€7.99/month, 3-day free trial

## Stack

Capacitor (iOS + Android), TypeScript/React, receipt OCR pipeline, weekly brochure
ingestion. Questions: support@leuro.app
