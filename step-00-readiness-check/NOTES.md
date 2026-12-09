# Step 00 Notes

## Tool versions
- node: v24.23.0 (updated from v24.18.0 using fnm, because the bootcamp needs 24.22.1 or later)
- npm: 11.21.3
- git: 2.44.0.windows.1
- npx wrangler: 4.171.0

## My route
I am doing this bootcamp on the free route (the Zero-Cost AI Workflow), without a paid Claude plan.
- For check 7 I will use a free agent (OpenCode or Codex) instead of a Claude project, and I will record what I actually did.
- My shell is PowerShell, with fnm set up in my PowerShell profile.
- My fork: https://github.com/Sana-Farasat/learn-mcp

## Readiness checks

| Check | Passed? | What I read |
|-------|---------|-------------|
| 1. Git and GitHub | Yes | Will do commit, tag and push in GitHub Desktop |
| 2. The terminal | Yes | Nothing needed |
| 3. Reading TypeScript | Partly | I got answers 1 and 3 wrong at first. To re-read: 13.6, 14.2, 14.4, 14.5, 14.8, then retake the test |
| 4. HTTP, JSON and APIs | Yes | Nothing needed |
| 5. SQL basics | Partly | I misread customer_id in my first try. To re-read: 19.2 and 19.3, then retake the test |
| 6. Keeping secrets safe | Partly | I needed correction on .dev.vars, wrangler secret put, and revoking the key first. To re-read: 14.7, F0, F1, F6, 17.8 |
| 7. Working with Claude in a Claude project | Not done yet | Free route: set up OpenCode or Codex instead | 

## Check 2 answer
An environment variable only lives in the terminal session where it was set. A new window is a new session, so echo printed nothing.

## Check 3 answers
1. `checkStock({ sku: "A-1", quantity: 2.5 }, url)` returns `{ ok: false, message: "sku and a positive whole quantity are required" }`. The schema needs a whole number (`.int()`), and 2.5 is not one. `safeParse` gives `success: false`, so the first `if` runs and the function stops before `fetch`.
2. `await` is there because `fetch` takes time to get a response. `await` waits for it before the next line runs.
3. If the stock service answers 404, `res.ok` is false, so `if (!res.ok)` runs and it returns `{ ok: false, message: "Stock service answered 404" }`.

Note: I did not pass this on my own. I fixed answers 1 and 3 after step-by-step help, so I marked it Partly.

## Check 4 answers
I ran `curl.exe -i https://api.github.com/repos/panaversity/learn-mcp`.
- Status code: 200 OK
- content-type: application/json; charset=utf-8
- default_branch: main
- If the repo did not exist, I would expect 404.
- `Authorization: Bearer <token>` sends my secret key or token with the request. The server checks it and decides whether to allow me. Without it, a private endpoint answers 401.

## Check 5 answer
The query returns one row:

| name | sales |
|------|-------|
| Karachi Foods | 500 |

`WHERE o.total > 100` removes order 12 (total 50), which was Lahore Traders' only order, so Lahore Traders does not appear. Orders 10 and 11 both have customer_id 1, so `SUM` gives 300 + 200 = 500.
- Primary key: a column that gives each row its own unique identity (customers.id, orders.id).
- Foreign key: a column that points to another table's primary key (orders.customer_id points to customers.id).

My first try was wrong because I misread customer_id. After the correction, I understood that if the condition changes to `total > 40`, order 12 stays in and Lahore Traders shows 50.

## Check 6 answers
- `.gitignore` lines: `.dev.vars`, `.dev.vars.*`, and `!.dev.vars.example` (the example file is the exception and is kept in git).
- Locally, a Worker reads `NEON_URL` from the `.dev.vars` file.
- In production, it is set with `npx wrangler secret put NEON_URL`.
- If I push a real key to my public fork, I first revoke or rotate the key (make a new one) at the service. Adding the file to `.gitignore` does not help because the key stays in git history. After that I clean it out of the history and update `.dev.vars` and the production secret.

Note: I first answered this last question wrongly (I said add it to .gitignore), so I marked this check Partly.

## Free services I checked

Date checked: 2026-12-09. Route: the Zero-Cost AI Workflow, free plans only.

Already using, no plan upgraded: GitHub (public fork), Git + GitHub Desktop,
Node v24.23.0 (fnm), npm 11.21.3, Wrangler 4.171.0, OpenCode with free models,
claude.ai, ChatGPT, Neon Free.

What I actually checked today:
- **claude.ai free plan: one connector at a time.** I checked this myself.
  Effect on this bootcamp: every step has its own Worker and /mcp URL, so I add
  each step's connector in place of the last one, and I take that step's
  screenshots before swapping it out. Most testing goes through the MCP
  Inspector, so I swap the connector rarely. ChatGPT's free limit: to check at
  Step 01.
- **Neon Free: row limit hit.** An automation I set up kept writing rows until
  Neon refused more. Exact error: "You free limit has reached upgrade now".Then I stopped it and trying to deleting some rows. Effect: keep sample data small and delete rows a test
  writes.
- **Neon Free: branches.** One branch so far (the default one). How many the
  plan allows is not confirmed yet; I will check it in the Neon Console
  (the guide says 10 per project). Matters from Step 05, where each step gets
  its own branch.

Still to check at Step 01: the Cloudflare Workers free plan, and adding a
custom connector in both chat apps against a real server.

## Reflection
1. I learned how Cloudflare handles secrets: locally they live in the `.dev.vars` file (which git ignores), and for production I push them with `npx wrangler secret put`.
2. SQL basics were familiar, but I misread `customer_id` in my first try; after going through the query step by step I improved. TypeScript was a bit hard at first (I got two answers wrong), but after revising the function line by line I understood it much better.
3. Next I will set up a free AI agent (OpenCode or Codex) for check 7, and re-read the TypeScript, SQL and secrets sections, then retake those tests.
