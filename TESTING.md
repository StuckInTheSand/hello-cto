# Test status

Version 0.3.0 · November 30, 2026 · early preview

This version updates the handoff instructions to read the connected server's current ticket catalogue, support asynchronous pricing, retain existing drafts, and use returned approval links. It does not include a Summon account or credentials.

## Verification

- Package validation: pending.
- Install commands: pending clean-directory verification.
- Codex skill discovery and behavioral check: pending.
- Claude Code runtime test: not yet performed on an authenticated Claude Code client.
- Live unpaid quote: pending. A previous integration test returned a pricing-service 503. Do not present that attempt as a successful quote.

## Test before sharing broadly

1. Install into a clean supported skill directory and start a fresh chat in a project you own.
2. Ask for a blocker investigation. Confirm the answer cites inspected evidence and separates assumptions from verified behavior.
3. Ask for a developer brief. Check the goal, work, acceptance checks, exclusions and developer notes.
4. Connect Summon with your own account and the least permissions needed. Verify the correct project and source version before requesting an unpaid quote.
5. Check queued states and any questions. A quote passes only when a ready price and the matching review URL are returned and the review page opens for the correct account.
6. Stop before payment, job approval, developer access or production publishing.

For a failure, report assistant/version, skill version, environment, timestamp, reproduction steps and a redacted error. For a timeout, inspect the existing draft before retrying. Do not post private project data or authorization links publicly.
