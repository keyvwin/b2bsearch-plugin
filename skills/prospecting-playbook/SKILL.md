---
name: prospecting-playbook
description: Start here for B2B prospecting, lead generation, account research or market sizing with the b2bsearch tools ("find me leads", "build a prospect list", "who should we sell to", "how many X are there in Y", "decision makers at these companies", "companies hiring for Z", "enrich our HubSpot contacts"). Routes the ask to the right tool, insists on the free count before any paid rows, sets the spend cap, tells a one-request tool (with its caps) from a tool that starts a run with a dataset, and names the Actor ids for the long tail reachable through call-actor. Read it before calling any b2bsearch tool for the first time in a conversation.
---

# Prospecting playbook

b2bsearch is a set of Actors on Apify that read one people and company database: 1B+
professional profiles, 115M companies, 50M+ job postings. Every tool charges per row
delivered and nothing per search; sizing a segment is free. The user pays Apify; on the
Free Apify plan each run returns up to 100 rows (25 on people and leads searches started by
an agent) and the account has 500 free rows a month per Actor. A paid plan lifts the limits.

## 1. Scope

In scope: B2B sales and outbound, account research, partnerships, investor and market
research, hiring activity used as a signal about a company.

Out of scope: finding candidates to hire, helping someone find a job, consumer lists,
anything about a named private individual who is not acting for a company. If the ask
is ambiguous ("people in Berlin"), ask what it is for before running anything.

## 2. The ladder: count, shape, rows

1. Write the filters down and show them to the user in one line.
2. Run the free sizing call:
   - people: `b2bsearch--people-database-search` with `mode: "count"` (add
     `mode: "market"` for the breakdown);
   - companies: `b2bsearch--company-database-search` with `previewOnly: true`;
   - jobs: `b2bsearch--linkedin-job-search-api` with `previewOnly: true`.
3. Say the number and the price of the rows the user asked for. Wait for a yes when
   the run would cost more than a few dollars.
4. Run for rows with the cap set: `maxResults` or `limit` or `maxPerCompany`. The
   default caps are generous; set them to the number the user actually needs. Check
   the number against "Request or run" below to choose between the tool and `call-actor`.
5. Read the rows: from the response of a request, with `get-dataset-items` (`limit`,
   `fields`, `clean: true`) after a run.

A list built without step 2 costs money to discover it targeted the wrong people.

## 3. Which tool

| The ask | Tool |
|---|---|
| People by title, seniority, employer, size, industry, past employer, tenure | `b2bsearch--people-database-search` |
| People with an email on every row, for outbound | `b2bsearch--b2b-leads-finder` |
| Companies by country, industry, size, founding year, funding | `b2bsearch--company-database-search` |
| Founders, C-level, VPs, directors at given domains, with email | `b2bsearch--domain-to-decision-makers` |
| Work email for a known name at a known company | `b2bsearch--work-email-finder` |
| Job postings as a signal; who is hiring; postings that mention a technology | `b2bsearch--linkedin-job-search-api` |
| Store owners on Shopify or WooCommerce; angel investors, VC partners, funds | `call-actor`, see audience-lists |
| Records in HubSpot, Salesforce, Pipedrive or Attio to fill, dedupe or check for job changes | see crm-enrichment |
| Phone numbers, profiles or emails for people the user already has | `call-actor`, see decision-makers-and-emails |

### Request or run

Five of these tools can answer in one HTTP request instead of starting a run. The
tool's own schema says which it is. A request tool takes `method`, `path`, `query` and
`body`. A run tool takes the Actor's input fields directly, with `waitSecs`: treat it
like every other tool here, the caps below do not apply to it.

A request returns the rows in the response as `{ items, summary }`, with no dataset,
and is capped:

| Tool | Per request |
|---|---|
| `b2bsearch--b2b-leads-finder` | up to 25 leads |
| `b2bsearch--company-database-search` | up to 100 companies |
| `b2bsearch--domain-to-decision-makers` | up to 10 domains and 25 people per domain (250 at most) |
| `b2bsearch--people-database-search` | up to 25 people; `count` and `market` stay free, with at most 3 segments and 10 countries per market segment |
| `b2bsearch--linkedin-job-search-api` | up to 25 jobs, or 3 when `decisionMakers` or `recruiters` is on (at most 10 of each per employer) |

Call a request tool with `method: "POST"`, `path: "/"` and the Actor's input fields as `body`
(`fetch-actor-details` with `output: { serverInterface: true }` lists the operations).
Use a request for a small ask inside those numbers. Use `call-actor` with the Actor id
(`b2bsearch/<name>`) and the same input for a bigger list, a repeat search with
`excludeDatasets`, or anything that needs a dataset. A request behaves differently
from a run in four ways:

- A `maxResults` or `maxPerCompany` above the cap is lowered to it without an error.
  Read `summary.found` and never assume the list is as long as you asked for.
- More than 10 domains, `excludeDatasets` or `newJobsOnly` is refused with an error and
  nothing is charged. A request cannot read the datasets in the user's account.
- An account may have two requests open at a time (one on the Free plan); more get a
  429 with a `Retry-After`. Send one request per list. A list too long for one request
  is one `call-actor` run, not a loop of requests.
- It has no `callOptions.maxTotalChargeUsd`: its spend is capped by the numbers above.

The other tools (`b2bsearch--people-database-search`, `b2bsearch--work-email-finder`,
`b2bsearch--linkedin-job-search-api`) and `call-actor` start a run as before.

The long tail runs through `call-actor` with `actor` set to the id and `input` as the
Actor expects. `fetch-actor-details` with `output: { inputSchema: true }` returns the
schema when a field is unclear.

