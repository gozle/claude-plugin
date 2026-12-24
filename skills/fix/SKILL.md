---
name: fix
description: Find out why a project on Gozle is down, failing to build or returning errors, and fix it. Use when the user says their Gozle project crashed, does not open, or got an outage email from Gozle.
---

# Fix a project that is down

1. Call `overview`. A project that is down is marked with the reason.
2. Call `deploy_status` for the last build and `logs` for the output of the running app.
3. Match the reason:
   - **Out of memory:** look for a leak first. If the app really needs more, call `resize` without `price_month` to get the new price and tell it to the user.
   - **Exits with a code:** find the first error in the log. Often it is a missing variable. `env_names` shows which names are set.
   - **Runs but does not answer:** check that it listens on `0.0.0.0` and the port from `PORT`.
   - **Broke after an update:** offer `rollback` so the site works while you fix the code. It does not change the database.
4. Fix the code in the folder, deploy it, and wait for `live` in `deploy_status`.
5. Tell the user in two sentences what was wrong and what you changed.

Do not restart again and again without finding the cause.
