# Hello CTO

**Find what’s stopping you from launching—with human developers built into the same flow.**

You built an app with AI. Hello CTO helps you work out what is keeping it from launch and get it fixed.

It is an open-source skill for **Claude Code and Codex**, backed by Summon’s AI agents and human developers. Open your project and ask: **“What’s stopping me from launching?”**

### From blocker to fix, in one conversation

1. **Find the blocker.** Hello CTO checks the code and user journey, investigates what is going wrong, and explains what matters first.
2. **Make the work clear.** It turns the findings into a developer brief with the scope, acceptance checks and what is out of scope.
3. **Bring in a human when needed.** Continue in the same conversation. With your Summon account connected, Hello CTO carries the brief into a request for human help. You approve the scope and price before the job starts; Summon handles the developer handoff, agreements and verification.

Human help is part of Hello CTO’s path from **“what’s broken?” to “let’s ship it.”** You do not need to start over and explain the problem again.

**Early preview · v0.3.0.** The skill and install checks have passed; end-to-end live quoting and the full Claude Code runtime test remain unverified. See [test status](TESTING.md).

## 1. Install

Choose your assistant. Paste its commands into your terminal. Requires Git and that assistant to be installed.

### Claude Code

```sh
mkdir -p ~/.claude/skills
git clone https://github.com/StuckInTheSand/hello-cto.git ~/.claude/skills/hello-cto
```

Open Claude Code in **your app's project**, then enter:

```text
/hello-cto Check my app. What is stopping me from launching?
```

### Codex

```sh
mkdir -p ~/.agents/skills
git clone https://github.com/StuckInTheSand/hello-cto.git ~/.agents/skills/hello-cto
```

Start a new Codex chat in **your app's project**, then enter:

```text
Use $hello-cto to check my app. What is stopping me from launching?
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

## 3. Continue from blocker to human help

When a fix needs a developer, keep going in the same conversation. Hello CTO uses the findings and brief you already worked through.

**One-time account setup:** connect Summon in your assistant using the commands below and sign in. After that, human help is available within the Hello CTO flow. You can investigate your project before connecting an account.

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
Hello CTO, help me get this blocker fixed by a human.
Use what we already found. Show me the scope, actual price and approval link.
Do not approve a job, pay, give a developer access or publish anything.
Ask before uploading any project files.
```

Hello CTO carries the context forward using the connected server’s current tools. It may ask for a few answers before the scope and price are ready. Review the returned scope and actual price in Summon before approving; a catalogue starting price is not a final quote.

## What happens to my code?

Analysis uses your assistant’s existing access and settings. Human help uses your authorized Summon connection. Uploading/importing a project shares the selected source with Summon; the skill should explain the intended source and use your authorization before sharing it. Keep secrets and unrelated files out of uploads. Installing this repository does not submit a job or charge your account.

## Help and feedback

- Skill missing? Check the install command completed, then open a fresh chat in your app's project.
- Summon tools missing? Check `/mcp` in Claude Code or `codex mcp list` in Codex and sign in again if needed.
- Quote failed? Keep the brief and report the error. Do not guess a price or repeatedly create drafts.
- [Report a problem](https://github.com/StuckInTheSand/hello-cto/issues/new): include your assistant/version, skill version, steps and a redacted error. Never post tokens, recovery codes, private source or private approval links.

[Claude Code skills](https://code.claude.com/docs/en/skills) · [Codex skills](https://developers.openai.com/codex/skills) · [Testing and limits](TESTING.md) · [MIT license](LICENSE)
