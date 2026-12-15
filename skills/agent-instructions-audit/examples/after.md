# Audit result (made up)

## Findings

| Line | Pattern | Why it hurts | Fix |
|---|---|---|---|
| "You are a world-class senior..." | Persona fluff | Adds words, changes nothing | Replace with what the project is |
| "IMPORTANT: You MUST ALWAYS... CRITICAL!!!" | Shouting | Makes every rule feel equally urgent | Remove |
| Workflow steps 1 to 6 | Recipe, forced sub-agent, double-checking | Reading every file and delegating every change wastes time on small tasks | Goal plus a definition of done |
| "NEVER use moment.js" | Rule without a reason | The model can't judge edge cases | Add the reason |
| legacy-ui vs ui | Contradiction | The model picks one at random | The owner confirmed src/ui is current |
| "NEVER EVER push to main" | Setting dressed as prose | Can be missed | Branch protection on main, plus one line here |
| "Be extra careful with the database" | Vague shouting | Says nothing specific | Name the actual rule: migrations only, never edit production data |
| The API key | Secret | Anyone with the file has it | Remove, rotate, use an environment variable |
| The demo date | Stale fact | Becomes wrong after the date | Remove |

## Rewritten file

```
# Project

A web app for small gyms to manage class bookings. Next.js front end, Postgres database, Playwright tests.

## How we work
- New screens use components from src/ui. src/legacy-ui is being retired.
- Dates use date-fns. We dropped moment.js because of bundle size.
- Database changes go through a migration in db/migrations. Never edit production data directly.
- main is protected. Work on a branch and open a pull request.
- The maps API key is in the MAPS_API_KEY environment variable.

## Done means
- The change works in the browser for the flow it touches.
- `npm test` passes, and new behavior has a test.
- The pull request says what changed and how you checked it.
```

## Kept on purpose

- The ban on pushing to main, backed now by branch protection.
- The database rule, made specific.

## How to test the change

Run the same two tasks with the old and new file, for example "add a waitlist to full classes" and "fix the date shown on the booking page". Compare time, cost, and whether the result follows the project's rules.
