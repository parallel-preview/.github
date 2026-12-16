# ParallelPreview

ParallelPreview puts the versions your AI hands over in one row on the web, nothing to install: open one, use it like a real user, talk and circle what's wrong, and the AI makes the next one. Versions from tasks your AI runs at once all land there, and you can pass one waiting for you to someone else to try.

Each task is built and checked in its own environment, a box (Docker, a browser on a virtual display, screenshots and screen recordings), that your own AI drives through MCP tools; a person can take over its screen when a step needs them.

## Connect

Claude Code:

```bash
claude mcp add parallelpreview -- npx -y parallelpreview-mcp
```

Codex:

```bash
codex mcp add parallelpreview -- npx -y parallelpreview-mcp
```

The stdio adapter [`parallelpreview-mcp`](https://www.npmjs.com/package/parallelpreview-mcp) signs in with OAuth in the browser, no API key needed, and moves files between your machine and the box (`sandbox_sync`, `sandbox_pull`). Other ways to connect are in the [Quick start](https://parallelpreview.com/en/docs/quickstart/).

## For agents

- [llms.txt](https://parallelpreview.com/llms.txt): where to start
- [SKILL.md](https://parallelpreview.com/skill/SKILL.md): the skill file your agent follows
- Docs: [Quick start](https://parallelpreview.com/en/docs/quickstart/) · [How it works](https://parallelpreview.com/en/docs/how-it-works/) · [Tools](https://parallelpreview.com/en/docs/tools/) · [Environments: connect your own dev](https://parallelpreview.com/en/docs/environments/) · [Log SDK](https://parallelpreview.com/en/docs/log-sdk/) · [Secrets](https://parallelpreview.com/en/docs/secrets/)

## Examples

- [example-compose-app](https://github.com/parallel-sandbox/example-compose-app): a multi-service docker compose app run in a box
- [example-web-with-logs](https://github.com/parallel-sandbox/example-web-with-logs): browser errors sent to the log service with source maps

[Pricing](https://parallelpreview.com/en/pricing/)

[parallelpreview.com](https://parallelpreview.com/en/) · [繁體中文](https://parallelpreview.com/) · [日本語](https://parallelpreview.com/ja/) · [한국어](https://parallelpreview.com/ko/) · [Tiếng Việt](https://parallelpreview.com/vi/)
