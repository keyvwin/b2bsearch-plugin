---
name: company-lists
description: Build company lists and look companies up with b2bsearch--company-database-search (filter companies by country, industry, HQ city, founding year, headcount and last funding round, with a free count first), b2bsearch--domain-to-company (company cards for domains the user already has) and b2bsearch--lookalike-company-finder (similar companies from seed domains). Use when the user wants target accounts, a recently funded companies list, lookalikes of their best customers, or company cards for a domain list
---

# Company lists

All three tools return company records only, never people

## Search by filters: `b2bsearch--company-database-search`

Always count first with `previewOnly: true`. It answers with the number of matching companies and costs nothing. Then run with `previewOnly: false` and `maxResults` set to what the user needs

This tool answers one HTTP request: `method: "POST"`, `path: "/"`, `body` = the filters below. The companies come back in the same response as `{ items, summary }`, with no run and no dataset. Up to 100 companies per request; a larger `maxResults` is lowered to 100 without an error, so say so when the list is cut at 100

Price per 1,000 rows: $2 on the Free and Starter Apify plans, $1.75 on Scale, $1.50 on Business and up. Rows come largest first

Filters:

- `countries`, `countryGroups`, `excludeCountries`
- `industries`: names in either wording or taxonomy ids; a sector covers everything under it. An unknown name fails before anything is charged and the error names the closest match
- `hqLocations`: free-text match on the HQ address ("Berlin", "Texas")
- `employeesMin` / `employeesMax`. Companies with no recorded headcount are left out unless `includeCompaniesWithoutHeadcount: true`
- `foundedFrom` / `foundedTo`
- Funding: `hasFunding`, `fundingRounds` (the LAST recorded round, so "seed" means "has not raised past seed"), `fundedAfter` / `fundedBefore` (`YYYY-MM-DD`), `fundingAmountMin` / `fundingAmountMax` in USD. "Seed-stage companies funded this year" is `fundingRounds: ["seed"]` plus `fundedAfter`
- `companyDomains` (up to 50) to fetch specific companies

Each row: name, domain, website, company page URL, industry, headcount, HQ city and region, country, founding year, and the last funding round with type, date and amount (`lastRoundType`, `lastRoundDate`, `lastRoundAmountUsd`). A filter the database cannot apply is named in a free note row: check it before trusting the count

## Company cards for known domains: `b2bsearch--domain-to-company`

This tool answers one HTTP request like the search: `method: "POST"`, `path: "/"`, `body: { "domains": [...] }`, bare domains or any URL on the site; the tool's own description lists how many domains a request takes. One card per domain: name, company page URL, headcount and range, industry, country, HQ, founding year, description, last funding round. Domains that match nothing are free. $6.50 per 1,000 companies found ($5.50 on Scale, $4.40 on Business and up)

Use it to enrich a CRM export or a list of sign-up domains with firmographics

## Lookalikes: `b2bsearch--lookalike-company-finder`

Input: `seedDomains` (up to 50), `maxPerSeed` (default 25), `sameCountry` and `sameSize` (both on by default), or `countries` to look elsewhere. Every row says which of industry, country and size band it matched on. This tool starts a run: read the rows with `get-dataset-items` when they are not in the answer. $1.50 per 1,000 found ($1.35 on Scale, $1.20 on Business and up); seeds that resolve to nothing are free

Use it when the user says "more companies like these three customers"

## Next step

A company list is usually step one. For a named person at one of these companies, find the work email with `b2bsearch--work-email-finder` (see work-emails)

## Actor pages

- [Company Search](https://apify.com/b2bsearch/company-database-search)
- [Company Enrichment by Domain](https://apify.com/b2bsearch/domain-to-company)
- [Lookalike Company Finder](https://apify.com/b2bsearch/lookalike-company-finder)
