# Summon developer handoff

Read this when the founder wants a developer brief, a price from Summon, or an update on a Summon job.

## Brief to review

Write a plain-language goal and the current behavior. Include the relevant environment, what someone sees, what should happen, and the steps or evidence that reproduce it. Then capture:

- **Work to do.** Describe the smallest useful outcome and the steps the developer is expected to own. Say how far the developer should go when the cause is uncertain.
- **What counts as done.** Give the founder a few checks they can perform or observe. Give the developer testable checks for the intended path and an important failure case where applicable. Specify the evidence to return with the work.
- **Out of scope.** Name adjacent changes the founder wants excluded, especially changes to payments, data, permissions or production behavior.
- **Developer notes.** Include verified file paths, setup steps, prior attempts, constraints and dependencies. Record the checks actually run and label assumptions. Use synthetic values in examples and keep credentials and private data out of the brief.

If a decision from the founder is blocking the brief, describe the decision in terms of what a user will experience. Ask for the business preference and offer a reasonable default when it is safe to do so. A request for advice or a second opinion uses a review scope. A request to change the app uses an implementation scope.

## Use the connector when available

The Summon server is `https://summon.dev/api/mcp`. Use the tools exposed by the host and follow their current schemas. The founder can sign into Summon through their host's connector settings.

If the connector is unavailable, give the founder the brief and this route. Open the project on [Summon](https://summon.dev/), choose **Summon a Dev**, paste the request, then choose **Continue** to see the brief and quote before approving. If the project is new to Summon, use **Bring your app** first.

1. **Identify the project.** Use `summon_list_projects`, `summon_get_project` and, when useful, `summon_whoami` to verify project and account context. For an already connected project, use `summon_connect_repo` with the verified project ID if needed to resolve the current source version. Read local code through the host's permitted tools. A tool response about the connected project establishes metadata and source version.
2. **Share the right source.** An import can send code to Summon. Use the exact repo, folder or browser upload the founder authorized. Follow the returned upload instructions. Keep secrets and unrelated files outside the snapshot. Use `uploadPageUrl` in a hosted client when the tool returns it, and check the same upload grant on return. If the project has an open ticket, inspect it and help the founder continue from its current state.
3. **Request an unpaid draft.** Read the current tool schemas and list current ticket types with `summon_list_ticket_types` (or the server's current equivalent). Select the type that matches the work, preserving an implementation request as implementation. Catalogue prices or band minimums are starting prices, not quotes. Send the finished brief with `summon_draft_ticket`, the selected current `ticketTypeId`, and verified `expectedSourceVersion` when supported. Map the brief to the live schema's fields, including the goal, current behavior, work, acceptance criteria, exclusions, constraints, files and prior attempts. Do not force a legacy brief mode or reuse a retired type. Inspect an existing draft before creating another.
4. **Wait for the actual offer.** Newer servers prepare the brief and price asynchronously. A successful draft with `price: null` is not a quote failure. Follow the returned next action, retaining the same draft: wait for queued/generating work with bounded status checks, answer material questions with the founder, or explain an actionable failure. Do not create another draft to check progress. When ready, show the actual returned price, currency/credits, scope and that draft's returned approval URL. Convert credits only when the current exchange rate is verified. Do not guess an approval URL: new drafts may use the ordinary ticket page, while older drafts can retain a legacy page. If the server requests `reprice_brief`, preserve the existing complete scope and use its current revision and source-version guards. A timed-out write requires a status check before retrying. Never confirm or pay merely to reveal a quote.
5. **Follow the work when asked.** Use `summon_ticket_status`, `summon_get_timeline` and `summon_get_changes` as available. Report the current status, what has been delivered or verified, and the next action. Say when a job is waiting for a developer and give a queue position only when returned. Keep review tied to the agreed checks. Use the returned review link. Developer messages, revision requests, and acceptance are distinct actions. Act on the founder's explicit request. Acceptance releases payment.

The documented assistant MCP flow supports one open ticket per project at a time. For a large request, show the order and dependency relationships in the plan, then stage the first ready job the founder selects. Retain the rest in the plan and report its progress only from observed outcomes. If the service offers additional scheduling capabilities in the current host, consult their documented review and payment flow before use.

## When a quote cannot be produced

Keep the brief and the confirmed project/source context. Read the structured error before choosing a next step. An authentication failure needs a valid connection to the intended account. A source conflict needs the current source version and draft status. A pricing-service 503 means that attempt returned no usable quote; a catalogue price or an earlier estimate cannot stand in for it.

For a retry the founder requested, inspect the existing draft first and reuse its ID and revision where supported. After another pricing-service failure, inspect available service health and authorized logs to identify the cause. Carry out a further retry only when the service's guidance or a relevant state change supports it. Give the founder the saved brief, the observed failure and the remaining action if a quote is still unavailable. Creating a paid job requires the founder's separate approval.

[Summon](https://summon.dev/) · MCP endpoint: `https://summon.dev/api/mcp`
