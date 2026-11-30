# Hello CTO

**A technical cofounder for your AI-built app.**

Find what is blocking your launch, get a clear plan, and bring in a human developer through [Summon](https://summon.dev/) when you need one.

Hello CTO is an open-source skill for **Claude Code and Codex**. It works inside the project you open in your assistant. It can inspect the code you give it access to, investigate a problem, and prepare a developer brief with clear checks for completion.

**Early preview · v0.3.0.** See [test status](TESTING.md) before relying on the live quote integration.

## 1. Install

Choose your assistant. Paste its commands into your terminal. Requires Git and that assistant to be installed.

### Claude Code

```sh
mkdir -p ~/.claude/skills
git clone https://github.com/StuckInTheSand/hello-cto.git ~/.claude/skills/hello-cto
```

Open Claude Code in **your app's project**, then enter:

```text
/hello-cto Check my app. What is stopping me from shipping?
```

### Codex

```sh
mkdir -p ~/.agents/skills
git clone https://github.com/StuckInTheSand/hello-cto.git ~/.agents/skills/hello-cto
```

Start a new Codex chat in **your app's project**, then enter:

```text
Use $hello-cto to check my app. What is stopping me from shipping?
```

Already installed? Update with `git -C ~/.claude/skills/hello-cto pull --ff-only` or `git -C ~/.agents/skills/hello-cto pull --ff-only`, then start a new chat. These commands assume an unchanged Git installation; preserve your edits before updating.

## 2. Try it on a real problem

```text
People cannot finish signing up. Find the blocker, show me the evidence,
and explain the smallest useful fix. Do not change or publish anything yet.
```

Or:

```text
Review my checkout, signup and booking flows. Tell me what needs fixing first.
Turn the first verified blocker into a developer brief with acceptance checks,
developer notes and what is out of scope.
```

You can use project analysis without a Summon account. Your assistant's existing plan, usage charges and permissions still apply. A skill does not automatically grant access to your project or connect external services.

## 3. Want a human? Connect Summon

This step is optional. Summon provides the developer marketplace and quote flow.

**Claude Code:**

```sh
claude mcp add --transport http summon https://summon.dev/api/mcp
```

In Claude Code, run `/mcp`, select Summon and sign in.

**Codex:**

```sh
codex mcp add summon --url https://summon.dev/api/mcp
```

Follow the browser sign-in prompt. If it does not start, run `codex mcp login summon`.

You can leave payment permission off for this quote-only test. Authorize only the project access needed for your request. Then ask:

```text
Use Hello CTO to get a Summon quote for the first blocker.
Show me the developer brief, actual price and approval link.
Do not approve a job, pay, give a developer access or publish anything.
Ask before uploading any project files.
```

Hello CTO follows the connected server's current tools. A quote may take time or need answers from you. A catalogue starting price is not a final quote. Review the returned scope and price in Summon before deciding to book.

## What happens to my code?

Analysis uses your assistant's existing access and settings. Connecting Summon is separate. Uploading/importing a project shares the selected source with Summon; the skill should explain the intended source and use your authorization before sharing it. Keep secrets and unrelated files out of uploads. Installing this repository does not submit a job or charge your account.

## Help and feedback

- Skill missing? Check the install command completed, then open a fresh chat in your app's project.
- Summon tools missing? Check `/mcp` in Claude Code or `codex mcp list` in Codex and sign in again if needed.
- Quote failed? Keep the brief and report the error. Do not guess a price or repeatedly create drafts.
- [Report a problem](https://github.com/StuckInTheSand/hello-cto/issues/new): include your assistant/version, skill version, steps and a redacted error. Never post tokens, recovery codes, private source or private approval links.

[Claude Code skills](https://code.claude.com/docs/en/skills) · [Codex skills](https://developers.openai.com/codex/skills) · [Testing and limits](TESTING.md) · [MIT license](LICENSE)
