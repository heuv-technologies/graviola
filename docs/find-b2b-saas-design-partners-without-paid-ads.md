# How to Find B2B SaaS Design Partners Without Paid Ads

A practical workflow for an early-stage SaaS founder who needs relevant customer conversations before scaling distribution. Use a defined account list, inspect professional evidence, and prepare a small, specific invitation. People search can help identify whom to research; it cannot establish product fit, willingness to buy, or a customer outcome.

## 1. Define the design-partner hypothesis

Write one sentence describing the problem, the user who feels it, and the workflow your product changes. For example: “We are testing whether finance teams at 20–200-person B2B SaaS companies need a simpler way to reconcile usage-based invoices.” Treat this as a hypothesis until interviews or product use support it.

Set the learning goal before sourcing. Decide which questions a conversation should answer: how the team handles the workflow now, what triggers a change, which systems are involved, and what evidence would make a pilot useful. Do not describe a person as a design partner before they agree to participate.

## 2. Build a small target-account list

Choose a narrow segment you can serve. Record company name, source URL, why it may fit, and any uncertainty. Use public company information to validate size, market and product category. A professional profile search is not a substitute for company research and may not expose a reliable industry filter.

Start with 10–20 accounts, not a large scraped list. If the segment is too broad, split it by one factor such as company stage, business model, geography or a specific software stack. Keep the same inclusion rule across the list so you can interpret the result.

## 3. Find likely users and reviewers

Use Graviola through an authenticated MCP client or the REST API to search professional profiles by supported criteria such as role, company, location or skills. First inspect the current schema and workspace limits. A founder, operations lead, or functional manager may be a useful person to learn from, but title alone does not prove they own the workflow or budget.

Ask your assistant to propose a bounded search before running it:

```text
I am validating [problem] for [specific B2B SaaS segment]. Here are my target companies: [list].
Inspect the current Graviola search schema and propose supported company, role and location filters.
Suggest up to five people to research. Show the filters, expected credit use, assumptions and
unsupported requirements. Do not run the search, reveal contact data, save profiles or send email.
```

Review available work history and professional evidence for every result. Mark missing data as unknown. Exclude people whose profile does not connect to the workflow you are studying. Keep notes on why each person could provide relevant learning; do not label them qualified buyers without further evidence.

## 4. Prepare a research invitation

Make the invitation about learning, not a disguised sales claim. Explain who you are, the problem you are exploring, why you selected that person based on public professional context, the time requested and whether compensation or a pilot is actually offered. Do not imply that they will receive influence, a discount or a partnership unless those terms are real and defined.

Example prompt for a draft:

```text
Draft a short research invitation to this reviewed contact. Use only the role evidence and
company context I provide. Ask for a 20-minute conversation about [workflow] and say we are
validating an early product hypothesis. Do not claim the person has the problem, promise a
benefit, or call them a design partner. Show the recipient and full message. Do not send it.
```

An available work email is not proof that an address is verified, that a message was delivered, or that the person agreed to talk. Review the exact recipient, sender and draft. Outreach through Graviola requires an authorized connected mailbox and applicable plan permissions; follow your organization’s outreach and privacy policies.

## 5. Run a learning loop

Track each stage separately: accounts researched, profiles reviewed, relevant people retained, contact records available, invitations approved, provider-accepted messages, replies, conversations held, problem evidence and pilot agreements. Do not treat queued or accepted email as a reply, a meeting as product validation, or a pilot conversation as a paying customer.

After a few conversations, update one part of the hypothesis at a time. If respondents do not recognize the workflow, revisit the segment or problem. If they recognize it but already solve it effectively, investigate the gap before changing your pitch. Record contrary evidence as carefully as supportive comments. Do not publish interview findings or identifiable quotes without permission.

## 6. Decide when to test paid distribution

This workflow can create a focused path to customer discovery without starting with paid ads. It does not establish that paid media is unnecessary or that outbound will be cheaper. Compare channels using observed time, data and software cost, qualified conversations and meaningful next steps over the same period. Expand only when the audience, message and next step are clear enough to test.

## What this workflow can and cannot tell you

Graviola supports professional search, profile review, contact organization and authorized email workflows through MCP and REST API. Search results and contact availability depend on the current product, data coverage, workspace permissions and plan. The workflow can help prepare a small research list and reviewed invitation drafts. It cannot guarantee replies, interviews, design partners, first customers, revenue or a return on outreach.

See the [people-search and outreach guide](people-data-for-your-ai.md), [first-customer prospecting guide](https://graviola.dev/blog/first-customers-outbound-with-ai), [MCP connection instructions](connect.md), and [current product information](https://graviola.dev/product). Graviola is a product of [Heuv Technologies](https://github.com/heuv-technologies). Contact: [Toni](mailto:toni@graviola.dev).
