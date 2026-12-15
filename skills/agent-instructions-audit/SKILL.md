---
name: agent-instructions-audit
description: Audits a CLAUDE.md, skill, agent prompt or system prompt for patterns that make current models worse, and rewrites it shorter with goals, reasons and a clear definition of done.
---

# Agent instructions audit

## Goal

Make an instruction file shorter and clearer so a capable model does better work with it. Current models follow instructions closely, so leftover habits from older models, such as shouting, step-by-step recipes and "double-check everything", now cost quality, time and money. Keep every rule that protects people or money.

This skill draws on Anthropic's public [prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices). The checklist and examples are original.

## When to use it

Use it when someone shares a CLAUDE.md, AGENTS.md, a SKILL.md, a custom assistant's instructions or an API system prompt and asks for a review, cleanup, audit or "why is my agent doing X".

## How to audit

1. **Read the whole file and say what it's for** in one sentence. If you can't, that's the first finding.
2. **Check it against `references/checklist.md`.** For each hit, note the line, why it hurts and the fix.
3. **Sort findings into three groups:**
   - **Remove:** text that adds nothing or pushes the model the wrong way.
   - **Rewrite:** a real need, said in a way that works worse than it could.
   - **Keep:** approvals, spending or usage limits, safety rules and anything the owner truly needs. Add a reason to each if it has none.
4. **Rewrite the file.** Lead with the goal and context, then the few rules that matter with their reasons, then what done looks like. Aim to cut at least a third of the length without losing a real requirement.
5. **Say how to check the result.** Suggest two or three tasks the owner can run before and after the change to compare.

## Output

1. A findings table: line, pattern, why it hurts, fix.
2. The rewritten file in full.
3. What you kept on purpose and why.
4. How to test the change.

`examples/before.md` and `examples/after.md` show a full audit on a made-up project.

## Done means

- Every finding names the line it came from.
- The rewrite keeps every approval, limit and safety rule from the original.
- The rewrite is shorter and states what done looks like.
