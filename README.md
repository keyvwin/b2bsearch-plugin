# B2bsearch Data: company data and work emails for Claude

<img src=".claude-plugin/icon.png" width="64" height="64" alt="b2bsearch logo">

This is the work-data build of the b2bsearch plugin, published in the Claude plugin directory. It returns work data only: company records, and work email addresses on a company's own domain

| Tool | What it does |
|---|---|
| `b2bsearch--company-database-search` | companies by country, industry, HQ city, founding year, headcount and last funding round; a free count first |
| `b2bsearch--domain-to-company` | a company card for each domain you already have |
| `b2bsearch--lookalike-company-finder` | companies similar to your best customers, from seed domains |
| `b2bsearch--work-email-finder` | the work address of a named person at a company domain, with the evidence behind it |

Two skills teach the agent the method: count before paying, say what was cut, keep to work data. See [skills/](skills/)

## What the plugin connects to and sends

The plugin has no code of its own: no hooks, no local server, nothing that runs on your machine. It adds one remote MCP server, Apify's hosted server at `mcp.apify.com` with these four b2bsearch Actors selected, plus skills that are plain text

- You sign in to Apify in the browser (OAuth). The plugin never sees a token
- What leaves your chat is the input of a tool call: search filters, company domains, or a name with a company domain. It goes to Apify and to the b2bsearch Actors that run in your Apify account. Nothing else is sent
- Results are stored as datasets in your Apify account, under its retention settings
- You pay per row found on your own Apify account; misses are free. Prices are in each skill and on each Actor page

## Install

In Claude: open the plugin directory and add **B2bsearch Data**. Run `/mcp` to sign in to the `b2bsearch` server with your Apify account

## Data sources, legal basis and removal

**Sources.** Company rows come from a licensed company and professional-profile database built from public company pages, company websites and public funding announcements; every row carries the date its record was last refreshed. Work email candidates are built from the company's own email format and our address records, and can be checked against the company's mail server

**Legal basis.** Business contact data is processed on the basis of legitimate interests (GDPR and UK GDPR Article 6(1)(f)) for business-to-business contact about a person's role. You need your own lawful basis for what you do with the results, and you must honour every opt-out you receive

**Removal.** To have a person's data removed, open an issue on any [b2bsearch Actor](https://apify.com/b2bsearch) with only the profile link or the work email, or write to support@sputnik.io. The record is removed from every b2bsearch listing

**Not for** consumer lists, recruiting checks, or looking up private individuals. Apify terms and privacy apply to the account you connect: [General terms](https://docs.apify.com/legal/general-terms-and-conditions) · [Privacy policy](https://docs.apify.com/legal/privacy-policy)

## Layout

```
.claude-plugin/plugin.json   plugin manifest
.claude-plugin/icon.png      icon
.mcp.json                    the Apify hosted MCP server with four Actors
skills/company-lists/        company search, company cards, lookalikes
skills/work-emails/          work email by name and domain
```

## License

MIT, see [LICENSE](LICENSE)
