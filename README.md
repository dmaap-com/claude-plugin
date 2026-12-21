# Dmaap plugin for Claude Code

Deploy and run your apps on [Dmaap](https://dmaap.com) without leaving Claude Code. Ask in plain English, for example *"deploy this project on Dmaap"*, *"add a Postgres database"* or *"why did the last deploy fail? Fix it and deploy again"*, and Claude deploys, reads the logs, fixes the code and deploys again.

Dmaap is app hosting for web apps, APIs, workers, cron jobs and Postgres, MySQL, MongoDB and Valkey databases, from a folder, a GitHub repository or a Docker image. It is not related to ONAP's DMaaP.

## What it adds

- **The Dmaap MCP server** (`https://app.dmaap.com/mcp`): about 50 tools to deploy, read logs, set variables, manage databases and backups, domains, scaling and cron jobs. You log in through your browser with OAuth; there is no token to copy. A tool can never do more than your role in the workspace allows.
- **The `dmaap-deploy` skill**: tells Claude how to deploy on Dmaap: checking that the app listens on `PORT` and `0.0.0.0`, keeping `.env` files out of the upload, installing the `dmaap` command, creating databases and fixing failed deploys.

## Install

In Claude Code:

```text
/plugin marketplace add dmaap-com/claude-plugin
/plugin install dmaap@dmaap
```

Or from a terminal:

```bash
claude plugin marketplace add dmaap-com/claude-plugin
claude plugin install dmaap@dmaap
```

Then run `/mcp`, choose **dmaap** and log in. You need a Dmaap account; *Continue with GitHub* at [app.dmaap.com](https://app.dmaap.com) makes one on the Free plan.

Only want the MCP server, without the skill?

```bash
claude mcp add --transport http dmaap https://app.dmaap.com/mcp
```

## Deploy a local folder

The hosted MCP server cannot upload a folder from your computer. For that, Claude uses the `dmaap` command line, which the skill installs and logs in with your approval:

```bash
curl -fsSL https://app.dmaap.com/install.sh | sh     # macOS, Linux
irm https://app.dmaap.com/install.ps1 | iex          # Windows PowerShell
dmaap login
dmaap up -p my-project -s web
```

Or connect the local server, which can: `claude mcp add dmaap-local -- dmaap mcp`.

## Other AI tools

The skill in `skills/dmaap-deploy/SKILL.md` follows the [Agent Skills](https://agentskills.io) format, so other tools that read skills can use it too. Any MCP client can connect to `https://app.dmaap.com/mcp`. Install buttons for Cursor and VS Code are on [dmaap.com](https://dmaap.com/#for-ai-tools).

## Links

- Documentation: https://app.dmaap.com/docs (as Markdown for AI tools: https://app.dmaap.com/llms.txt)
- MCP tools: https://app.dmaap.com/docs/mcp
- Pricing: https://dmaap.com/#pricing
- Support: support@appzur.com
- Privacy: https://appzur.com/privacy-policy

Dmaap is maintained and run by [Appzur](https://appzur.com). This plugin is MIT licensed.
