# Audit checklist

| Pattern | Looks like | Why it hurts | Fix |
|---|---|---|---|
| Shouting | IMPORTANT, MUST, CRITICAL, NEVER EVER, "be extra careful" | Current models follow plain instructions; emphasis makes them overreact and apply the rule where it doesn't fit | Say it once, plainly, with the reason |
| Recipes instead of goals | "First do X, then Y, then Z" for work that varies | Locks the model into steps that don't fit every case | State the goal, the constraints and what done means |
| Blanket double-checking | "Always double-check your work", "verify every step" | Adds time and cost with little gain | One check at the end against a clear definition of done |
| Forced delegation | "Always use a sub-agent for..." | Adds cost and loses context when the task is small | Let the model decide, or say when delegation helps |
| Rules without reasons | "Don't use library X" | The model can't judge edge cases | Add the reason: "Don't use X; it breaks our build on ARM" |
| Contradictions | Two rules that can't both hold | The model picks one at random | Decide which wins and delete the other |
| Stale facts | Old file paths, retired tools, past deadlines | Sends the model to things that no longer exist | Delete, or move to a file that's kept current |
| Duplication | The same rule in three files | They drift apart and contradict | Keep it in one place |
| Settings dressed as prose | "Never run rm -rf", "don't push to main" | Prose can be missed; settings can't | Move it to permissions, hooks or branch protection, and keep a one-line note |
| Vague skill description | "Helps with documents" | The model can't tell when to use the skill | Say what it does and when to use it, in under 200 characters |
| Secrets | API keys, passwords, tokens | Anyone with the file has them | Remove and rotate; use environment variables |
| Persona fluff | "You are a world-class senior 10x engineer" | Adds words, changes little | Replace with the context the model actually needs |
| No definition of done | Nothing says when the work is finished | The model stops early or never stops | Add two or three checkable done criteria |

Always keep: human approvals, spending and usage limits, safety and privacy rules, and legal or compliance requirements.
