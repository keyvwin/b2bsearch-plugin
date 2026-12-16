---
name: company-lists
description: Company search, company enrichment by domain and target account lists for B2B sales and ABM. b2bsearch--company-database-search filters 115M companies by country, industry, HQ city, founding year, headcount and last funding round, with a free count first; through call-actor, b2bsearch/funded-companies-finder lists companies by the stage, amount and date of their last round, b2bsearch/lookalike-company-finder finds similar companies from seed domains and b2bsearch/domain-to-company returns the company card for a list of domains. Use for "build a target account list", "how many SaaS companies are there in Germany", "Series A companies that raised this year", "lookalikes of our best customers", "add industry, size and funding to these domains", "firmographics for the accounts in HubSpot, Salesforce or Pipedrive".
---

# Company lists

## Search by filters: `b2bsearch--company-database-search`

Always run `previewOnly: true` first. It answers with the number of matching companies
and costs nothing. Then run with `previewOnly: false` and `maxResults` set to what the
user needs (default 500; Free Apify plan: up to 100 per run, 500 rows a month).

Two ways to run it. Look at the tool's own schema first: when it takes `method`, `path`
and `body`, it is a request tool and the split below applies. When it takes the filters
directly (with `waitSecs`), it starts a run like `call-actor` does: the run limits apply
and rows are read with `get-dataset-items`.

- **The request tool** sends one HTTP request: `method: "POST"`, `path: "/"`, `body` = the
  filters below. The companies come back in the same response as `{ items, summary }`,
  with no run and no dataset. Up to **100 companies per request**. A `maxResults` above
  100 is lowered to 100 without an error, so set it to the number needed and say so when
  the list is cut at 100.
- **`call-actor`** with `actor: "b2bsearch/company-database-search"`, the same filters
  and `callOptions.maxTotalChargeUsd` starts a run: `maxResults` up to 50,000, rows in
  a dataset (`get-dataset-items`). Use it for more than 100 companies or when the user
  wants the dataset in the Apify Console.

The free count works the same either way: `previewOnly: true` in a request answers with
the number and charges nothing.

Price per 1,000 rows: $2 on the Free and Starter plans, $1.75 on Scale, $1.50 on
Business and up. Rows come largest first (`sort: employee_count_desc`).

Filters:

- `countries`, `countryGroups`, `excludeCountries`.
- `industries`: names in either wording or taxonomy ids; a sector covers everything
  under it. An unknown name fails the run before anything is charged and the error
  names the closest match.
- `hqLocations`: free-text match on the HQ address ("Berlin", "Texas").
- `employeesMin` / `employeesMax`. Companies with no recorded headcount are left out
  unless `includeCompaniesWithoutHeadcount: true`.
- `foundedFrom` / `foundedTo`.
- Funding: `hasFunding`, `fundingRounds` (the LAST recorded round, so "Seed" means
  "has not raised past seed"), `fundedAfter` / `fundedBefore` for a vintage,
  `fundingAmountMin` / `fundingAmountMax`.
- `companyDomains` (up to 50) to fetch specific companies.

Each row: name, domain, company page URL, industry, headcount, HQ, country, founding
year, last funding round with stage, amount and date. The HQ and the round also come as
flat columns for a spreadsheet or a CRM import: `hqLocality`, `hqRegion`,
`lastRoundType`, `lastRoundDate`, `lastRoundAmountUsd`. A filter the database cannot
apply is named in a free `filters_skipped` row, and `industries_read_as` shows how each
industry word was read: check both before trusting the count.

## Funded companies: `b2bsearch/funded-companies-finder` (via `call-actor`)

The same database and filters, set up for funding asks: `hasFunding` is on, and the
search turns on `fundingRounds` (`pre_seed`, `seed`, `angel`, `series_a` and later, as
the schema lists them), `fundingAmountMin` / `fundingAmountMax` in USD, `fundedAfter` /
`fundedBefore` (`YYYY-MM-DD`). All of them read the company's LAST recorded round, so
"seed-stage companies funded this year" is `fundingRounds: ["seed"]` plus `fundedAfter`.
`previewOnly: true` answers with the count, free. Rows carry the domain, the company
page and the round; investor names are not on the row. Same price as the company search.

Use it for "who raised recently" lists: a fresh round is the classic buying signal.

## Lookalikes: `b2bsearch/lookalike-company-finder` (via `call-actor`)

Input: `seedDomains` (up to 50), `maxPerSeed` (default 25), `sameCountry` and
`sameSize` (both on by default), or `countries` to look elsewhere. Every row says which
of industry, country and size band it matched on. $1.50 per 1,000 found ($1.35 on
Scale, $1.20 on Business and up); seeds that resolve to nothing are free.

Use it when the user says "more companies like these three customers".

## Firmographics for known domains: `b2bsearch/domain-to-company` (via `call-actor`)

Input: `domains`, bare or as any URL on the site. One company card per domain: name,
company page URL, headcount, industry, country, HQ, founding year, description, last
funding round. Misses are free. $6.50 per 1,000 companies found ($5.50 on Scale, $4.40
on Business and up).

## From companies to people

A company list is usually step one. Hand the domains to:

- `b2bsearch--domain-to-decision-makers` for founders, C-level, VPs and directors
  with the email that reaches them (see decision-makers-and-emails). A request takes up
  to 10 domains; a longer list goes through `call-actor`.
- `b2bsearch--people-database-search` with `companyDomains` for the wider staff.
- `b2bsearch--b2b-leads-finder` with `companyDomains` for staff with emails only (a
  request returns up to 25 leads; more through `call-actor`, see leads-with-emails).

<!-- actor-links:start -->
## Actor pages

- [LinkedIn Company Search Scraper](https://apify.com/b2bsearch/company-database-search)
- [Funded Startups Finder](https://apify.com/b2bsearch/funded-companies-finder)
- [Lookalike Company Finder](https://apify.com/b2bsearch/lookalike-company-finder)
- [Company Enrichment by Domain](https://apify.com/b2bsearch/domain-to-company)
- [LinkedIn Decision Maker Email Finder by Domain](https://apify.com/b2bsearch/domain-to-decision-makers)
- [LinkedIn People Search Scraper](https://apify.com/b2bsearch/people-database-search)
- [B2B Leads Finder & Scraper](https://apify.com/b2bsearch/b2b-leads-finder)
<!-- actor-links:end -->
