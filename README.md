# Agent instructions audit

Reviews a CLAUDE.md, AGENTS.md, skill or system prompt for habits that make current models do worse work, such as shouting, step-by-step recipes and blanket double-checking. It returns a findings table, a shorter rewrite that keeps every approval and safety rule, and a way to test the change. It draws on Anthropic's public [prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices); the checklist and examples are original.

It's an [Agent Skill](https://agentskills.io): a folder with a `SKILL.md` file and supporting references. The same folder works in Claude, Claude Code, ChatGPT and Codex.

## Try it

After you install it, ask:

> Audit my CLAUDE.md and rewrite it.

The assistant picks the skill up when your request matches it. You can also name it.

## What's inside

```
skills/agent-instructions-audit/
  SKILL.md        The instructions the assistant follows
  references/     The audit checklist
  examples/       A made-up CLAUDE.md before and after an audit
dist/agent-instructions-audit.zip   The same folder, zipped for upload
.claude-plugin/   Lets Claude Code install it as a plugin
```

All examples are made up.

## Install

### Claude (web, desktop and mobile)

1. Download [`dist/agent-instructions-audit.zip`](dist/agent-instructions-audit.zip). Keep it zipped.
2. In Claude, open **Plugins** in the sidebar, choose **Add**, then **Upload plugin**, and pick the zip. If your sidebar shows **Customize** instead, go to **Customize > Skills**, choose **+**, then **Upload a skill**.
3. Skills need code execution. On a personal plan, turn on **Create and edit files** in **Settings > Capabilities**. On Team and Enterprise plans, an owner may need to allow skills.

### Claude Code

Install it as a plugin:

```
/plugin marketplace add amonsalveg/agent-instructions-audit-skill
/plugin install agent-instructions-audit@agent-instructions-audit-skill
```

Or copy the folder into your personal skills:

```
git clone https://github.com/amonsalveg/agent-instructions-audit-skill
cp -r agent-instructions-audit-skill/skills/agent-instructions-audit ~/.claude/skills/
```

### ChatGPT

1. Download [`dist/agent-instructions-audit.zip`](dist/agent-instructions-audit.zip). Keep it zipped.
2. On chatgpt.com, open **Plugins**, choose the **Skills** tab, choose **Add**, then **Upload from your computer**, and pick the zip.

Skills aren't on every ChatGPT plan. In Business, Enterprise and Edu workspaces, an admin may need to allow skill uploads. If you don't see the Skills tab, use the option under "Any other assistant".

### Codex

```
git clone https://github.com/amonsalveg/agent-instructions-audit-skill
mkdir -p ~/.agents/skills
cp -r agent-instructions-audit-skill/skills/agent-instructions-audit ~/.agents/skills/
```

Restart Codex, then type `/skills` to check that it loaded.

### Any other assistant

Copy the text of `SKILL.md` below the `---` lines into a project's or custom assistant's instructions, and add the files in `references/` as knowledge files.

## License

MIT. See [LICENSE](LICENSE).

Made by Andrés Monsalve.
