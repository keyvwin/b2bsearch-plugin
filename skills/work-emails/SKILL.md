---
name: work-emails
description: Find the work email of a named person at a company domain with b2bsearch--work-email-finder, ranked candidates with the evidence behind each and an optional mail-server check. Use when the user knows who they want to reach (name plus the company's domain) and needs a work address for B2B outreach or a CRM record
---

# Work emails by name and domain

## `b2bsearch--work-email-finder`

Input: `lookups` as `[{ "domain": "acme.com", "full_name": "Jane Smith" }]` (or `first_name` plus `last_name`), or a CSV in `csv` / `csvFile` with a domain column and a name column, up to 1,000 rows. `verifyTopCandidate: true` checks the best candidate against the company's mail server and stamps `valid`, `invalid`, `catch-all` or `unknown` on the row (billed separately per check)

Output per person: ranked candidate addresses on the company's own domain, with the evidence behind each, and `email_validity` when the check ran. Only addresses on the company domain you give are returned

This tool starts a run: read the rows with `get-dataset-items` when they are not in the answer

Price: $8 per 1,000 names that produce candidates ($7.20 on Scale, $6.40 on Business and up); a `verifyTopCandidate` check is $6 per 1,000 ($5.40, $4.80). Nothing found means nothing charged

## Before outreach

- Use the address for business contact about the person's role only
- Follow the rules that apply to the sender (GDPR and UK GDPR, ePrivacy and PECR, CAN-SPAM) and honour every opt-out
- A `catch-all` domain accepts any address, so a candidate there is not proof the mailbox exists

## Actor page

- [Work Email Finder by Name & Domain](https://apify.com/b2bsearch/work-email-finder)
