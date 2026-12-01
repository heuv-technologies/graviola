<p align="center"><a href="https://graviola.dev"><img src="https://graviola.dev/graviola-mcp.png" width="80" alt="Graviola"></a></p>

# Graviola

Find your next hire. Meet your next customer.

Graviola is a product of **Heuv Technologies**. Contact: **Toni** — [toni@graviola.dev](mailto:toni@graviola.dev).

People search, available contact data and email outreach infrastructure for your own AI. Your assistant plans, evaluates professional evidence and writes; Graviola retrieves data, organizes contacts and runs authorized workflows.

[Website](https://graviola.dev) · [Create an account](https://data.graviola.dev/signup) · [Connect your AI](https://data.graviola.dev/#developer) · [Product guide](https://graviola.dev/product)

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

[Connection guide](docs/connect.md) · [Codex CLI setup (English)](docs/codex-cli.md) · [Conectar Codex CLI (Português)](docs/pt-br/conectar-graviola-codex-cli.md) · [Gemini CLI setup and people-search guide](docs/gemini-cli.md) · [MCP connection diagnostics](docs/mcp-authentication-diagnostics.md) · [Workflow prompts](docs/workflows.md) · [REST API example](examples/usage.sh) · [People data and outreach tutorial](docs/people-data-for-your-ai.md) · [Python workspace example](examples/workspace_readonly.py)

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

[![MCP Index rank](https://mcp.kymatalabs.com/badge/io-github-heuv-technologies-graviola.svg)](https://mcp.kymatalabs.com/s/io-github-heuv-technologies-graviola)

Directory position on the MCP Index (dynamic badge; not a Google or Bing search ranking).

Graviola’s current Heuv Technologies publisher entry is [`io.github.heuv-technologies/graviola` in the official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers/io.github.heuv-technologies%2Fgraviola/versions/latest). The repository’s [`server.json`](server.json) declares the same publisher name, product website, and hosted MCP endpoint.

Some directories may still show the separate legacy identity `io.github.tonipcv/graviola`; that record belongs to the personal GitHub namespace and can contain older metadata. Use the Heuv Technologies entry above for current corporate publisher information. The hosted MCP endpoint requires OAuth 2.0 or a workspace-issued API key for protected operations; the endpoint does not offer anonymous access.


## Workflow guides

Practical guides on the Graviola website:

For setup across Codex CLI, ChatGPT, Claude, Cursor and Cline, see the [official MCP connection documentation](https://graviola.dev/docs/connect-your-ai).

- [How to Find Investors for Your Startup with AI](https://graviola.dev/blog/find-vc-investor-contacts-with-ai): Shortlist funds by market, stage and geography, review professional evidence and prepare authorized outreach. Graviola does not guarantee investor interest or funding.
- [Find podcast guests and prepare outreach](https://graviola.dev/blog/podcast-guest-outreach-with-ai)
- [Find early customers with AI-assisted prospecting](https://graviola.dev/blog/first-customers-outbound-with-ai)

- [People search MCP tutorial](https://graviola.dev/blog/people-search-mcp-tutorial)
- [Connect Graviola MCP to Cline with OAuth (English)](https://graviola.dev/blog/connect-graviola-mcp-to-cline)
- [Conectar o MCP do Graviola ao Cline com OAuth (Português)](https://graviola.dev/blog/conectar-graviola-cline-mcp-oauth)
- [Connect Graviola MCP to OpenAI Codex CLI with OAuth (English)](https://graviola.dev/blog/connect-graviola-mcp-to-codex-cli)
- [Conectar o MCP do Graviola ao OpenAI Codex CLI com OAuth (Português)](https://graviola.dev/blog/conectar-graviola-mcp-codex-cli)
- [People search REST API workflow](https://graviola.dev/blog/people-search-api-workflow)
- [Contact enrichment and work email statuses](https://graviola.dev/blog/contact-enrichment-work-email-guide)
- [Email sequence preparation and reply review](https://graviola.dev/blog/ai-email-sequence-tutorial)
- [AI recruiting sourcing walkthrough](https://graviola.dev/blog/ai-recruiting-sourcing-shortlist)
- [Evaluate contact data providers with a consistent sample](https://graviola.dev/blog/compare-b2b-contact-data-providers)

### MCP prospecting evaluation guides

- [MCP for B2B Prospecting: How to Evaluate People Search Servers](https://docs.graviola.dev/mcp-for-b2b-prospecting/) — compare protocol support, tool schemas, evidence quality, contact availability, authorization and workflow cost with a repeatable sample.
- [MCP para prospecção B2B: como avaliar servidores de busca de pessoas](https://docs.graviola.dev/pt-br/mcp-prospeccao-b2b-avaliar-servidores/) — checklist reproduzível para comparar protocolo, filtros, evidências, contatos, autorização e custo do fluxo.

### Specific use cases

- [How to find B2B SaaS design partners without paid ads](https://docs.graviola.dev/find-b2b-saas-design-partners-without-paid-ads/) — validate a narrow problem, build a target-account list and prepare research invitations without claiming guaranteed customers. ([Markdown source](docs/find-b2b-saas-design-partners-without-paid-ads.md))
- [Find founding engineers with Rust and PostgreSQL experience](https://graviola.dev/blog/find-founding-rust-postgresql-engineers)
- [Find payroll API partnership leaders for HRIS integrations](https://graviola.dev/blog/find-payroll-api-partnership-leaders)
- [Find podcast guests with usage-based SaaS pricing experience](https://graviola.dev/blog/find-podcast-guests-usage-based-pricing)
- [Research RevOps contacts for a HubSpot-to-Salesforce migration offer](https://graviola.dev/blog/find-revops-leaders-hubspot-salesforce-migration)
- [Find DevRel speakers for a RAG evaluation workshop](https://graviola.dev/blog/find-developer-relations-speakers-rag-evaluation)
- [Find B2B SaaS onboarding interview participants in customer success](https://graviola.dev/blog/find-customer-interview-participants-b2b-onboarding)
- [How to find fraud analytics engineers for a fintech team in Brazil](docs/hire-fraud-analytics-engineers-fintech-brazil.md) — prepare a five-profile shortlist using supported filters, evidence review and job-related criteria.
- [Find risk and fraud decision makers at Brazilian fintechs](https://docs.graviola.dev/find-risk-fraud-decision-makers-brazilian-fintechs/) — build a small B2B prospect shortlist from named accounts, supported role/company filters and reviewed evidence. ([Markdown source](docs/find-risk-fraud-decision-makers-brazilian-fintechs.md))
- [How to hire an analytics engineer with dbt and Snowflake in Brazil](https://graviola.dev/blog/hire-analytics-engineer-dbt-snowflake-brazil) — define role outcomes, use supported search filters and verify hands-on experience before building a shortlist.

## Guias em português

- [Como encontrar design partners para SaaS B2B sem anúncios pagos](https://docs.graviola.dev/pt-br/encontrar-design-partners-saas-b2b-sem-anuncios/) — valide uma hipótese, monte uma lista curta de empresas e prepare convites de pesquisa sem prometer clientes. ([fonte Markdown](docs/pt-br/encontrar-design-partners-saas-b2b-sem-anuncios.md))
- [Encontrar convidados de podcast sobre precificação por uso em SaaS](https://graviola.dev/blog/como-encontrar-convidados-podcast-precificacao-por-uso-saas)
- [Guia no site: líderes de RevOps para migração HubSpot–Salesforce](https://graviola.dev/blog/como-encontrar-revops-migracao-hubspot-salesforce)

- [Encontrar líderes de RevOps para uma oferta de migração HubSpot–Salesforce](docs/pt-br/encontrar-revops-migracao-hubspot-salesforce.md)

- [Buscar candidatos com sua própria IA via MCP](docs/pt-br/buscar-candidatos-com-ia-mcp.md)
- [Pesquisar contatos de investidores e convidados de podcasts](docs/pt-br/pesquisar-investidores-e-podcasts.md)
- [Usar MCP para encontrar profissionais e enriquecer leads B2B com IA](https://graviola.dev/blog/como-usar-mcp-para-enriquecimento-de-leads-b2b)
- [Como encontrar engenheiros de analytics de fraude para uma fintech no Brasil](docs/pt-br/contratar-engenheiro-analytics-fraude-fintech-brasil.md) — busca limitada, revisão de evidências e shortlist profissional.
- [Como encontrar decisores de risco e fraude em fintechs brasileiras](https://docs.graviola.dev/pt-br/encontrar-decisores-risco-fraude-fintechs-brasil/) — prospecção B2B com lista de empresas, filtros disponíveis e revisão profissional. ([fonte Markdown](docs/pt-br/encontrar-decisores-risco-fraude-fintechs-brasil.md))
- [Como contratar analytics engineer com dbt e Snowflake no Brasil](https://graviola.dev/blog/como-contratar-analytics-engineer-dbt-snowflake) — defina entregas do cargo, confirme filtros disponíveis e avalie experiência profissional antes da shortlist.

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

### Email outreach comparisons

- [Graviola vs Snov.io](https://graviola.dev/compare/snov-io) — compare lead finding, enrichment, verification and multichannel outreach workflows.
- [Graviola vs lemlist](https://graviola.dev/compare/lemlist) — compare coordinated multichannel engagement with assistant-operated people research and authorized email workflows.
- [Graviola vs Instantly](https://graviola.dev/compare/instantly) — compare outbound email campaign operations and lead intelligence with MCP-based people search and email workflows.
- [Graviola vs Apollo](https://graviola.dev/blog/graviola-vs-apollo) — compare MCP and AI-assistant workflows, people search, contact enrichment, recruiting and sales outreach using official product sources.

### Recruiting and developer API comparisons

- [Graviola vs Juicebox](https://graviola.dev/blog/graviola-vs-juicebox) — compare recruiting and sales workflows, MCP access, contact credits, CRM integrations and plan costs.
- [Graviola vs SeekOut](https://graviola.dev/compare/seekout) — compare candidate sourcing and ATS-connected recruiting workflows with assistant-operated search and shortlists.
- [Graviola vs hireEZ](https://graviola.dev/compare/hireez) — evaluate talent sourcing, CRM, screening and hiring workflows against a focused recruiting search workflow.
- [Graviola vs People Data Labs](https://graviola.dev/compare/people-data-labs) — compare person-data APIs and licensed feeds with an assistant-operated search and outreach workflow.

### Buying signals and prospecting comparisons

- [Graviola vs Revexa](https://graviola.dev/compare/revexa) — compare company-level hiring and funding signals with person-level search and authorized downstream workflows.

## Public directory listings

- [Official MCP Registry](https://registry.modelcontextprotocol.io/?q=io.github.heuv-technologies%2Fgraviola)
- [Graviola on AISO Tools](https://aisotools.com/tool/graviola)
- [Graviola on MCP Lantern](https://mcplantern.com/server/sub_193ffbe8ae96)
- [Graviola on The MCP Index](https://mcp.kymatalabs.com/s/io-github-heuv-technologies-graviola) — directory profile, current version and index-specific position.
- [Graviola on MCP Field — Heuv Technologies](https://mcpfield.com/en/servers/heuv-technologies-graviola)
- [Graviola on Glama — Heuv Technologies](https://glama.ai/mcp/connectors/io.github.heuv-technologies/graviola)
- [Graviola on Product Hunt](https://www.producthunt.com/products/graviola)
- [Graviola on Gate of AI](https://gateofai.com/community-tools/graviola/)
- [Graviola on Indie Hackers](https://www.indiehackers.com/product/graviola)
- [Graviola on HyzenPro](https://hyzenpro.com/ai-tools-directory/mcp-servers/graviola/)

## About this repository

Public connection guides and examples for Graviola. This repository does not contain the hosted product source code. For account support, use the Graviola app. Never post API keys, candidate records or mailbox contents in GitHub issues.



