# Gozle for Claude

![Gozle](./.claude-plugin/icon.png)

Say "deploy this project" and Claude puts it online on [Gozle](https://gozle.org): it uploads the code, builds it, turns on HTTPS and gives you the address. Claude can also read logs, fix a crashed project, connect a domain or PostgreSQL, and rent a server.

## Install

```
/plugin install gozle --marketplace gozle/claude-plugin
```

The first time Claude uses Gozle, a browser window opens. Sign in with your email or Google, choose what Claude may do and how much it may spend per month, and click Allow. You need a Gozle account. New projects and servers are paid from your Gozle balance; prices are at https://gozle.org.

## Try it

- Deploy this project on Gozle
- My shop on Gozle is down, find out why and fix it
- Add a PostgreSQL database to my project and connect it
- Find me a server in Germany with 4 GB of memory under $15 a month

## What is inside

- Three skills: `deploy`, `fix` and `servers`. They are plain text instructions.
- One remote MCP server, `https://api.gozle.org/mcp`, run by Gozle. Sign-in uses OAuth, and the plugin stores no keys.

The plugin has no hooks, no local programs and no dependencies.

## What it sends

- **Your code.** When you ask to deploy, Claude runs a `curl` command returned by Gozle. It packs the project folder and uploads it to `api.gozle.org` through a one-time link. `.env` files are left out.
- **Variables you approve.** Claude passes their values to Gozle, where they are stored encrypted. They cannot be read back through the plugin.
- **Tool calls**, such as a project name or a server size. Gozle does not receive your conversation.

Our copy of the uploaded archive is deleted after the build. More in the [privacy policy](https://gozle.org/legal/privacy).

## Safety

- Claude names the price and asks before it orders anything. You can turn on automatic hosting yourself, with a monthly limit.
- Projects and servers can be deleted only by you, in the panel.
- You can disconnect Claude at any time at https://app.gozle.org/ai.

## Help

Documentation: https://gozle.org/docs/projects. Email: support@gozle.org.
