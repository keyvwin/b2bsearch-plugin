---
name: decision-makers-and-emails
description: Find the people to contact at specific companies and the email or phone that reaches them. b2bsearch--domain-to-decision-makers gives founders, C-level, VPs and directors by website domain with an email; b2bsearch--work-email-finder finds a work address from a name and a domain with deliverability evidence. Through call-actor the same family covers reverse-email-lookup (email in, person out), name-to-profile (name plus domain in, profile out), profile-lookup and linkedin-email-finder (profile URL in, profile or email out), linkedin-to-phone, email-to-phone and name-to-phone (direct phone numbers), bulk-people-enrichment (a CSV of emails, profile URLs or names), company-employees (the full roster of a company) and new-hires-finder (who joined recently). Use for "who runs marketing at acme.com", "get me the email of Jane Smith at acme.com", "phone numbers for these people", "enrich this CSV", "who did they hire this quarter".
---

# Decision makers and emails

## Who to contact at a company: `b2bsearch--domain-to-decision-makers`

Input: `domains` (up to 500 per run, 10 per request; URLs are reduced to the
domain), `roles` (default `cxo`, `founder`, `vp`, `director`), `maxPerCompany` (default
10, maximum 100 in a run, 25 in a request), `titleKeywords` to keep only, say,
marketing or finance.

Two ways to run it. Look at the tool's own schema first: when it takes `method`, `path`
and `body`, it is a request tool and the split below applies. When it takes `domains`
and the other inputs directly (with `waitSecs`), it starts a run like `call-actor` does:
the run limits apply and rows are read with `get-dataset-items`.

- **The request tool** sends one HTTP request: `method: "POST"`, `path: "/"`, `body` = the input
  above. The people come back in the same response as `{ items, summary }`, with no run
  and no dataset. Up to **10 domains per request and 25 people per domain**, 250 people
  at most. More than 10 domains is refused with an error and nothing is charged; a
  `maxPerCompany` above 25 is lowered to 25 without an error.
- **`call-actor`** with `actor: "b2bsearch/domain-to-decision-makers"`, the same input
  and `callOptions.maxTotalChargeUsd` starts a run: up to 500 domains and 100 people per
  company, rows in a dataset (`get-dataset-items`).

Use the request tool for a handful of companies. Use `call-actor` for a list of more than 10
domains, for more than 25 people per company, or when the user wants the dataset in the
Apify Console.

