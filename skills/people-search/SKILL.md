---
name: people-search
description: People search and ICP sizing for B2B prospecting, with the b2bsearch--people-database-search tool. Filters are job title, seniority, employer, company size, industry, past employer, city and tenure; counts and market breakdowns are free and rows are paid per person. Use for "CTOs at fintechs in Germany", "ops leaders who left Stripe after 2023", "fractional CFOs in the UK", "how many people match our ICP", "TAM for this persona", "which countries have the most heads of RevOps", "everyone currently at these companies" (set companyDomains). For a list with an email on every row use leads-with-emails.
---

# People search

One tool, three modes. Always start with the free one.

| mode | What comes back | Cost |
|---|---|---|
| `count` | how many people match (`_total`) | free |
| `market` | the segment's shape: countries, seniority, employer size and industry, career start year, top titles, top employers | free |
| `people` | the rows | per person delivered |

Row tiers (`profileDetail`), charged per person and never per search:

| tier | Carries | Price per 1,000 (Free and Starter / Scale / Business and up) |
|---|---|---|
| `row` | name, title, employer, location, email flags | $2 / $1.80 / $1.40 |
| `profile` | full career profile, no contacts | $6 / $5.10 / $3.90 |
| `contacts` | profile plus emails, phones, social links | $10.50 / $9.15 / $7.50 |

On the `contacts` tier `includePhones` and `includeSocialLinks` are on unless turned
off. Off, the row leaves the field out and says `phoneOnRecord` or `socialLinksOnRecord`
instead. The price in the tool description is the one that applies if it differs from
this table.

When the tool is a request tool (its schema takes `method`, `path` and `body`), send the
input as `body`: `count` and `market` stay free, and `people` returns up to 25 rows per
request. A bigger list, or a rerun with `excludeDatasets`, goes through `call-actor` with
`b2bsearch/people-database-search` and the same input (prospecting-playbook, Request or run)

## Workflow

1. Translate the ask into filters. Keep the list of title words short (at most 10) and
   add `seniority` so every spelling of a level is caught: `cxo`, `vp`, `director`,
   `manager`, `founder`, `other`, and the title-tag levels `owner`, `head`, `partner`,
   `senior`, `entry`, `intern`. With any of the last six chosen, every level is matched
   by its title tags and `other` cannot be added. Add `departments` for the function
   (`sales`, `marketing`, `engineering`, `finance`, `hr`, `operations`, `product`, `it`,
   `legal`, `customer_success` and 20 more in the schema): "VP of sales" is `seniority`
   `vp` plus `departments` `sales`, with no title words at all.
2. Run `mode: "count"`. Show the number to the user.
3. If the segment is large or vague, run `mode: "market"` and read the top titles and
   employers: that is where wrong-fit people show up (a "head of sales" list full of
   car dealership staff means an industry filter is missing).
4. Only then run `mode: "people"` with `maxResults` set to the number the user wants.
   Default is 500, which is more than most asks. On the Free Apify plan a run started
   by an agent returns up to 25 people and the account has 500 free rows a month.
5. Read the result with `get-dataset-items`. Pass `compact: true` on the run for
   2 KB rows instead of 10 KB.

## Filters worth knowing

- `countries` (two-letter codes) and `countryGroups` (`eu`, `dach`, `nordics`,
  `benelux`, `latam`, `mena`, `gcc`...). Leave both empty to search every country.
- `titleKeywords` match the current title; `headlineKeywords` match what people say
  they do. `titleMatch: "word"` stops "cto" from hitting "director". A title the
  database does not know is not searched, and a free `titles_not_searched` row names it:
  reword it or use `seniority` plus `departments`.
- `excludeTitleKeywords` and `excludeHeadlineKeywords` drop the wrong fits ("assistant",
  "student", "recruiter"); `pastTitleKeywords` finds people by a job they held before.
- `companyDomains` keeps only people at those employers: this is how you pull the
  staff of a known company. `excludeCompanyDomains` drops customers and competitors.
- `employeeCountMin` / `employeeCountMax` filter by employer size. About half the
  companies on file have no headcount; `includeUnknownEmployerSize: true` keeps them
  (useful when small companies matter).
- `pastEmployerDomains` plus `leftPastEmployerAfterYear`: alumni of a competitor or a
  former customer. Roughly a third of past-employer matches never left (internal
  promotion closes a position); the default excludes them.
- `currentRoleStartedAfterYear` or `currentRoleStartedAfterDate`: recent job changers.
  `currentRoleStartedBeforeYear`: tenure.
- `onlyBetweenJobs: true`: people with no current position on record.
- `mustHave`: deliver and charge only people who have, for example, `personal_email`
  or `work_email`. The rest are skipped free and counted in one note row. Phone,
  social profiles and "work email at the current employer" need the `contacts` tier.
- `maxPerCompany`: stops one large employer from filling the list.
- `excludeDatasets`: datasets of earlier runs; nobody in them is delivered or charged
  again. Use it for weekly reruns.
- `segments`: compare up to 10 variants in one free count or market run, for example
  the same title across five countries.

## Reading the rows

Every row has `personId`, `fullName`, `title`, `companyName`, `companyDomain`,
`location`, email flags on the `row` tier, and on the paid tiers the career history,
education, skills and (contacts tier) `emails`, `phones`, social links. Every tier also
carries the employer as flat columns when on record: `companyIndustry`,
`companyEmployeeCount`, `companyWebsite`, `companyLinkedinUrl`, `companyFounded`,
`companyCity`, `companyCountry`, `fundingStage`, `lastFundingDate`. Use them to sort or
qualify the list without a second company lookup. A `_note` row at
the end says what was skipped and why. `_freshness` and `updatedAt` say how old the
record is; `updatedAfter` filters on it.

## Related Actors (via `call-actor`)

| Actor id | Use | Price per 1,000 |
|---|---|---|
| `b2bsearch/sales-navigator-search` | paste a saved Sales Navigator people-search URL; the filters are read from it, `mode: "count"` is free | same three tiers as above |
| `b2bsearch/former-employees-finder` | alumni of `companyDomains` with where they work now; `previewOnly` (on by default) counts free | about $2 (charged $0.10 per page of up to 50 people per company) |
| `b2bsearch/company-employees` | the staff of `companies`, by `roles` or `titleContains` | see decision-makers-and-emails |

## Do not

- Do not run `people` before `count`. A wrong filter costs real money per row.
- Do not pay for `contacts` when the user only needs names and titles.
- Do not use this tool to find job candidates for recruiting or to look up a named
  private individual; it is a B2B tool.

<!-- actor-links:start -->
## Actor pages

- [LinkedIn People Search Scraper](https://apify.com/b2bsearch/people-database-search)
- [LinkedIn Sales Navigator Scraper with Emails](https://apify.com/b2bsearch/sales-navigator-search)
- [Former Employees Finder](https://apify.com/b2bsearch/former-employees-finder)
- [LinkedIn Company Employees Scraper](https://apify.com/b2bsearch/company-employees)
<!-- actor-links:end -->
