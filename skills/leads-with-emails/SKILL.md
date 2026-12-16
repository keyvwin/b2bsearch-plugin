---
name: leads-with-emails
description: B2B lead generation with a live email on every row, with the b2bsearch--b2b-leads-finder tool. Job title, seniority, country, industry and company size in, an outreach-ready lead list out; people without an email are skipped free. Use for "find me leads", "200 VPs of sales at US SaaS companies with emails", "a cold email list for our campaign", "leads for Instantly, Smartlead, HubSpot or Pipedrive" (as a CSV to import), "run my Apollo search without an Apollo seat" (paste the Apollo URL), or leads with verified mobile numbers. For sizing a market or pulling people without contacts use people-search instead.
---

# Leads with emails

`b2bsearch--b2b-leads-finder` returns only people who have an email on record. The
address is at the current employer when there is one, otherwise a personal mailbox.
Addresses at earlier employers never count. Each lead also carries the professional
profile URL and the X, GitHub and Facebook links on record.

Price per 1,000 leads delivered: $3 on the Free Apify plan, $2.50 on Starter, $2 on
Scale, $1.50 on Business and up. A mobile number, when asked for and found, adds $5 /
$4 / $3.50 / $3 per 1,000. Social links are free until 25 Dec 2026, then $1.50 /
$1.25 / $1 / $0.75 per 1,000 leads that have one. People without an email are skipped free. Free plan: up to 25 leads per run when an agent starts it (100 from the Apify
Console), 500 rows a month per account. The tool description's price applies if it differs.

## Two ways to run it

Look at the tool's own schema first. When `b2bsearch--b2b-leads-finder` takes `method`,
`path` and `body`, it is a request tool and the split below applies. When it takes the
inputs below directly (with `waitSecs`), it starts a run like `call-actor` does: pass
the inputs as arguments, no 25-lead cap applies, and rows are read with
`get-dataset-items`.

- **The request tool** sends one HTTP request: `method: "POST"`,
  `path: "/"`, `body` = the inputs below. The leads come back in the same response as
  `{ items, summary }`, with no run and no dataset. Up to **25 leads per request**.
- **`call-actor`** with `actor: "b2bsearch/b2b-leads-finder"` and the same inputs starts
  a run: up to 10,000 leads, delivered into a dataset.

Use the request tool for a sample or a list of 25 or fewer. Use `call-actor` for more than 25
leads, for a rerun with `excludeDatasets`, or when the user wants the dataset in the
Apify Console.

## Workflow

1. Size the segment first, free: `previewOnly: true` on `b2bsearch--b2b-leads-finder`
   answers one row with the number of people who match the filters and charges nothing,
   as does `b2bsearch--people-database-search` in `mode: "count"`. Leads with an email
   are a fraction of that count, usually a third to a half, so expect fewer rows than
   the count.
2. Pick the way from the number the user needs. 25 or fewer: the request tool, with
   `maxResults` set to that number. More than 25: `call-actor` with `maxResults` set to
   it (default 100, maximum 10,000) and `callOptions.maxTotalChargeUsd`. `maxResults` is
   the spend cap either way.
3. Request: read the leads from `items` and the counts from `summary` (`found`,
   `charged`, `stopped`, `costUsd`). When `summary.hasMore` is true, `summary.next` holds
   the `excludePersonIds` for the next page, so nobody is bought twice. The same request
   sent again within ten minutes gets the first answer and is not charged again. Run:
   read rows with `get-dataset-items`.

A request does not refuse a `maxResults` above 25: it lowers it to 25 and answers. Never
ask it for more and then present 25 leads as the whole list; say that the rest needs a
run.

## Inputs

- `jobTitles` (up to 10) plus `seniority`: `cxo`, `vp`, `director`, `manager`,
  `founder`, `other`, and the title-tag levels `owner`, `head`, `partner`, `senior`,
  `entry`, `intern` (with any of these six chosen, `other` cannot be added).
  `excludeJobTitles` drops junior, assistant, intern.
