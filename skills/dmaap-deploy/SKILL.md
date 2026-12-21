---
name: dmaap-deploy
description: Deploy and run apps on Dmaap (dmaap.com) - web apps, APIs, workers, cron jobs, Postgres, MySQL, MongoDB and Valkey databases - from a local folder, a GitHub repository or a Docker image, then read logs, fix and redeploy. Use when the user asks to deploy, host, publish, ship or put online a project on Dmaap, or asks why a Dmaap deploy failed.
license: MIT
metadata:
  homepage: https://dmaap.com
  docs: https://app.dmaap.com/llms.txt
---

# Deploy on Dmaap

Dmaap (dmaap.com) builds and runs apps from a folder, a GitHub repository or a public Docker image, and serves each web app at `https://<service>-<project>.dmaap.app`. It is not ONAP's DMaaP.

The full documentation, as Markdown, is listed at https://app.dmaap.com/llms.txt. Read the page you need from there when this file does not cover it.

## Choose the way to deploy

1. **Dmaap MCP tools are available** (tools such as `list_projects`, `deploy_git`, `deploy_image`, `get_logs`): use them. The hosted server at `https://app.dmaap.com/mcp` cannot upload a local folder; for a local folder use the CLI, or the local server `dmaap mcp`, whose `deploy_directory` tool can.
2. **Otherwise use the `dmaap` command line.** Check with `dmaap version`. If it is missing, install it for the user's account, without sudo:
   - macOS / Linux: `curl -fsSL https://app.dmaap.com/install.sh | sh`
   - Windows PowerShell: `irm https://app.dmaap.com/install.ps1 | iex`
3. **Log in** with `dmaap login`. It opens the browser, where the person approves it. Never ask for or handle their password. On a machine without a browser: `dmaap login --no-browser`.

## Before deploying a folder

Check these in the project, and fix them with the person's agreement:

- A web app must listen on the port in the `PORT` variable and on `0.0.0.0`, not only on `localhost`.
- Dmaap detects Node.js (`package.json`: runs `build` if present, then `start`), Python (`requirements.txt`), Go (`go.mod`), static sites (`index.html`), or builds a `Dockerfile` if there is one. Other start commands: a `Procfile` (`web:` / `worker:`), `platform.json`, or `--start "..."`.
- For Python, set the start command explicitly, e.g. `Procfile`: `web: gunicorn mysite.wsgi` (gunicorn reads `PORT` itself) or run uvicorn from code with `host="0.0.0.0", port=int(os.environ["PORT"])`.
- `.gitignore` is not read when uploading: a `.env` file in the folder would be uploaded. Move secrets into variables instead (below) and keep `.env` out of the folder.
- Files the app writes are lost on each deploy. Use a database, a bucket or a volume.

## Deploy

```bash
dmaap up -p <project> -s <service>              # the current folder
dmaap deploy -p <project> -s <service> --repo https://github.com/owner/repo.git
dmaap deploy -p <project> -s <service> --image caddy:2.10
dmaap up -p <project> -s jobs --worker --start "node worker.js"
dmaap up -p <project> -s report --cron "0 3 * * *" --start "node report.js"
```

Project names are unique across Dmaap; pick a specific one, not `default`. The command prints the address when the app is live. If the new version fails, the old one stays live.

## Databases, variables, domains

```bash
dmaap db create -p <project> --kind postgres db      # or mysql, mongodb, valkey
dmaap db attach -p <project> db -s <service>         # sets DATABASE_URL etc.
dmaap vars -p <project> -s <service> set KEY=value --sealed
dmaap redeploy -p <project> -s <service>             # variables apply with the next deploy
dmaap settings -p <project> -s <service> --pre-deploy "npm run migrate" --health-path /health
dmaap domains -p <project> -s <service> add www.example.com
```

## When a deploy fails

1. `dmaap logs -p <project> -s <service>` (or the MCP tool `get_logs`) and read the end of the build or runtime log.
2. Common causes: listening on `localhost` or a fixed port; a missing start command; `Function not implemented` / `Operation not permitted` (the app runs in a gVisor sandbox: no Docker-in-Docker, VPN, FUSE or kernel modules); out of memory (512 MB per service on Free, 2 GB on Hobby, 16 GB on Pro).
3. Fix the code, deploy again, and confirm the address answers.

## Ask before

Deleting services, projects or databases, restoring a backup over a database, turning on a database's public TCP proxy, and changing the plan or credit. Report the live address and anything the person must do (DNS records, payment) at the end.
