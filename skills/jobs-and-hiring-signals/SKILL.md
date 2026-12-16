---
name: jobs-and-hiring-signals
description: Hiring signals and job postings as buying intent for B2B sales. b2bsearch--linkedin-job-search-api searches 50M+ postings by title, description keywords, technology, employer size, industry, seniority, salary and applicants, expired jobs included, with a free preview and breakdowns; b2bsearch/hiring-companies-finder (through call-actor) lists the employers behind a search, most open postings first, with hiring pace and the people to contact. Use for "which companies are hiring SDRs", "who is growing a data team", "companies that mention HubSpot or Snowflake in job ads", "how many jobs match this search", "decision makers at companies that are hiring", "tech stack from job postings". Not for finding a job or a candidate.
---

# Jobs and hiring signals

A company hiring three SDRs is buying sales tooling; a company hiring a Kubernetes
engineer runs Kubernetes. Postings are a signal about the employer, and that is how
this skill uses them.

## Search postings: `b2bsearch--linkedin-job-search-api`

Always run `previewOnly: true` first: it returns how many jobs match and the breakdown
by country, seniority, employment type, industry, top employers, titles and cities, at no
charge. Then run with `previewOnly: false` and `limit` set to what the user needs
(default 100; 0 means up to 10,000). `limit` is the spend cap.

When the tool is a request tool (its schema takes `method`, `path` and `body`), one call
returns up to 25 jobs, or 10 jobs when `decisionMakers` or `recruiters` is on, and a
higher `limit` is lowered without an error. The preview stays free. For more jobs, or
for `newJobsOnly`, use `call-actor` with `b2bsearch/linkedin-job-search-api` and the
same input

Inputs:

- `titleSearch`: one query per line, whole words, boolean allowed:
  `(backend OR platform) engineer NOT intern`. `titleExclusionSearch` for words the
  title must not contain.
- `descriptionSearch`: the technology or the tool ("kubernetes", "HubSpot"); needs a
  country with a time range, or an employer list. `descriptionExclusionSearch` too.
- `locationSearch`: countries by name or code, US states, cities. A search needs a
  country unless it names employers.
- `timeRange`: `24h`, `7d` (default), `30d`, `90d`, `6m`. `datePostedAfter` for syncs.
- Employers: `organizationSlugFilter` (page slug, URL, domain or id, up to 100; an
  employer list alone is a complete search), `organizationSearch` (name match),
  `organizationEmployeesGte` / `organizationEmployeesLte`, `organizationSizeFilter`.
- `removeAgency: true` drops staffing firms and job boards.
- `seniorityFilter`, `employmentTypeFilter`, `industryFilter`, `hasSalary`,
  `salaryMin`, `maxApplicants` ("Under 25" is the closest thing to few applicants),
  `recruiterOnly` (postings that name the recruiter, about one in nine).
- `status: "expired"` with `expiredAfter` is the feed of what closed since a date.
- `employerHiring: true` adds, free, the employer's open postings now, postings in the
  last 7, 30 and 90 days and its top titles: the hiring-pace signal.
- `decisionMakers: true` adds, after each job, the employer's founders, C-level, VPs
  and directors as separate rows (`decisionMakersPerCompany`, default 3;
  `decisionMakerRoles` and `decisionMakerTitleKeywords` narrow them).
- `decisionMakersByFunction: true` keeps the leaders of the job's own department
  instead, read from the posting's title: a sales posting brings the CRO and the VP of
  sales, an engineering posting the CTO and the engineering heads. Each row says the
  department in `matchedFunction`. This is the person who feels the open role, so
  prefer it when the user will write to them about that role.
- `recruiters: true` adds the recruiters and talent partners on the employer's own
  staff as separate rows (`_type: recruiter`, `recruitersPerCompany`, default 3), each
  employer once per run. The posting itself names a recruiter on about one row in nine;
  this finds them at the others.
- `compact: true` cuts the description to 300 characters for context-limited agents.

Each job row also carries the employer card, free: `companyWebsite`, `companyFounded`,
`companyCity`, `companyRegion`, `companyDescription`, `fundingStage`, `lastFundingDate`,
`lastFundingAmountUsd`. "Hiring and recently funded" is a filter on the rows, not a
second lookup.

Price per 1,000 jobs delivered: $1.60 on the Free and Starter plans, $1.40 on Scale,
$1.20 on Business and up. Decision makers and recruiters are $3.20 per 1,000 people
found; employers with none come back as free `no_decision_makers` rows. The price in
the tool description applies if it differs.

## Employers behind a search: `b2bsearch/hiring-companies-finder` (via `call-actor`)

Input: `jobTitles` (boolean allowed), `locations` (at least one country),
`maxCompanies` (default 25; 0 means up to 2,000), `postedLimit` (`week`, `month`,
`3months`), `previewOnly` for a free count, `excludeAgencies` (on by default). The
people to contact come from the same three switches as on the jobs tool:
`decisionMakers`, `decisionMakersByFunction` (the department is read from your
`jobTitles`) and `recruiters`, each capped per company (default 3, up to 25).

Output: one row per employer, most matching postings first, with the company card
(site, founding year, city, description, funding stage and last round), its hiring pace
over 7, 30 and 90 days, levels and top titles, then the people rows
(`_type: decision_maker` or `recruiter`, with `hasWorkEmail` / `hasPersonalEmail`).

Price per 1,000 employers: $2.40 on the Free and Starter plans, $2.10 on Scale, $1.80 on
Business and up; people rows are $3.20 per 1,000. The window is the last 180 days.

To get emails for those people, pass the employers' domains to
`b2bsearch--domain-to-decision-makers` (see decision-makers-and-emails).

Use it when the user wants a list of companies, not of jobs. Use the jobs tool when
the posting text itself matters.

## Rules

- Report the data date the row carries; the database is reloaded after each update.
- A posting is evidence that a role is open, not that a budget exists for your product;
  say so when the user plans outreach on it.
- Not for job seekers looking for openings to apply to; the plugin's purpose is B2B
  research.

<!-- actor-links:start -->
## Actor pages

- [LinkedIn Jobs Database API](https://apify.com/b2bsearch/linkedin-job-search-api)
- [Companies Hiring Now](https://apify.com/b2bsearch/hiring-companies-finder)
- [LinkedIn Decision Maker Email Finder by Domain](https://apify.com/b2bsearch/domain-to-decision-makers)
<!-- actor-links:end -->