Rows are ordered founder plus CEO first, then the rest of the C-level, VPs, directors,
so a small cap returns the top of the company. Each row: name, title, seniority,
profile URL, location, and `email` (work at the company, else personal, never a past
employer's). Domains with nobody on record come back as free rows.

Every row also carries, at no extra cost, the company card read by domain
(`companyIndustry`, `companyWebsite`, `companyLinkedinUrl`, `companyFounded`,
`companyCity`, `companyRegion`, `companyCountry`, `companyDescription`, `fundingStage`,
`lastFundingDate`, `lastFundingAmountUsd`) and the person's `connectionsCount`,
`totalExperienceYears`, `currentTenureYears`, `experience`, `education`,
`certifications`, `skills` and `about`. Rows with an email add the X, GitHub and
Facebook links. So one call answers "who are they, how long in the role, what does the
company do, did it raise" without a second lookup.

Price: $3.20 per 1,000 people found, plus $4.80 per 1,000 people delivered with an
email ($4.30 on Scale, $3.80 on Business and up). A person without an email costs
nothing extra, and `includeEmails: false` returns the rows without emails and without
that charge (`hasWorkEmail` and `hasPersonalEmail` still say what is on record, so the
user can decide whom to buy an email for). `maxPerCompany` is the spend cap per company.

## Work email from a name: `b2bsearch--work-email-finder`

Input: `lookups` as `[{ "domain": "acme.com", "full_name": "Jane Smith" }]` (or
`first_name` plus `last_name`), or a CSV in `csv` / `csvFile` with a domain column and a
name column, up to 1,000 rows. `verifyTopCandidate: true` checks the best candidate
against the mail domain and stamps `valid`, `invalid`, `catch-all` or `unknown` on the
row (billed separately per check).

Output: ranked candidates per person with the evidence behind each. Nothing found means
nothing charged. $8 per 1,000 names that produce candidates ($7.20 on Scale, $6.40 on
Business and up); a `verifyTopCandidate` check is $6 per 1,000 ($5.40, $4.80).

Use it when the person is known by name and the decision-makers tool did not list them.

## The rest of the family (via `call-actor`, Actor ids below)

Prices are per 1,000 rows found on the Free and Starter plans; the Scale and Business
plans pay less. Misses are always free.

| Actor | In | Out | Price per 1,000 |
|---|---|---|---|
| `b2bsearch/reverse-email-lookup` | `emails` | the person: name, title, employer, profile URL, career history; `contacts: true` adds their other emails, phones and social links | $6; $8 with `contacts` |
| `b2bsearch/email-to-linkedin` | `emails` | the profile URL and the career card, no contacts | $6 |
| `b2bsearch/name-to-profile` | `names` like `"Jane Smith, acme.com"`, or `companyDomain` for a whole list | profile URL and, unless `includeFullProfile` is off, the full career profile; namesakes come back as a free refusal | $3.20, plus $2 with the full profile; $8 with `contacts` |
| `b2bsearch/profile-lookup` | `profileUrls` (up to 1,000) | the full profile; `contacts: true` adds emails, phones, social links | $3.20; $8 with `contacts` |
| `b2bsearch/linkedin-email-finder` | `profileUrls` (up to 1,000) | the email that reaches the person today, with the full profile; `includePersonalEmails`, `includeProfilesWithoutEmail`, `includePhones`, `includeSocialLinks` are all off unless asked for | $10 per email found; no email, no charge |
| `b2bsearch/linkedin-to-phone`, `b2bsearch/email-to-phone`, `b2bsearch/name-to-phone` | `profileUrls`, `emails`, or `names` plus `companyDomain` (up to 20,000) | the direct phone number on record (not a switchboard), with the profile card | $18 per number found |
| `b2bsearch/social-handle-lookup` | `network` (`twitter`, `github` or `facebook`) and `handles` | the person behind the handle; `contacts: true` adds emails and phones | $3.20; $8 with `contacts` |
| `b2bsearch/bulk-people-enrichment` | `csv` with email, profile_url, full_name plus domain, github, twitter or facebook columns (up to 50,000 rows) | one enriched row per input row, resolved by the strongest key | $3.20; $8 with `contacts` |
| `b2bsearch/company-employees` | `companies` (domains), `roles`, `titleContains`, `profileDetail` roster / profile / contacts | the staff list of a company; every row names its employer (`companyName`, `companyDomain`, `companyIndustry`, `companyEmployeeCount`) | $2.25 roster, $6 profile, $9 contacts |
| `b2bsearch/new-hires-finder` | `companyDomains` (up to 50), `sinceMonths` (default 6), `seniority`, `departments`, `jobTitles` | who joined, with start month, the employer they came from, the career card and, unless `includeEmails` is off, the email at the new employer or a personal one | $3.20, plus $3.60 per email found |

Phones and social links are paid add-ons on the rows that carry contacts
(`reverse-email-lookup`, `name-to-profile`, `profile-lookup`, `bulk-people-enrichment`
and `company-employees`, each with its contacts option on): about $10 per 1,000 people
who have a direct phone and $3 per 1,000 who have a social link, charged only when
found. `includePhones` and `includeSocialLinks` are on unless turned off there, so set
them to `false` when the user asked only for emails; the row then says `phoneOnRecord`
or `socialLinksOnRecord` instead.

All of them: `compact: true` returns 2 KB rows where the schema has it, `mustHave`
delivers and charges only rows that have what you need. The price in each Actor's
description applies if it differs; `fetch-actor-details` returns the input schema when
a field is unclear.

Older ids still run but are no longer developed. Use the current one instead:

| Old id | Use |
|---|---|
| `company-email-format-finder`, `github-to-email` | `work-email-finder` |
| `waterfall-lead-enrichment` | `bulk-people-enrichment` |
| `email-to-company` | `reverse-email-lookup`, or `domain-to-company` for the company card |
| `linkedin-phone-lookup` | `linkedin-to-phone` |
| `twitter-to-email`, `twitter-to-linkedin`, `facebook-to-linkedin`, `facebook-to-phone` | `social-handle-lookup` |

## Rules

- Prefer the decision-makers tool over a roster when the ask is "who do I talk to".
- One request or run per list, not one per domain: all these tools take lists. A list of
  more than 10 domains is one `call-actor` run, not a string of requests (an
  account may have two requests open at a time, one on the Free plan; more get a 429).
- Tell the user whether each email is a work or a personal address; `emailType` or the
  field name says which.
- B2B use only. Do not look up a private individual who is not acting for a company.

<!-- actor-links:start -->
## Actor pages

- [LinkedIn Decision Maker Email Finder by Domain](https://apify.com/b2bsearch/domain-to-decision-makers)
- [Work Email Finder by Name & Domain](https://apify.com/b2bsearch/work-email-finder)
- [Reverse Email Lookup](https://apify.com/b2bsearch/reverse-email-lookup)
- [Email to LinkedIn Profile Finder](https://apify.com/b2bsearch/email-to-linkedin)
- [LinkedIn Profile URL Finder by Name & Company Domain](https://apify.com/b2bsearch/name-to-profile)
- [LinkedIn Profile Scraper](https://apify.com/b2bsearch/profile-lookup)
- [LinkedIn Email Finder](https://apify.com/b2bsearch/linkedin-email-finder)
- [LinkedIn Phone Number Finder](https://apify.com/b2bsearch/linkedin-to-phone)
- [Email to Phone Number Finder](https://apify.com/b2bsearch/email-to-phone)
- [Phone Number Finder by Name & Company](https://apify.com/b2bsearch/name-to-phone)
- [GitHub, X & Facebook Handle to LinkedIn Profile Finder](https://apify.com/b2bsearch/social-handle-lookup)
- [Bulk LinkedIn Profile Scraper & Email Enrichment](https://apify.com/b2bsearch/bulk-people-enrichment)
<!-- actor-links:end -->
