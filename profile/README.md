# ParallelSandbox

ParallelSandbox gives your coding agent (Claude Code, Codex, any MCP client) a remote computer: an isolated Linux box with Docker, git, Node, Go, Python and Chromium on a virtual display. The agent drives it through MCP tools — start a box, sync or clone the repo, build, run your services, route the ones you changed while the rest keep talking to your own dev environment, take screenshots and recordings, read logs, stop. When a login, CAPTCHA or payment needs a person, the agent hands the live screen to you in the browser or the app and gets it back when you're done.

## Connect

Claude Code (HTTP):

```bash
claude mcp add --transport http parallelsandbox https://mcp.parallelsandbox.com/mcp --header "Authorization: Bearer psbx_YOUR_KEY"
```

Other MCP clients use the stdio adapter [`parallelsandbox-mcp`](https://www.npmjs.com/package/parallelsandbox-mcp): `npx -y parallelsandbox-mcp` with `PARALLELSANDBOX_API_KEY` set. The adapter also runs `sandbox_sync` and `sandbox_pull`, which move files between your machine and the box.

Get an API key at [app.parallelsandbox.com](https://app.parallelsandbox.com) → Account → API keys.

## For agents

- [llms.txt](https://parallelsandbox.com/llms.txt) — where to start
- [SKILL.md](https://parallelsandbox.com/skill/SKILL.md) — the skill file your agent follows
- Docs: [Quick start](https://parallelsandbox.com/en/docs/quickstart/) · [Tools](https://parallelsandbox.com/en/docs/tools/) · [Environments: connect your own dev](https://parallelsandbox.com/en/docs/environments/) · [Log SDK](https://parallelsandbox.com/en/docs/log-sdk/) · [Secrets](https://parallelsandbox.com/en/docs/secrets/)

## Examples

- [example-compose-app](https://github.com/parallel-sandbox/example-compose-app) — a multi-service docker compose app run in a box
- [example-web-with-logs](https://github.com/parallel-sandbox/example-web-with-logs) — browser errors sent to the log service with source maps

Boxes come in 1, 2, 4 or 8 units (one unit is 2 vCPU and 8 GB), billed by the minute; idle boxes freeze and are not billed while frozen. [Pricing](https://parallelsandbox.com/en/pricing/)

[parallelsandbox.com](https://parallelsandbox.com/en/) · [繁體中文](https://parallelsandbox.com/) · [日本語](https://parallelsandbox.com/ja/)
