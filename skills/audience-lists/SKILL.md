---
name: audience-lists
description: Two ready-made audiences on the b2bsearch Actors, both run through call-actor. b2bsearch/shopify-store-owner-leads finds owners, founders, CEOs and e-commerce or marketing leads of Shopify and WooCommerce stores, filtered by platform, ad pixels, technologies, traffic and category. b2bsearch/angel-investor-database finds angel investors, VC partners and funds by sector, stage, hub and portfolio, with an anonymous preview before buying names. Use for "Shopify stores running Meta ads with the owner's email", "e-commerce brands in the UK", "seed investors in fintech", "angels who backed companies like ours", "a list of VC funds in Berlin". Each has a free count mode; run it first.
---

# Audience lists

Two audiences that a title-and-industry search finds badly, each with its own Actor.
Both run through `call-actor` (`actor` set to the id below, `input` as listed,
`callOptions.maxTotalChargeUsd` as the spend cap) and both answer `mode: "count"` free,
with the breakdowns. Run the count, show it, then buy rows.

Free Apify plan: up to 25 rows per run started by an agent (100 from the Apify
Console), 500 rows a month per Actor. Counts are free and outside that allowance.

## Store owners: `b2bsearch/shopify-store-owner-leads`

People behind Shopify and WooCommerce stores, with the store's platform, ad pixels,
technologies and traffic band on the same row.

| `mode` | What comes back | Price per 1,000 (Free and Starter / Scale / Business and up) |
|---|---|---|
| `count` | totals and breakdowns by platform, role, ad pixel, traffic, category, size, country | free |
| `stores` | one card per store, no person fields: platform, pixels, technologies, traffic band, category, country, how many people and emails are on record | $1.25 |
| `people` (default) | one row per person: name, title, store role, profile URL, career, the store columns, emails | $4.50 / $4.05 / $3.60 without an email; $8 / $7 / $6 with one |

Add-ons on people rows, charged only when found: direct phone +$5 per 1,000, social
links +$1.50. Both are on unless turned off (`includePhones`, `includeSocialLinks`).

Filters:

- Store: `platforms` (`shopify`, `woocommerce`), `adPixels` (`meta`, `google_ads`,
  `tiktok`), `technologies` (Stripe, PayPal, Afterpay, Omnisend, Yotpo, Trustpilot and
  others in the schema), `trafficBands` (`top 10k` to `top 50M`), `categories`,
  `companySizes`, `storeCountries`, `foundedSinceYear`, `keywords`, `stores` (domains).
- Person: `roles` (`founder`, `owner`, `ceo`, `ecommerce`, `marketing`), `countries`,
  `perStoreLimit` (default 2).
- Contacts: `contactDetails` = `include` (default: everyone, charged by what the row
  carries), `required` (only people with an email, the rest skipped free) or `none`.
  `mustHave` narrows further to `storeEmail`, `personalEmail` or `phone`.
- `maxResults` (default 100, up to 10,000) is the spend cap. `excludeDatasets` skips
  people delivered in earlier runs.

A pixel is a strong qualifier: a store with a Meta or TikTok pixel buys ads, so it is a
prospect for creative, attribution and retention tools. Say which pixel filter was used.

## Investors: `b2bsearch/angel-investor-database`

Angels, seed and VC investors and the firms they work at, with portfolio and deals.

| `mode` | What comes back | Price per 1,000 (Free and Starter / Scale / Business and up) |
|---|---|---|
| `count` | totals and breakdowns | free |
| `anonymous` | the matching investors without name, profile link or contacts: types, stages, sectors, portfolio companies, fund, hub, country, and whether an email or phone is on record. Each row has a `previewId` | $1.25 |
| `investors` (default) | the people: name, profile URL, full profile, investor columns, portfolio, fund, contacts | $4.50 / $4.05 / $3.60 without an email; $20 / $18 / $16 with one |
| `funds` | one row per venture firm: site, kind, HQ, stated stages and sectors, recorded deals, team | $10 / $9 / $8 |

Add-ons on investor rows, charged only when found: direct phone +$30 per 1,000, social
links +$10. Both are on unless turned off, so turn them off unless the user asked.

Workflow for a named list:

1. `mode: "count"` with the filters. Free.
2. `mode: "anonymous"` with a small `maxResults`. Show the rows; let the user pick.
3. `mode: "investors"` with `previewIds` set to the picked rows' `previewId` values. The
   run delivers exactly those people; search filters, `perFundLimit` and `maxResults`
   are not applied to `previewIds`.

Or skip step 2 and run `investors` with the filters and a `maxResults` cap.

Filters:

- `investorSet`: `verified` (default, there is evidence they invest) or `all`.
- `sectors` (`AI & deeptech`, `SaaS / B2B`, `Fintech`, `Health & bio`, `Web3`,
  `Climate & energy`, `Consumer`, `Edtech`, `Proptech`, `Mobility & logistics`,
  `Impact`), with `sectorMatch: "focus"` for investors who concentrate on it.
- `stages` (`Pre-seed`, `Seed`, `Early stage`, `Series A`, `Growth (B+)`),
  `investorTypes` (`angel`, `private`, `fund`, `syndicate`), `fundRoles`, `fundTypes`.
- `investedInCompanies` (a domain or a company name): who backed a given company.
- `hubs`, `regions`, `countries`, `locations`, `activeSinceYear`,
  `minPortfolioCompanies`, `funds`, `keywords`.
- `contactDetails` (`include`, `required`, `none`), `mustHave` (`personalEmail`,
  `phone`), `perFundLimit` (default 3), `maxResults` (default 100, up to 10,000),
  `excludeDatasets` (investors mode).

The rows do not carry check sizes. Do not present "verified" as a promise that the
person is investing now: it means there is evidence on record that they have invested.

## Rules

- Count first, and state the most the run can cost before running: rows times the
  with-email price, plus the add-ons that are on.
- Turn off `includePhones` and `includeSocialLinks` when the user asked only for emails.
- Label each email as a store, work or personal address.
- B2B outreach and research only: a pitch to a store about a product for stores, a
  founder raising a round. Not for consumer marketing to the people on the list.

<!-- actor-links:start -->
## Actor pages

- [Shopify Store Leads with Owner Emails](https://apify.com/b2bsearch/shopify-store-owner-leads)
- [Angel Investors & VC Database](https://apify.com/b2bsearch/angel-investor-database)
<!-- actor-links:end -->
