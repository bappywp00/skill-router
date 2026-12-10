# Skill Router

**Stop telling your AI agent which skill to use. Let it route itself.**

Most people who install agent skills end up with hundreds of them — and an agent that still picks the wrong one, or none at all. Skill Router is a small pack of eight skills that fixes the *selection* problem: the agent clarifies the task, searches its whole skill library, stacks the best skill for each part of the work, shows you the plan, and only then starts.

Works with **Claude Code, OpenCode, Codex, Gemini CLI** (native `SKILL.md`), and with **ChatGPT, Claude.ai and Gemini on the web** (copy-paste prompts included).

## The eight skills

| Skill | What it does |
|---|---|
| `skill-router` | The core. Understands the task, searches all installed skills, picks and ranks the best matches. Never asks you which skill to use. |
| `clarify-first` | Before starting: what do you want, why, and who is it for? Asks only what would change the result. |
| `approval-gate` | Shows the plan and the chosen skill stack, waits for your OK. Trivial tasks collapse into one line. |
| `skill-stacking` | One skill per aspect of the task — e.g. a website gets design + anti-slop + SEO, not one generic skill. |
| `safe-skill-install` | Install skills from GitHub the safe way: markdown only, no scripts, no hooks, nothing executed. |
| `local-business-website` | Landing pages for local services that earn calls: colour, layout, honest trust, contact placement. |
| `local-seo-basics` | Local search essentials: service-area pages, one correct phone number, live-checked links. |
| `anti-ai-look` | Final polish pass so AI-built design does not look AI-generated. |

## What's new in this version (v2)

This pack was rebuilt from a real daily workflow and then improved beyond it:

- **Scoring rubric** — candidate skills are ranked by fit, specificity, recency and cost, not just keyword match
- **Token budget rule** — advertise a shortlist, load full skills on demand; hundreds of installed skills should not cost you context on every step
- **Conflict priority** — when two skills disagree: your direct instruction > safety > process skill > domain skill
- **No-match fallback** — if nothing fits, the agent says so and proposes the closest alternative instead of forcing a bad skill
- **Verification step** — "done" means checked, with evidence, not just claimed
- **Permission tiers** — read-only work proceeds; anything that sends, publishes, deletes or spends waits for approval
- **Language matching** — replies in the user's language, even when the skills are written in English

## Install

### Claude Code
```bash
git clone https://github.com/YOUR-USERNAME/skill-router.git
cp -r skill-router/skills/* ~/.claude/skills/
```

### OpenCode
```bash
git clone https://github.com/YOUR-USERNAME/skill-router.git
cp -r skill-router/skills/* ~/.config/opencode/skills/
```

### Codex / Gemini CLI / other SKILL.md agents
Copy the folders in `skills/` into your agent's skills directory, or drop `AGENTS.md` (Codex, OpenCode) / `GEMINI.md` (Gemini CLI) into your project root.

### ChatGPT, Claude.ai, Gemini (web)
These don't install skills. Open `prompts/universal-prompt.md`, copy the text, and paste it into a Custom GPT, a Claude Project, a Gemini Gem, or the start of a chat.

## Example

> **You:** Make a landing page for my roofing company.
>
> **Agent:** Quick check first — is this to get quote requests, or just to show services? And which city?
>
> *(after your answer)*
>
> Plan: hero + services + quote form + FAQ.
> Skills I'll stack: `frontend-design` (layout), `impeccable` (so it doesn't look AI-made), `seo-local` (city search), `copywriting` (headlines).
> Shall I start?

Notice what didn't happen: you never named a skill, and nothing was built before you approved the plan.

## Principles

1. The user names the outcome, never the tool.
2. Clarify before building; a wrong guess costs more than a question.
3. Small, composable skills beat one giant pack.
4. Nothing executable gets installed without being read first.
5. Report honestly — what was checked, what wasn't, what remains.

## License

MIT — use it, fork it, improve it.

*Made by Learn AI.*
