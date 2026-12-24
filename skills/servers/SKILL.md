---
name: servers
description: Find, rent and manage ordinary servers (VPS) on Gozle. Use when the user asks Gozle for a server, compares server prices, or wants to start, stop or reboot one.
---

# Servers on Gozle

For a site, bot or app prefer the deploy skill: it needs no server.

- `servers` lists what the user already rents, with IP and status.
- `server_plans` searches plans by country or city, cores, memory, disk and price. Show two or three that fit, with the monthly price.
- `create_server` with purpose `plain` orders one. It spends the user's money: name the plan and the price, and wait for a clear yes.
- `server_power` starts, stops or reboots a server. Use it only when the user asked. Everything on that server goes offline meanwhile, and a stopped server is still billed.

Servers and projects can be deleted only by the user in the panel, https://app.gozle.org. Passwords are shown only there too: never ask the user to paste them into the chat.
