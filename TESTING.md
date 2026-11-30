# Test status

Version 0.3.0 · November 30, 2026 · early preview

This version updates the handoff instructions to read the connected server's current ticket catalogue, support asynchronous pricing, retain existing drafts, and use returned approval links. It does not include a Summon account or credentials.

## Verification

- Package validation: passed the skill validator, relative-link check, file allowlist and credential-pattern scan.
- Install commands: both documented skill directories passed clean anonymous clones of this public repository; the skill and reference resolved correctly.
- Codex skill discovery and behavioral check: passed on Codex CLI 0.171.0-alpha.13.2 in a fresh synthetic project. It loaded v0.3.0, reproduced blocked-storage navigation, and returned a grounded brief with acceptance checks and exclusions. No files were changed or external services contacted by that fixture test.
- Claude Code runtime test: not yet performed on an authenticated Claude Code client.
- Live unpaid quote: blocked at customer authentication on November 30. The live server was reachable, but its authorization page rejected the active account because MCP connections require a customer account. No draft or charge was created in this attempt. A prior November 18 attempt returned a pricing-service 503. Neither attempt verifies live quote success.

## Test before sharing broadly

1. Install into a clean supported skill directory and start a fresh chat in a project you own.
2. Ask for a blocker investigation. Confirm the answer cites inspected evidence and separates assumptions from verified behavior.
3. Ask for a developer brief. Check the goal, work, acceptance checks, exclusions and developer notes.
4. Connect Summon with your own account and the least permissions needed. Verify the correct project and source version before requesting an unpaid quote.
5. Check queued states and any questions. A quote passes only when a ready price and the matching review URL are returned and the review page opens for the correct account.
6. Stop before payment, job approval, developer access or production publishing.

For a failure, report assistant/version, skill version, environment, timestamp, reproduction steps and a redacted error. For a timeout, inspect the existing draft before retrying. Do not post private project data or authorization links publicly.
