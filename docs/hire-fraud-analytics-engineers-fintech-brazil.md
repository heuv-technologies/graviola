# How to Find Fraud Analytics Engineers for a Fintech Team in Brazil

Use this workflow to build a small, evidence-based shortlist for a fraud analytics or transaction-risk role at a Brazilian fintech. It separates searchable professional criteria from facts that need human review. This is an illustrative recruiting workflow, not a customer result or a claim that Graviola has access to every profile.

## Define the role before searching

Write down the work the person will do in the first six months. For example:

- Analyze card, Pix or account events to help investigate fraud patterns.
- Build and maintain SQL models or analytics workflows.
- Partner with risk operations, product and data engineering.
- Explain the limits and false-positive costs of a proposed signal.

Choose only requirements that matter to the role. Possible search terms include `fraud analytics`, `risk data analyst`, `fraud data scientist`, `payments risk`, `SQL`, `Python` and `dbt`. These are terms to test against Graviola's current search schema; do not assume every term is a supported filter.

For this example, the target is a professional whose available work history supports analytics experience and at least one relevant risk or payments responsibility. Brazilian location is an operational constraint. Remote-work availability, current job-search status and willingness to change jobs must be confirmed separately.

## Prepare a bounded search

Connect Graviola through the [official MCP connection guide](https://graviola.dev/docs/connect-your-ai). Confirm the intended account, workspace and current allowances before spending search credits.

Ask your AI to prepare, but not run, a search:

```text
I am hiring a fraud analytics engineer for a Brazilian fintech.
The role uses SQL and Python to analyze payment or account risk and works
with risk operations and product teams. Help me prepare a search for at
most five professionals in Brazil. Use only role, location and skill
filters that the current Graviola schema supports. Show which criteria
are direct filters, which are search terms, and which require reviewing
profile evidence. Do not execute the search yet.
```

Check that the proposed filters match the actual role. If `dbt`, fraud detection or payment experience is not a supported filter, keep it as a review criterion instead of treating a keyword match as proof.

## Search a small batch and review evidence

After approving the proposed criteria, run one search limited to five profiles. Save its search reference and shortlist only profiles with relevant evidence. If the results are sparse, broaden one criterion at a time, such as accepting `risk data analyst` alongside `fraud analytics engineer`. Do not drop every requirement at once.

For each profile, record:

| Review field | Evidence to capture |
| --- | --- |
| Role match | Title and work-history details that support analytics responsibilities |
| Risk or payments experience | Specific duties or products described in the available profile |
| Technical skills | SQL, Python or dbt evidence, if present; otherwise mark unknown |
| Location | Available location evidence and the date checked |
| Unknowns | Current availability, remote-work preference, scope of ownership and unlisted skills |
| Decision | Advance, review later or exclude, with a job-related reason |

A title match alone does not prove fraud expertise. A fintech employer does not prove that a person worked on payments risk. Do not infer a missing skill, current availability or a candidate's interest.

## Keep the shortlist auditable

Save selected profiles to a Graviola project with a role-specific name such as `Brazil fraud analytics engineer`. Keep the search criteria and review notes beside the shortlist. Limit access to people involved in the hiring process and follow your organization's retention rules.

Do not use sensitive personal traits as search proxies. Compare candidates against the same job-related criteria, and ask a human reviewer to assess the actual evidence before making a hiring decision.

## Reveal contact details only after review

Profile search and contact retrieval are separate actions with separate allowances. Select the people who meet the evidence bar first, then inspect the available contact action and plan limits. An email address may be unavailable or unverified; do not invent one. Draft outreach using only reviewed professional evidence, and ask an authorized recruiter to review the recipient and message before any send action.

This guide does not send email or make an employment decision. Graviola provides available professional data and workflow tools; it does not guarantee profile coverage, contact availability, candidate interest or hiring outcomes.

## Measure the recruiting workflow

Track these stages separately:

1. Search criteria proposed and approved.
2. Profiles returned and actually reviewed.
3. Evidence-qualified people added to the shortlist.
4. Contact details requested and returned with their actual status.
5. Messages drafted, approved and sent.
6. Replies, screening calls and interviews recorded by the recruiting team.

A profile returned by search is not a qualified candidate, a sent message is not a delivered message, and an interview is not a hire. Compare results across searches only when the role criteria and review method are similar.

## Common questions

### Can Graviola filter directly for fraud detection experience?

Only if the current search schema exposes an applicable filter. Otherwise, use supported role, location or skill filters and review the available work-history evidence; mark unconfirmed experience as unknown.

### Does a fintech profile prove payments-risk experience?

No. Review the person's documented responsibilities and products. Company-sector evidence alone is not enough.

### Does the search tell me who is available to interview?

No. Availability and interest require a direct, appropriate conversation.

## References

- [Graviola product guide and current limits](https://graviola.dev/product)
- [Search and profile review documentation](https://graviola.dev/docs/review-profiles)
- [People search and email workflow guide](people-data-for-your-ai.md)
- [Connect Graviola MCP to Codex CLI](codex-cli.md)

This repository documents the hosted service. It does not include the private server implementation or candidate data.
