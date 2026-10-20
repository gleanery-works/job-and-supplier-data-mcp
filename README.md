# Job market & European supplier data for AI agents (MCP)

Three data tools that let Claude, ChatGPT, Cursor or any MCP-compatible agent pull **live job postings** and **European B2B supplier data**, returned as clean JSON. They are served through [Apify's hosted MCP server](https://docs.apify.com/integrations/mcp), and you pay per result.

| Tool | Use it when the user asks... | Returns | Price |
|---|---|---|---|
| [`gleanery_actors/career-site-jobs-scraper`](https://apify.com/gleanery_actors/career-site-jobs-scraper) | "Is Stripe hiring data engineers?", "List open roles at these 20 companies", "What do AI labs pay ML engineers?" | All open jobs of any company, read from its career site (Greenhouse, Lever, Ashby, Workday + 7 more ATS), with salary ranges | $0.002 / job |
| [`gleanery_actors/wellfound-jobs-scraper`](https://apify.com/gleanery_actors/wellfound-jobs-scraper) | "Find remote startup jobs paying $150k+ with equity", "Which seed-stage startups are hiring?" | Startup jobs from Wellfound (AngelList) with salary & equity as numbers, company website, stage, size, investors | $0.002 / job |
| [`gleanery_actors/europages-scraper`](https://apify.com/gleanery_actors/europages-scraper) | "Find packaging manufacturers in Germany", "Private-label cosmetics producers in Europe with 50+ employees" | European manufacturers, suppliers, wholesalers: website, phone, address, size, VAT ID, incoterms (no personal data) | $0.003 / company |

## Connect

**Server URL (streamable HTTP):**

```
https://mcp.apify.com?tools=gleanery_actors/career-site-jobs-scraper,gleanery_actors/wellfound-jobs-scraper,gleanery_actors/europages-scraper
```

Authentication: OAuth (your client opens an Apify login once), or the header `Authorization: Bearer <APIFY_TOKEN>`. A free Apify account includes $5 of monthly credit, which covers about 2,500 jobs or 1,600 companies. **Agents without an account** can buy a prepaid, spend-capped token over x402 or MPP at [agi.apify.com](https://agi.apify.com) and use it as the Bearer token.

### Claude Code

```bash
claude mcp add --transport http gleanery-data "https://mcp.apify.com?tools=gleanery_actors/career-site-jobs-scraper,gleanery_actors/wellfound-jobs-scraper,gleanery_actors/europages-scraper"
```

### Claude Desktop / claude.ai

Settings → Connectors → **Add custom connector** → paste the server URL above.

### Cursor (`~/.cursor/mcp.json`), Windsurf, VS Code

```json
{
  "mcpServers": {
    "gleanery-data": {
      "url": "https://mcp.apify.com?tools=gleanery_actors/career-site-jobs-scraper,gleanery_actors/wellfound-jobs-scraper,gleanery_actors/europages-scraper"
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
               "gleanery_actors/career-site-jobs-scraper,gleanery_actors/wellfound-jobs-scraper,gleanery_actors/europages-scraper"],
      "env": { "APIFY_TOKEN": "<your token>" }
    }
  }
}
```

### Just one tool

Use `https://mcp.apify.com?tools=gleanery_actors/career-site-jobs-scraper` (or any single tool name).

## Example prompts

- *"Which of these companies opened sales roles in the last 7 days: Datadog, Snowflake, Notion, Figma?"*
- *"Collect all remote engineering jobs at OpenAI, Anthropic and Cohere with their salary ranges, and make a table."*
- *"Find 30 seed or early-stage startups on Wellfound hiring ML engineers, with their websites."*
- *"Find CNC machining subcontractors in Poland and Czechia with 20–199 employees, with VAT IDs."*
- *"List olive oil producers in Spain that export internationally."*

## Tool reference

### career-site-jobs-scraper

```json
{"companies": ["Stripe", "openai.com", "https://jobs.lever.co/palantir"],
 "titleKeywords": ["engineer"], "locationKeywords": ["london", "remote"],
 "postedWithinDays": 7, "descriptionFormat": "none", "omitEmptyFields": true, "maxItems": 100}
```

- `companies`: names, websites, careers URLs or `greenhouse:stripe`-style shorthands. The ATS is detected automatically.
- `presets`: `ai-companies`, `fintech`, `european-scaleups`, `developer-tools`, `big-tech-and-unicorns` (about 280 verified companies)
- Output per job: `companyName`, `ats`, `title`, `department`, `location`, `remote`, `employmentType`, `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryInterval`, `postedAt`, `url`, `applyUrl`, `descriptionText`

### wellfound-jobs-scraper

```json
{"roles": ["machine learning engineer"], "remoteOnly": true, "minSalary": 150000,
 "onlyWithEquity": true, "companyStages": ["seed", "early"], "descriptionFormat": "none", "maxItems": 50}
```

- Output per job: `title`, `url`, `companyName`, `companyWebsite`, `companyIndustry`, `companyStage`, `companySize`, `companyHasTopInvestors`, `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod`, `equityMin`, `equityMax`, `remote`, `locations`, `yearsExperienceMin`, `postedAt`

### europages-scraper

```json
{"keywords": ["cnc machining"], "countries": ["poland", "czech republic"],
 "supplierTypes": ["production"], "employeeCounts": ["20-49", "50-99", "100-199"],
 "enrichDetails": true, "descriptionMaxLength": 300, "omitEmptyFields": true, "maxItems": 50}
```

- Output per company: `companyName`, `website`, `phone`, `street`, `zipcode`, `city`, `country`, `employeeCount`, `foundingYear`, `supplierTypes`, `distributionArea`, `sampleProducts`, `europagesUrl`; with `enrichDetails` also `vatId`, `industry`, `paymentMethods`, `paymentTerms`, `incoterms`, `keywords`, `certificates`

## Tips for agents

- Always set `maxItems`. It caps both cost and response size.
- To save context tokens, use `descriptionFormat: "none"` (job tools) or `descriptionMaxLength`, plus `omitEmptyFields: true`.
- Filters run server-side and filtered-out items are never charged. Prefer `titleKeywords` and `postedWithinDays` over post-filtering.
- For recurring checks, set `onlyNewOrUpdated: true` with a `stateKey` to get and pay for only new items.

## Data & compliance

All three tools return business data published for job seekers and buyers. They return no personal profiles, no personal emails and no named contact persons.

## Support

Open an issue in this repository, or on the actor's **Issues** tab on Apify.
