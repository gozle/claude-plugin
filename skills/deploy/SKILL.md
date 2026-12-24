---
name: deploy
description: Deploy the current project folder to Gozle hosting, or update a project that already runs there. Use when the user asks to deploy, publish, host or update their site, bot or app on Gozle.
---

# Deploy a project to Gozle

1. If the folder has a `.gozle` file, it holds the project id. Use it. Otherwise call `overview` and compare the existing projects with the folder name, `package.json` and README. Ask the user only when several projects could match.
2. Check that the app can run: it must listen on `0.0.0.0` and on the port from the `PORT` variable. Node, Python, Go, PHP and static sites build without setup. Anything else needs a `Dockerfile`.
3. Find the environment variables the code reads. Never upload `.env` files. Tell the user which names you are about to send, then pass the values with `set_env`. If the app needs PostgreSQL, call `add_database`; its address appears in `DATABASE_URL`.
4. Call `deploy`. It returns a shell command that packs this folder and uploads it to api.gozle.org. Run it inside the project folder.
5. Call `deploy_status` until the status is `live` or `failed`. On failure read the error and the log, fix the code and deploy again. The previous version keeps running.
6. Give the user the URL.

## Money

If there is no place for the project yet, call `server_options`. Tell the user the monthly price and wait for a clear yes before you pass `price_month`. If the user turned on automatic hosting with a monthly limit on the Gozle permission page, the first deploy creates a place within that limit. Tell them what was created and what it costs.

Never claim that something is free unless the tool result says so.

## Files that survive

Only files written to `/data` survive an update. If the app keeps SQLite or uploads elsewhere, move them to `/data` or use PostgreSQL, and tell the user about it before the first deploy.