| Actor id | Use |
|---|---|
| `b2bsearch/company-employees` | the whole roster of a company by domain |
| `b2bsearch/new-hires-finder` | who joined a company in the last N months |
| `b2bsearch/lookalike-company-finder` | companies similar to seed domains |
| `b2bsearch/domain-to-company` | firmographics for a list of domains |
| `b2bsearch/reverse-email-lookup` | email in, person out |
| `b2bsearch/name-to-profile` | name plus domain in, profile out |
| `b2bsearch/bulk-people-enrichment` | a CSV of emails, profile URLs or names |
| `b2bsearch/hiring-companies-finder` | employers behind a job search, with hiring pace |
| `b2bsearch/linkedin-email-finder` | email for a list of profile URLs |
| `b2bsearch/profile-lookup` | full profile for a list of profile URLs |
| `b2bsearch/linkedin-to-phone`, `b2bsearch/email-to-phone`, `b2bsearch/name-to-phone` | direct phone numbers for people the user already has |
| `b2bsearch/social-handle-lookup` | the person behind an X, GitHub or Facebook handle |
| `b2bsearch/sales-navigator-search` | run a saved Sales Navigator search URL |
| `b2bsearch/former-employees-finder` | alumni of a company and where they work now |
| `b2bsearch/b2b-leads-with-phones` | leads with an email and a verified mobile on every row |
| `b2bsearch/full-icp-search` | companies, then the people in them, from one ICP input |
| `b2bsearch/funded-companies-finder` | companies by stage, amount and date of their last round |
| `b2bsearch/shopify-store-owner-leads` | owners and marketing leads of Shopify and WooCommerce stores (see audience-lists) |
| `b2bsearch/angel-investor-database` | angels, VC partners and funds by sector and stage (see audience-lists) |

`callOptions.maxTotalChargeUsd` on `call-actor` is a hard spend cap for the run.

## 4. How the answer comes back

A request tool (see "Request or run") answers in the same call. `items` holds
the rows, as a run would put them in a dataset. `summary` holds `found`, `misses`,
`previews`, `errors`, `charged` (events billed, by name and count) and `message`, and
`stopped`: `completed`, or why it ended early (`time_limit`, `free_plan_limit`, ...). A
reply that comes back cut off ("the start of a longer body") held more than one request
can carry: ask for fewer rows or use `call-actor`.

Every other tool call, and `call-actor`, starts a run and returns the run summary:
status, `datasetId`, item count, the field list.
With the default `waitSecs` (30) most runs finish inside the call; a large run returns
`RUNNING` with a `nextStep`, poll it with `get-actor-run`. Then fetch rows with
`get-dataset-items`. Ask for `compact: true` on people tools (2 KB per person instead of
10 KB) and use `fields` to project only what the answer needs.

Rows that were skipped (no email, over the per-company cap, already delivered in an
earlier dataset) are counted in a single `_note` row (in `items` for a request); read
it, it explains the gap between the count and the delivery.

## 5. Keeping lists clean

- `excludeCompanyDomains`: customers, competitors, the user's own company.
- `excludeDatasets`: earlier runs; nobody in them is delivered or charged again. Runs
  only: a repeat search that skips earlier people goes through `call-actor`.
- `maxPerCompany`: no single employer fills the list.
- `mustHave`: deliver and charge only rows with what the user needs (an email, a
  phone), the rest are skipped free.
- `updatedAfter`: leave out stale records when freshness matters.
- `seniority` plus `departments` instead of long title lists: the level and the
  function are read from the title in any wording or language (see people-search).

### Paid add-ons are switches

Several tools add a field to the row and charge for it only when it is found: emails
(`includeEmails` on `domain-to-decision-makers` and `new-hires-finder`), direct phones
(`includePhones`) and social links (`includeSocialLinks`). Some are on unless turned
off. Before a paid run, read the switches in the tool's schema and turn off what the
user did not ask for. A row with a switch off still says what is on record
(`hasWorkEmail`, `phoneOnRecord`, `socialLinksOnRecord`), so the user can buy that field
later for the rows that have it.

## 6. Reporting to the user

Give the count, the number delivered, what was skipped and why, the price actually
charged (the run summary carries it; a request's `summary.charged` lists the events
billed, to multiply by the per-row price), and for a run the dataset id so the user can
open the rows in Apify Console or export CSV and Excel from there. A request leaves no
dataset: if the user wants one, say so and offer the same search through `call-actor`.
When the answer is cut at a request cap, say how many rows the cap allowed and that
more needs a run. Label emails as work or personal.
Never claim an address was verified unless a verification field says so.

<!-- actor-links:start -->
## Actor pages

- [LinkedIn People Search Scraper](https://apify.com/b2bsearch/people-database-search)
- [LinkedIn Company Search Scraper](https://apify.com/b2bsearch/company-database-search)
- [LinkedIn Jobs Database API](https://apify.com/b2bsearch/linkedin-job-search-api)
- [B2B Leads Finder & Scraper](https://apify.com/b2bsearch/b2b-leads-finder)
- [LinkedIn Decision Maker Email Finder by Domain](https://apify.com/b2bsearch/domain-to-decision-makers)
- [Work Email Finder by Name & Domain](https://apify.com/b2bsearch/work-email-finder)
- [LinkedIn Company Employees Scraper](https://apify.com/b2bsearch/company-employees)
- [LinkedIn New Hires & Job Change Monitor](https://apify.com/b2bsearch/new-hires-finder)
- [Lookalike Company Finder](https://apify.com/b2bsearch/lookalike-company-finder)
- [Company Enrichment by Domain](https://apify.com/b2bsearch/domain-to-company)
- [Reverse Email Lookup](https://apify.com/b2bsearch/reverse-email-lookup)
- [LinkedIn Profile URL Finder by Name & Company Domain](https://apify.com/b2bsearch/name-to-profile)
<!-- actor-links:end -->