- `departments`: the function the person works in (`sales`, `marketing`, `engineering`,
  `finance`, `hr`, `operations`, `product`, `it`, `customer_success` and more in the
  schema). `seniority` `vp` plus `departments` `sales` is every VP of sales, whatever
  the title says.
- `countries`, `countryGroups`, `cities`, `companyHqCountries` (people anywhere who
  work for a company headquartered there).
- `industries` (names in either wording), `companySizeMin` / `companySizeMax`,
  `keywords` for headline words ("revops", "shopify"), `excludeKeywords` to drop
  people whose headline has a word (up to 10: "student", "freelance", "retired").
- `companyDomains` for account-based lists (up to 1,000 domains);
  `excludeCompanyDomains` for customers, competitors and your own company;
  `pastCompanyDomains` for alumni.
- `emailType`: `any` (default), `work` (current-employer address only, fewer leads),
  `personal`.
- `includePhones: true` adds the verified mobile number on record (US-centric, about
  one in four US decision makers), charged only on leads that have one. Left off, the
  row says `phoneOnRecord` so the user can see how many numbers a second pass would add.
- `includeSocialLinks` (on unless turned off) puts the X, GitHub and Facebook links on
  the row: free until 25 Dec 2026, then charged only on leads that have one. Off, the
  row says `socialLinksOnRecord`.
- `maxPerCompany` to spread the list across accounts (in a request, at most 25).
- `excludeDatasets` with earlier runs so a weekly rerun delivers only new people. Runs
  only: a request cannot read the user's datasets and refuses it with an error, so
  a rerun that skips earlier people goes through `call-actor`.
- `apolloUrl`: paste a people-search URL from the Apollo app and the titles,
  seniority, locations, sizes, industries, keywords and domains are read from it.

## Output

Rows carry `fullName`, `title`, `seniority`, `companyName`, `companyDomain`, `email`,
`emailType` (work or personal), profile URL, social links, `phone` when requested, and
`_freshness`. At the same price each lead also carries, when on record:

- the person: `positionStartYear`, `currentTenureYears`, `firstPositionYear`,
  `totalExperienceYears`, `connectionsCount`, `languages`;
- the employer: `companyWebsite`, `companyLinkedinUrl`, `companyFounded`,
  `companyCity`, `companyRegion`, `companyCountry`, `companyDescription`;
- its funding: `fundingStage`, `lastFundingDate`, `lastFundingAmountUsd`.

That is enough to segment the list (new in role, recently funded, small team) and to
write a first line without another lookup. A `_note` row summarises what was skipped
(it is one of the `items` in a request's response, one of the dataset rows in a run).

## Sibling Actors (via `call-actor`)

| Actor id | Use |
|---|---|
| `b2bsearch/b2b-leads-with-phones` | the same inputs, but every lead has a verified mobile number (`phoneRequired`, on unless turned off): the list for a calling team. Lead and phone prices as above |
| `b2bsearch/full-icp-search` | one input for the whole ICP: companies by size, industry, funding or open jobs, then the people in them (`peoplePerCompany`, default 3), with a free `previewOnly` count. Per 1,000: company $2, lead with an email $3, person without one $1, job $1.60 on the Free plan, less on paid plans |

## Rules

- Say in the reply which emails are personal and which are work addresses; the user's
  outreach rules may differ for each.
- Do not promise deliverability: the address is on record and live as of its
  `_freshness` date; it is not re-verified at request time.
- B2B outbound only. Not for consumer lists or for contacting a named private person.

<!-- actor-links:start -->
## Actor pages

- [B2B Leads Finder & Scraper](https://apify.com/b2bsearch/b2b-leads-finder)
- [LinkedIn People Search Scraper](https://apify.com/b2bsearch/people-database-search)
- [Leads Scraper with Mobile Numbers & Emails](https://apify.com/b2bsearch/b2b-leads-with-phones)
- [Full ICP Search](https://apify.com/b2bsearch/full-icp-search)
<!-- actor-links:end -->
