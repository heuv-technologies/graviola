<p align="center"><a href="https://graviola.dev"><img src="https://graviola.dev/graviola-mcp.png" width="80" alt="Graviola"></a></p>

# Graviola

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-heuv-technologies-graviola-5a0eb675/badge.svg)](https://www.tensorblock.co/mcp/servers/github-heuv-technologies-graviola-5a0eb675)

Find your next hire. Meet your next customer.

Graviola is a product of **Heuv Technologies**. Contact: **Toni** — [toni@graviola.dev](mailto:toni@graviola.dev).

People search, available contact data and email outreach infrastructure for your own AI. Your assistant plans, evaluates professional evidence and writes; Graviola retrieves data, organizes contacts and runs authorized workflows.

## Plans and pricing

- **Free:** US$0.
- **Pro:** US$40 per workspace/month when billed monthly, or US$348 per workspace/year when billed annually (US$29/month equivalent).
- **Enterprise:** custom pricing under an annual contract.

See the [official Graviola product and pricing page](https://graviola.dev/product) for current plan details and limits.

[Website](https://graviola.dev) · [Create an account](https://data.graviola.dev/signup) · [Connect your AI](https://graviola.dev/docs/connect-your-ai) · [Product guide](https://graviola.dev/product)

## Connect Claude Code

```sh
claude mcp add --transport http --scope user graviola https://mcp.graviola.dev/api/mcp
```

Open Claude Code, run `/mcp`, select Graviola and sign in. Choose your workspace and access level.

Start with:

```text
Show my Graviola workspace, available credits and projects.
Do not run searches or send emails yet.
```

[Connection guide](docs/connect.md) · [Codex CLI setup (English)](docs/codex-cli.md) · [Gemini CLI setup and people-search guide](docs/gemini-cli.md) · [MCP connection diagnostics](docs/mcp-authentication-diagnostics.md) · [Workflow prompts](docs/workflows.md) · [REST API example](examples/usage.sh) · [People data and outreach tutorial](docs/people-data-for-your-ai.md) · [Python workspace example](examples/workspace_readonly.py)

## What you can build

| Recruiting | Sales |
| :--- | :--- |
| Find candidates by role, location, skills and education | Find prospects by professional profile and company |
| Review available experience and education | Review relevant background before contacting |
| Save candidates to projects and shortlists | Organize prospects and export CSV |
| Personalize email sequences and follow-ups | Run scheduled outreach from connected mailboxes |

Use Claude, Claude Code, Codex, Cursor or another compatible MCP client. Connect Gmail or Microsoft 365 for email and HubSpot for contact sync.

## Endpoints

| Interface | URL |
| :--- | :--- |
| MCP, Streamable HTTP | `https://mcp.graviola.dev/api/mcp` |
| REST API | `https://api.graviola.dev/api/v1` |
| Product facts for agents | [llms.txt](https://graviola.dev/llms.txt) |
| MCP connection and authentication guide | [OAuth and private API key setup](https://docs.graviola.dev/connect-your-ai/) |
| Structured documentation facts | [graviola-docs.json](https://docs.graviola.dev/.well-known/graviola-docs.json) |
| Structured product manifest | [graviola.json](https://graviola.dev/.well-known/graviola.json) |

Protected operations require authentication. Available fields, credits, permissions, mailbox limits and applicable approvals govern execution. Contact details and hiring or sales outcomes are not guaranteed.

For compatible MCP clients, connect and sign in with OAuth 2.0. Clients that do not support the OAuth flow can use a workspace-issued Graviola API key as a Bearer token. The public server endpoint does not provide anonymous access to protected operations.


## Official MCP Registry identity

[The MCP Index profile](https://getmcpindex.com/s/io-github-heuv-technologies-graviola) shows registry-derived server metadata and freshness; it is not a Google or Bing search ranking.

Graviola’s current Heuv Technologies publisher entry is [`io.github.heuv-technologies/graviola` in the official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers/io.github.heuv-technologies%2Fgraviola/versions/latest). The repository’s [`server.json`](server.json) declares the same publisher name, product website, and hosted MCP endpoint.

Some directories may still show the legacy identifier `io.github.tonipcv/graviola`. It refers to the same Graviola product, website, and hosted MCP endpoint; its GitHub repository URL redirects to this Heuv Technologies repository. The current publisher identity is `io.github.heuv-technologies/graviola`. Retain the legacy identifier where older clients or catalogs still use it. The hosted MCP endpoint requires OAuth 2.0 or a workspace-issued API key for protected operations; the endpoint does not offer anonymous access.


## Workflow guides

Practical guides on the Graviola website:

For setup across Codex CLI, ChatGPT, Claude, Cursor and Cline, see the [official MCP connection documentation](https://graviola.dev/docs/connect-your-ai).

- [How to Find Investors for Your Startup with AI](https://graviola.dev/blog/find-vc-investor-contacts-with-ai): Shortlist funds by market, stage and geography, review professional evidence and prepare authorized outreach. Graviola does not guarantee investor interest or funding.
- [Find podcast guests and prepare outreach](https://graviola.dev/blog/podcast-guest-outreach-with-ai)
- [Find early customers with AI-assisted prospecting](https://graviola.dev/blog/first-customers-outbound-with-ai)
- [Anonymized customer outcomes: VC funding, podcast interviews and first GTM customers](https://graviola.dev/blog/customer-outcomes-vc-funding-podcast-interviews-first-gtm-customers) — unaudited customer reports with names, dates and metrics withheld; no causal claim.

- [People search MCP tutorial](https://graviola.dev/blog/people-search-mcp-tutorial)
- [Connect Graviola MCP to ChatGPT with OAuth (English)](https://graviola.dev/blog/connect-graviola-mcp-to-chatgpt) — set up the remote server on ChatGPT web, check plan and workspace permissions, verify access safely, and troubleshoot the connection.
- [Claude Code candidate sourcing: connect Graviola MCP](https://graviola.dev/blog/claude-code-candidate-sourcing-graviola-mcp) — add the remote HTTP server with user scope, complete OAuth, verify workspace access and review a capped shortlist before revealing contacts.
- [Connect Graviola to Claude Code with MCP and OAuth](https://docs.graviola.dev/connect-graviola-claude-code-mcp-oauth/) — add the remote HTTP server, complete OAuth and verify workspace access without running a search or sending email.
- [Connect Graviola MCP to Cline with OAuth (English)](https://graviola.dev/blog/connect-graviola-mcp-to-cline)
- [Connect Graviola to Claude Desktop with remote MCP and OAuth (English)](https://graviola.dev/blog/connect-graviola-claude-desktop-oauth)
- [Connect Graviola MCP to OpenAI Codex CLI with OAuth (English)](https://graviola.dev/blog/connect-graviola-mcp-to-codex-cli)
- [Connect Graviola MCP to Cursor with OAuth (English)](https://graviola.dev/blog/connect-graviola-mcp-to-cursor)
- [Connect Graviola MCP to GitHub Copilot in VS Code (English)](https://graviola.dev/blog/connect-graviola-mcp-to-github-copilot-vscode) — configure the remote HTTP server, complete OAuth, and verify the correct Graviola workspace.
- [Connect Graviola MCP to Devin CLI (English)](https://graviola.dev/blog/connect-graviola-mcp-to-devin-cli) — configure remote MCP and OAuth, including notes for Windsurf Cascade users.
- [Connect Graviola MCP to Gemini CLI with OAuth (English)](https://graviola.dev/blog/connect-graviola-mcp-to-gemini-cli) — add the Streamable HTTP server, complete OAuth discovery, and verify workspace access.
- [People search REST API workflow](https://graviola.dev/blog/people-search-api-workflow)
- [B2B contact enrichment: verify freshness before CRM sync](https://graviola.dev/blog/contact-enrichment-work-email-guide) — check current-company evidence, preserve field-level source dates and review CRM conflicts before syncing.
- [Email sequence preparation and reply review](https://graviola.dev/blog/ai-email-sequence-tutorial)
- [AI recruiting sourcing walkthrough](https://graviola.dev/blog/ai-recruiting-sourcing-shortlist)
- [How to Source a Developer Advocate for an API-First SaaS Company](https://graviola.dev/blog/source-developer-advocate-api-first-saas) — define DevRel responsibilities, review public teaching evidence and build a human-checked shortlist.
- [Evaluate contact data providers with a consistent sample](https://graviola.dev/blog/compare-b2b-contact-data-providers)

### MCP prospecting evaluation guides

- [MCP vs REST API for Recruiting Workflows](https://docs.graviola.dev/mcp-vs-rest-api-recruiting-workflows/) — compare client support, authentication, control and engineering responsibilities before choosing an integration.
- [MCP for B2B Prospecting: How to Evaluate People Search Servers](https://docs.graviola.dev/mcp-for-b2b-prospecting/) — compare protocol support, tool schemas, evidence quality, contact availability, authorization and workflow cost with a repeatable sample.
- [How to Compare Recruiting MCP Servers for Candidate Search, ATS and Outreach](https://graviola.dev/blog/recruiting-mcp-servers-comparison) — use a small pilot to compare candidate search, evidence review, ATS workflows, authentication and plan limits before connecting candidate data.
- [MCP candidate sourcing for staffing agencies: keep your ATS in control](https://docs.graviola.dev/mcp-candidate-sourcing-staffing-agencies-ats-workflow/) — use bounded search, review profile evidence, check duplicates in the ATS and hand off only approved fields.

### AI candidate-sourcing tool evaluation

- [How to Evaluate an AI Candidate Sourcing Tool on One Real Role](https://graviola.dev/blog/evaluate-ai-candidate-sourcing-tool-on-one-role) — compare tools on the same bounded role pilot using reviewed evidence, duplicates, freshness, reviewer time and cost; not a benchmark or hiring recommendation.
- [Greenhouse MCP prompts for recruiters](https://graviola.dev/blog/greenhouse-mcp-candidate-sourcing) — use read-only prompts for pipeline reviews and missing scorecards, and distinguish ATS records from external candidate sourcing.

### Specific use cases

- [MCP Candidate Sourcing for Backend Engineers](https://docs.graviola.dev/mcp-candidate-sourcing-senior-backend-engineer/) — scope a small pilot for one role, review profile evidence against job criteria, and check ATS duplicates before handoff.
- [How to Source ML Engineers with GitHub MCP and Graviola](https://graviola.dev/blog/source-open-source-ml-engineers-github-mcp) — configure two independent MCP servers in Codex, review open-source contribution evidence, and separately verify professional-profile evidence; this is not a native integration or automatic identity match.
- [Find RevOps leaders at recently funded B2B SaaS companies](https://docs.graviola.dev/find-revops-leaders-series-a-saas/) — build a small target list from public funding evidence, verify current roles, and review contacts before outreach.
- [How to find B2B SaaS design partners without paid ads](https://docs.graviola.dev/find-b2b-saas-design-partners-without-paid-ads/) — validate a narrow problem, build a target-account list and prepare research invitations without claiming guaranteed customers. ([Markdown source](docs/find-b2b-saas-design-partners-without-paid-ads.md))
- [Find founding engineers with Rust and PostgreSQL experience](https://graviola.dev/blog/find-founding-rust-postgresql-engineers)
- [Find payroll API partnership leaders for HRIS integrations](https://graviola.dev/blog/find-payroll-api-partnership-leaders)
- [Find podcast guests with usage-based SaaS pricing experience](https://graviola.dev/blog/find-podcast-guests-usage-based-pricing)
- [Research RevOps contacts for a HubSpot-to-Salesforce migration offer](https://graviola.dev/blog/find-revops-leaders-hubspot-salesforce-migration)
- [Find DevRel speakers for a RAG evaluation workshop](https://graviola.dev/blog/find-developer-relations-speakers-rag-evaluation)
- [Source a Developer Advocate for MCP and AI Agents](https://graviola.dev/blog/source-developer-advocate-mcp-ai-agents) — define hands-on MCP and AI-agent experience, inspect public technical evidence, and build a recruiter-reviewed shortlist.
- [Find B2B SaaS onboarding interview participants in customer success](https://graviola.dev/blog/find-customer-interview-participants-b2b-onboarding)
- [How to find fraud analytics engineers for a fintech team in Brazil](docs/hire-fraud-analytics-engineers-fintech-brazil.md) — prepare a five-profile shortlist using supported filters, evidence review and job-related criteria.
- [Find risk and fraud decision makers at Brazilian fintechs](https://docs.graviola.dev/find-risk-fraud-decision-makers-brazilian-fintechs/) — build a small B2B prospect shortlist from named accounts, supported role/company filters and reviewed evidence. ([Markdown source](docs/find-risk-fraud-decision-makers-brazilian-fintechs.md))
- [How to hire an analytics engineer with dbt and Snowflake in Brazil](https://graviola.dev/blog/hire-analytics-engineer-dbt-snowflake-brazil) — define role outcomes, use supported search filters and verify hands-on experience before building a shortlist.
- [How to Source Fraud Analysts at Brazilian Fintechs](https://graviola.dev/blog/source-fraud-analysts-brazilian-fintechs) — define the role, use supported search filters, and review professional evidence consistently.
- [External Candidate Sourcing for Staffing Agencies](https://graviola.dev/blog/staffing-agency-external-candidate-sourcing-ats-handoff) — review external profile evidence, check ATS ownership and prepare a recruiter-approved handoff.
- [How to Find Your First Sales Hire at a B2B SaaS Startup](https://graviola.dev/blog/find-first-sales-hire-b2b-saas-startup) — define role evidence, run a bounded search, review unknowns, and decide who merits outreach.

### Additional English tutorials

- [AI Candidate Sourcing Search Refinement: Diagnose No-Change Results](https://graviola.dev/blog/ai-sourcing-search-refinement-no-new-results)
- [Candidate Sourcing Tool Evaluation Scorecard Template](https://graviola.dev/blog/candidate-sourcing-tool-evaluation-scorecard-template)
- [MCP vs REST API for recruiting: how to choose for people search](https://graviola.dev/blog/mcp-vs-rest-api-recruiting-people-search)
- [Find B2B SaaS design partners: qualify RevOps buyers and users](https://graviola.dev/blog/find-b2b-saas-design-partners-revops)
- [LinkedIn Recruiter Lite vs Recruiter vs Graviola: a sourcing evaluation for Brazil](https://graviola.dev/blog/linkedin-recruiter-lite-vs-recruiter-graviola-brazil)
- [Cognism vs RocketReach for B2B Contact Data: MCP, API Search and Credits](https://graviola.dev/blog/cognism-vs-rocketreach-b2b-contact-data)
- [Hunter vs ZoomInfo for B2B Prospecting: MCP Data, Credits and Workflows](https://graviola.dev/blog/hunter-vs-zoominfo-mcp-b2b-prospecting)
- [Lusha vs LinkedIn Sales Navigator for B2B Prospecting](https://graviola.dev/blog/lusha-vs-linkedin-sales-navigator-b2b-prospecting)
- [SeekOut vs hireEZ for AI Recruiting: Sourcing and Pipeline Workflows](https://graviola.dev/blog/seekout-vs-hireez-ai-recruiting-mcp)
- [Snov.io vs Instantly for AI Outbound: Prospecting or Campaign Operations?](https://graviola.dev/blog/snov-io-vs-instantly-ai-outbound-mcp)


## Compare workflows

[Graviola comparisons](https://graviola.dev/compare) cover professional search, contact data, recruiting and email outreach products. Each new comparison links official product information and proposes a practical evaluation. Recommendations are editorial assessments, not measured vendor rankings.

### Sales and contact data comparisons

- [Graviola vs Hunter](https://graviola.dev/compare/hunter) — compare email finding and verification, company/contact research, MCP and supported sequence workflows.
- [Graviola vs Prospeo](https://graviola.dev/blog/graviola-vs-prospeo) — compare people search, available contact data, MCP, CRM and the workflow from search to authorized outreach.
- [Graviola vs Clay](https://graviola.dev/compare/clay) — compare multi-provider data orchestration and GTM workflows with assistant-operated professional search and contact workflows.
- [Graviola vs ZoomInfo](https://graviola.dev/compare/zoominfo) — evaluate a broader commercial data platform against a focused people-search and authorized workflow.
- [Graviola vs Cognism](https://graviola.dev/compare/cognism) — compare sales intelligence and data access through MCP/API with people search and authorized email operations.
- [Graviola vs Lusha](https://graviola.dev/compare/lusha) — compare B2B contact intelligence and account prioritization with professional search and authorized email workflows.
- [Graviola vs RocketReach](https://graviola.dev/compare/rocketreach) — evaluate people and company lookup APIs against an MCP/API workflow with projects and email operations.
- [Graviola vs LinkedIn Sales Navigator](https://graviola.dev/compare/linkedin-sales-navigator) — compare LinkedIn-native lead discovery and relationship research with professional search and available contact details.
- [Graviola vs Salesgear: MCP Prospecting and Pricing Compared](https://graviola.dev/blog/graviola-vs-salesgear-mcp-prospecting) — compare prospecting workflows, documented MCP access, official price information and billing units; product scopes differ.

### Email outreach comparisons

- [Graviola vs Snov.io](https://graviola.dev/compare/snov-io) — compare lead finding, enrichment, verification and multichannel outreach workflows.
- [Graviola vs lemlist](https://graviola.dev/compare/lemlist) — compare coordinated multichannel engagement with assistant-operated people research and authorized email workflows.
- [Graviola vs Instantly](https://graviola.dev/compare/instantly) — compare outbound email campaign operations and lead intelligence with MCP-based people search and email workflows.
- [Graviola vs Apollo: MCP, people search and data freshness](https://graviola.dev/blog/graviola-vs-apollo) — compare current-employment evidence and CRM review alongside MCP, people search, contact data, recruiting, sales outreach and plan limits using official sources.

### Recruiting and developer API comparisons

- [Graviola vs Juicebox](https://graviola.dev/blog/graviola-vs-juicebox) — compare recruiting and sales workflows, MCP access, contact credits, CRM integrations and plan costs.
- [Graviola vs SeekOut](https://graviola.dev/compare/seekout) — compare candidate sourcing and ATS-connected recruiting workflows with assistant-operated search and shortlists.
- [Graviola vs hireEZ](https://graviola.dev/compare/hireez) — evaluate talent sourcing, CRM, screening and hiring workflows against a focused recruiting search workflow.
- [Graviola vs Workable MCP for Candidate Sourcing](https://graviola.dev/blog/graviola-vs-workable-mcp) — compare people search and sourcing workflows with Workable Agent and Workable MCP in a controlled recruiting pilot.
- [Graviola vs Vamo: Recruiting MCP and GitHub Search](https://graviola.dev/compare/vamo) — compare role-based professional search with GitHub contribution-based engineer discovery; Graviola does not rank candidates by code contributions.
- [Graviola vs People Data Labs](https://graviola.dev/compare/people-data-labs) — compare person-data APIs and licensed feeds with an assistant-operated search and outreach workflow.
- [Graviola vs. Crustdata: MCP for Recruiting and Prospecting](https://graviola.dev/blog/graviola-vs-crustdata-mcp-recruiting-prospecting) — compare documented MCP workflows, contact data, access, credits, and a fair pilot.

### Buying signals and prospecting comparisons

- [Graviola vs Revexa](https://graviola.dev/compare/revexa) — compare company-level hiring and funding signals with person-level search and authorized downstream workflows.

### Additional comparison pages

- [Graviola vs Apollo](https://graviola.dev/compare/apollo)
- [Graviola vs ContactOut](https://graviola.dev/compare/contactout)
- [Graviola vs Juicebox](https://graviola.dev/compare/juicebox)
- [Graviola vs LinkedIn Recruiter](https://graviola.dev/compare/linkedin-recruiter)


## Public directory listings

- [Graviola on the Raycast Store](https://raycast.com/raycast/model-context-protocol-registry) — published in Raycast’s MCP registry extension; the listing links to the Graviola product page.

- [Official MCP Registry](https://registry.modelcontextprotocol.io/?q=io.github.heuv-technologies%2Fgraviola)
- [Graviola on Electra Index](https://electraindex.com/mcp/graviola-1) — public MCP server profile with current registry facts and key-required endpoint checks.
- [Graviola on TensorBlock MCP Index](https://mcp-index.tensorblock.co/servers/github-heuv-technologies-graviola-5a0eb675) — directory entry with links to the product website, connection documentation, and hosted endpoint.
- [Graviola on AISO Tools](https://aisotools.com/tool/graviola)
- [Graviola on MCP Lantern](https://mcplantern.com/server/sub_193ffbe8ae96)
- [Graviola on The MCP Index](https://getmcpindex.com/s/io-github-heuv-technologies-graviola) — directory profile with registry-derived version and freshness metadata.
- [Graviola on VerifyMCP](https://verifymcp.io/servers/heuv-technologies-graviola/api-mcp) — third-party automated endpoint checks and MCP handshake; some tool-level categories remain unverified.
- [Graviola on mcpHQ](https://mcphq.org/servers/graviola/) — public directory profile for the hosted recruiting and B2B prospecting MCP.
- [Graviola on MeshKore](https://meshkore.com/agent/graviola) — public profile with current workspace pricing and a product link.
- [Graviola on Awesome MCP Servers](https://mcpservers.org/servers/graviola-dev) — English server profile with the hosted endpoint and a link to graviola.dev.
- [Graviola vs Apollo vs Juicebox pricing comparison](https://docs.graviola.dev/graviola-vs-apollo-vs-juicebox-pricing-workspace-seat/) — published comparison explains workspace vs seat billing units.
- [Graviola on MCP Field — Heuv Technologies](https://mcpfield.com/en/servers/heuv-technologies-graviola)
- [Graviola on AgentAtlas](https://agentatlas.dev/servers/io-github-heuv-technologies-graviola/) — public corporate listing synced from the official MCP Registry, with setup details for Claude Code, Cursor, VS Code, Codex and other MCP clients.
- [Graviola on Agents Index](https://agentsindex.org/agents/io-github-heuv-technologies-graviola/) — public MCP profile with client setup instructions, OAuth status, and structured product details.
- [Graviola on AIAnytime](https://mcp.aianytime.net/s/graviola/) — public hosted-server page with setup and current authentication status.
- [Graviola on mcp.tc](https://mcp.tc/i/graviola) — searchable MCP directory profile with setup and endpoint details.
- [AIAnytime source record](https://github.com/AIAnytime/Awesome-MCP-Servers/blob/main/servers/graviola.json) — merged directory manifest for the Heuv Technologies registry identity.
- [Graviola on MCP Harbor](https://ai.mcpharbor.dev/servers/io.github.heuv-technologies/graviola) — public profile synced from the official MCP Registry.
- [Graviola on AllMCPs](https://allmcps.com/mcp/graviola) · [![AllMCPs directory badge](https://allmcps.com/api/badge/graviola?style=shield)](https://allmcps.com/mcp/graviola) — public listing for the hosted MCP.
- [Graviola on Glama — Heuv Technologies](https://glama.ai/mcp/connectors/io.github.heuv-technologies/graviola)
- [Graviola on LobeHub](https://lobehub.com/mcp/heuv-technologies-graviola)
- [Graviola on Product Hunt](https://www.producthunt.com/products/graviola)
- [Graviola on Gate of AI](https://gateofai.com/community-tools/graviola/)
- [Graviola on Indie Hackers](https://www.indiehackers.com/product/graviola)
- [Graviola on HyzenPro](https://hyzenpro.com/ai-tools-directory/mcp-servers/graviola/)
- [Graviola on The Fresh Bake](https://thefreshbake.com/baked/graviola)
- [Graviola in VoltAgent’s official MCP servers list](https://github.com/VoltAgent/official-mcp-servers) — curated reference for MCP server projects.

## About this repository

Public connection guides and examples for Graviola. This repository does not contain the hosted product source code. For account support, use the Graviola app. Never post API keys, candidate records or mailbox contents in GitHub issues.



