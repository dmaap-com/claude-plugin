# Dmaap plugin for Claude Code

Deploy and run your apps on [Dmaap](https://dmaap.com) without leaving Claude Code. Ask in plain English, for example *"deploy this project on Dmaap"*, *"add a Postgres database"* or *"why did the last deploy fail? Fix it and deploy again"*, and Claude deploys, reads the logs, fixes the code and deploys again.

Dmaap is app hosting for web apps, APIs, workers, cron jobs and Postgres, MySQL, MongoDB and Valkey databases, from a folder, a GitHub repository or a Docker image. It is not related to ONAP's DMaaP.

## What it adds

- **The Dmaap MCP server** (`https://app.dmaap.com/mcp`): about 50 tools to deploy, read logs, set variables, manage databases and backups, domains, scaling and cron jobs. You log in through your browser with OAuth; there is no token to copy. A tool can never do more than your role in the workspace allows.
- **The `dmaap-deploy` skill**: tells Claude how to deploy on Dmaap from the chat: signing you in with a code from your e-mail, checking that the app listens on `PORT` and `0.0.0.0`, asking before `.env` values are used, creating databases and fixing failed deploys.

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

Then say *"deploy this on Dmaap"*. Claude asks for your e-mail address and the 6-digit code Dmaap mails you, and puts the project online. If you have no account yet, that makes one on the Free plan. There is nothing else to install and no browser window to open.

To use the MCP tools as well (logs, domains, scaling and the rest), run `/mcp`, choose **dmaap** and log in once.

Only want the MCP server, without the skill?

```bash
claude mcp add --transport http dmaap https://app.dmaap.com/mcp
```

## Deploy a local folder

Claude deploys the folder you work in straight from the chat, with only `curl` and `tar`: it packs the folder, uploads it, waits until it is live and gives you the address. It follows [Deploy with an AI tool](https://app.dmaap.com/docs/deploy-with-ai), the same steps any AI coding tool can use. The hosted MCP server can't see files on your computer, so it isn't needed for this.

Prefer the command line? It works too, and uses the same login:

```bash
curl -fsSL https://app.dmaap.com/install.sh | sh     # macOS, Linux
irm https://app.dmaap.com/install.ps1 | iex          # Windows PowerShell
dmaap up -p my-project -s web
```

## Other AI tools

The skill in `skills/dmaap-deploy/SKILL.md` follows the [Agent Skills](https://agentskills.io) format, so other tools that read skills can use it too. Any MCP client can connect to `https://app.dmaap.com/mcp`. Install buttons for Cursor and VS Code are on [dmaap.com](https://dmaap.com/#for-ai-tools).

## Links

- Documentation: https://app.dmaap.com/docs (as Markdown for AI tools: https://app.dmaap.com/llms.txt)
- MCP tools: https://app.dmaap.com/docs/mcp
- Pricing: https://dmaap.com/#pricing
- Support: support@dmaap.com
- Terms: https://dmaap.com/terms/
- Privacy: https://dmaap.com/privacy/

Dmaap is run by TwoZero, in New Delhi, India. This plugin is MIT licensed.
