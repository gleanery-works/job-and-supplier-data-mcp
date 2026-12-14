| [`gleanery_actors/ted-tenders-scraper`](https://apify.com/gleanery_actors/ted-tenders-scraper) | "Open IT tenders in France worth over €500k", "Who won cybersecurity contracts in the UK this quarter?" | EU public tenders and awards from TED plus UK Find a Tender: buyer, CPV category, value, deadline, winners (organisations only) | $0.002 / notice |
# Job market, European supplier & public tender data for AI agents (MCP)

Seven data tools that let Claude, ChatGPT, Cursor or any MCP-compatible agent pull **live job postings**, **European B2B supplier data** and **EU & UK public tenders**, returned as clean JSON. They are served through [Apify's hosted MCP server](https://docs.apify.com/integrations/mcp), and you pay per result.

| Tool | Use it when the user asks... | Returns | Price |
|---|---|---|---|
| [`gleanery_actors/ats-job-search`](https://apify.com/gleanery_actors/ats-job-search) | "Find remote data engineer jobs posted this week", "ML jobs in London paying £100k+" | Search open jobs across 15,000+ company career sites by title, location, remote, salary and date, with no company list needed | $0.001 / job |
| [`gleanery_actors/career-site-jobs-scraper`](https://apify.com/gleanery_actors/career-site-jobs-scraper) | "Is Stripe hiring data engineers?", "List open roles at these 20 companies", "What do AI labs pay ML engineers?" | All open jobs of any company, read from its career site (Greenhouse, Lever, Ashby, Workday + 7 more ATS), with salary ranges | $0.001 / job |
| [`gleanery_actors/hiring-signals`](https://apify.com/gleanery_actors/hiring-signals) | "Which US companies are hiring their first ML engineers?", "Who is growing their sales team in Germany this month?" | One item per company: new and open matching jobs, hiring momentum, remote share, top locations, median salary | $0.003 / company |
| [`gleanery_actors/arbeitsagentur-jobs-scraper`](https://apify.com/gleanery_actors/arbeitsagentur-jobs-scraper) | "Nursing jobs in Hamburg", "Remote developer jobs in Germany paying €70k+", "Which companies in Munich are hiring electricians?" | Germany's largest job board (Bundesagentur für Arbeit, 1M+ jobs): salary, address, remote, contract, temp-agency flag | $0.0004 / job |
| [`gleanery_actors/wellfound-jobs-scraper`](https://apify.com/gleanery_actors/wellfound-jobs-scraper) | "Find remote startup jobs paying $150k+ with equity", "Which seed-stage startups are hiring?" | Startup jobs from Wellfound (AngelList) with salary & equity as numbers, company website, stage, size, investors | $0.0009 / job |
| [`gleanery_actors/europages-scraper`](https://apify.com/gleanery_actors/europages-scraper) | "Find packaging manufacturers in Germany", "Private-label cosmetics producers in Europe with 50+ employees" | European manufacturers, suppliers, wholesalers: website, phone, address, size, VAT ID, incoterms (no personal data) | $0.001 / company |

## Connect

**Server URL (streamable HTTP):**

```
https://mcp.apify.com?tools=gleanery_actors/ats-job-search,gleanery_actors/career-site-jobs-scraper,gleanery_actors/hiring-signals,gleanery_actors/arbeitsagentur-jobs-scraper,gleanery_actors/wellfound-jobs-scraper,gleanery_actors/europages-scraper,gleanery_actors/ted-tenders-scraper
```

Authentication: OAuth (your client opens an Apify login once), or the header `Authorization: Bearer <APIFY_TOKEN>`. A free Apify account includes $5 of monthly credit, which covers about 2,500 jobs or 1,600 companies. **Agents without an account** can buy a prepaid, spend-capped token over x402 or MPP at [agi.apify.com](https://agi.apify.com) and use it as the Bearer token.

### Claude Code

```bash
claude mcp add --transport http gleanery-data "https://mcp.apify.com?tools=gleanery_actors/ats-job-search,gleanery_actors/career-site-jobs-scraper,gleanery_actors/hiring-signals,gleanery_actors/arbeitsagentur-jobs-scraper,gleanery_actors/wellfound-jobs-scraper,gleanery_actors/europages-scraper,gleanery_actors/ted-tenders-scraper"
```

### Claude Desktop / claude.ai

Settings → Connectors → **Add custom connector** → paste the server URL above.

### Cursor (`~/.cursor/mcp.json`), Windsurf, VS Code

```json
{
  "mcpServers": {
    "gleanery-data": {
      "url": "https://mcp.apify.com?tools=gleanery_actors/ats-job-search,gleanery_actors/career-site-jobs-scraper,gleanery_actors/hiring-signals,gleanery_actors/arbeitsagentur-jobs-scraper,gleanery_actors/wellfound-jobs-scraper,gleanery_actors/europages-scraper,gleanery_actors/ted-tenders-scraper"
    }
  }
}
```

### Local (stdio) with a token

```json
{
  "mcpServers": {
    "gleanery-data": {
      "command": "npx",
      "args": ["-y", "@apify/actors-mcp-server@latest", "--tools",
               "gleanery_actors/ats-job-search,gleanery_actors/career-site-jobs-scraper,gleanery_actors/hiring-signals,gleanery_actors/arbeitsagentur-jobs-scraper,gleanery_actors/wellfound-jobs-scraper,gleanery_actors/europages-scraper,gleanery_actors/ted-tenders-scraper"],
      "env": { "APIFY_TOKEN": "<your token>" }
    }
  }
}
```

### Just one tool

Use `https://mcp.apify.com?tools=gleanery_actors/career-site-jobs-scraper` (or any single tool name).

Single-ATS variants with the same output schema: `gleanery_actors/greenhouse-jobs-scraper`, `gleanery_actors/lever-jobs-scraper`, `gleanery_actors/ashby-jobs-scraper` and `gleanery_actors/workday-jobs-scraper` (Fortune 500 career sites on myworkdayjobs.com, with salaries parsed from descriptions).

## Example prompts

- *"Find remote data engineering jobs posted in the last 3 days that pay over $150k."*
- *"Which of these companies opened sales roles in the last 7 days: Datadog, Snowflake, Notion, Figma?"*
- *"Collect all remote engineering jobs at OpenAI, Anthropic and Cohere with their salary ranges, and make a table."*
- *"Which companies in Germany started hiring account executives this month? Rank them by new roles."*
- *"Find part-time accounting jobs near Leipzig posted this week, direct employers only."*
- *"Find 30 seed or early-stage startups on Wellfound hiring ML engineers, with their websites."*
- *"Find CNC machining subcontractors in Poland and Czechia with 20–199 employees, with VAT IDs."*
- *"List olive oil producers in Spain that export internationally."*

## Tool reference

### ats-job-search

```json
{"titleKeywords": ["data engineer"], "locationKeywords": ["berlin", "remote"],
 "postedWithinDays": 7, "minSalary": 80000, "maxItems": 50}
```

- Searches a daily index of jobs from Greenhouse, Lever, Ashby, SmartRecruiters and Workable boards. Newest first.
- Output per job: `companyName`, `title`, `location`, `remote`, `department`, `salaryMin`, `salaryMax`, `salaryCurrency`, `postedAt`, `url`, `applyUrl`; `descriptionText` with `"descriptionFormat": "text"`

### career-site-jobs-scraper

```json
{"companies": ["Stripe", "openai.com", "https://jobs.lever.co/palantir"],
 "titleKeywords": ["engineer"], "locationKeywords": ["london", "remote"],
 "postedWithinDays": 7, "descriptionFormat": "none", "omitEmptyFields": true, "maxItems": 100}
```

- `companies`: names, websites, careers URLs or `greenhouse:stripe`-style shorthands. The ATS is detected automatically.
- `presets`: `ai-companies`, `fintech`, `european-scaleups`, `developer-tools`, `big-tech-and-unicorns` (about 280 verified companies)
- Output per job: `companyName`, `ats`, `title`, `department`, `location`, `remote`, `employmentType`, `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryInterval`, `postedAt`, `url`, `applyUrl`, `descriptionText`

### hiring-signals

```json
{"roleKeywords": ["account executive"], "countries": ["DE"], "windowDays": 30,
 "minNewJobs": 3, "maxOpenJobs": 200, "sortBy": "newJobs", "maxItems": 50}
```

- Aggregates the same daily job index by company. Each result is a company, not a job: `companyName`, `careersUrl`, `newMatchingJobs`, `newMatchingJobsLast7Days`, `matchingOpenJobs`, `hiringMomentum`, `remoteShare`, `topLocations`, `medianSalaryMin`, `medianSalaryMax`, `sampleJobs`
- `sortBy`: `newJobs`, `newJobs7d`, `momentum` or `openJobs`. Runs take about a minute.

### arbeitsagentur-jobs-scraper

```json
{"searchTerms": ["Pflegefachkraft"], "location": "Hamburg", "radiusKm": 25,
 "postedWithinDays": 7, "excludeTempAgencies": true, "includeDescription": false, "maxItems": 50}
```

- German job titles match best. Also `remoteOnly`, `onlyWithSalary`, `minSalaryYearly`, `offerType` (`job`, `apprenticeship`, `internship`), `workingTime`.
- Output per job: `title`, `companyName`, `companyWebsite`, `street`, `postalCode`, `city`, `region`, `remote`, `contractType`, `salaryMin`, `salaryMax`, `salaryInterval`, `isTempAgency`, `postedAt`, `url`, `description`

### wellfound-jobs-scraper

```json
{"roles": ["machine learning engineer"], "remoteOnly": true, "minSalary": 150000,
 "onlyWithEquity": true, "companyStages": ["seed", "early"], "descriptionFormat": "none", "maxItems": 50}
```

- Output per job: `title`, `url`, `companyName`, `companyWebsite`, `companyIndustry`, `companyStage`, `companySize`, `companyHasTopInvestors`, `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod`, `equityMin`, `equityMax`, `remote`, `locations`, `yearsExperienceMin`, `postedAt`
- `includeFunding: true` adds `companyTotalRaisedUsd`, `companyLastRoundType`, `companyLastRoundDate`, `companyMarkets`, `companyLinkedInUrl`

### europages-scraper

```json
{"keywords": ["cnc machining"], "countries": ["poland", "czech republic"],
 "supplierTypes": ["production"], "employeeCounts": ["20-49", "50-99", "100-199"],
 "enrichDetails": true, "descriptionMaxLength": 300, "omitEmptyFields": true, "maxItems": 50}
```

- Output per company: `companyName`, `website`, `phone`, `street`, `zipcode`, `city`, `country`, `employeeCount`, `foundingYear`, `supplierTypes`, `distributionArea`, `sampleProducts`, `europagesUrl`; with `enrichDetails` also `vatId`, `industry`, `paymentMethods`, `paymentTerms`, `incoterms`, `keywords`, `certificates`

### ted-tenders-scraper

```json
{"keywords": ["cloud", "cybersecurity"], "countries": ["FR", "BE", "GB"],
 "noticeTypes": ["contract-notices"], "publishedWithinDays": 30, "onlyOpen": true,
 "minEstimatedValue": 500000, "omitEmptyFields": true, "descriptionMaxLength": 300, "maxItems": 50}
```

- Keywords match notice titles, which TED translates into every EU language, so English finds German or Polish tenders. Also `cpvCodes` (e.g. `72000000` for IT services), `noticeTypes` (`contract-notices`, `contract-awards`, `prior-information`, `modifications`, `all`).
- Add `GB` (or `includeUk: true`) for UK notices from Find a Tender.
- Output per notice: `title`, `category`, `buyerName`, `buyerCountry`, `buyerCity`, `publicationDate`, `deadline`, `estimatedValue`, `estimatedValueCurrency`, `cpvCodes`, `procedureType`, `winners`, `awardedValue`, `url`

## Tips for agents

- Always set `maxItems`. It caps both cost and response size.
- To save context tokens, use `descriptionFormat: "none"` (job tools) or `descriptionMaxLength`, plus `omitEmptyFields: true`.
- Filters run server-side and filtered-out items are never charged. Prefer `titleKeywords` and `postedWithinDays` over post-filtering.
- For recurring checks, set `onlyNewOrUpdated: true` with a `stateKey` to get and pay for only new items.

## Data & compliance

All seven tools return business data published for job seekers, buyers and bidders. Tender data comes from official open-data APIs (TED, reusable under Decision 2011/833/EU; UK Find a Tender, Open Government Licence v3.0). They return no personal profiles, no personal emails and no named contact persons.

## Support

Open an issue in this repository, or on the actor's **Issues** tab on Apify.
