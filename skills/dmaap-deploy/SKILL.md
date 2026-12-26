---
name: dmaap-deploy
description: Deploy and run apps on Dmaap (dmaap.com) - web apps, APIs, workers, cron jobs, Postgres, MySQL, MongoDB and Valkey databases - from a local folder, a GitHub repository or a Docker image, then read logs, fix and redeploy. Use when the user asks to deploy, host, publish, ship or put online a project on Dmaap, or asks why a Dmaap deploy failed.
license: MIT
metadata:
  homepage: https://dmaap.com
  docs: https://app.dmaap.com/llms.txt
---

# Deploy on Dmaap

Dmaap (dmaap.com) builds and runs apps from a folder, a GitHub repository or a public Docker image, and serves each web app at an HTTPS address such as `https://<name>.dmaap.app`. It is not ONAP's DMaaP.

## The default: deploy from this chat

Deploy without sending the person anywhere else. They should not have to install anything, open a browser or leave this chat. **Read https://app.dmaap.com/docs/deploy-with-ai.md and follow it step by step**: it has the exact commands for sh (macOS, Linux, Git Bash on Windows) and for Windows PowerShell. In short:

1. **Signed in already?** A token may be saved in `~/.config/dmaap/config.json` (on Windows `%USERPROFILE%\.config\dmaap\config.json`), or set in `PLATFORM_TOKEN`. Check it with `GET https://app.dmaap.com/v1/me`. If it works, **do not deploy yet**: tell the person the account's e-mail address and ask whether it is theirs, because someone else may have signed in on this computer. Only on *yes* use it, and ask only once in a chat. On *no*, or if they are not sure, sign in with their own address (step 2), after telling them that this replaces the saved sign-in on this computer.
2. **If not, sign in with a code from the mail.** Ask the person for their e-mail address, and use only an address they typed in this chat. `POST /v1/auth/email-code` mails them a 6-digit code; they paste it here; `POST /v1/auth/email-code/verify` returns a token. Save it in the file above (never in the project, never printed). The first sign-in makes a Free account. There is no password.
3. **Check the project** (see below), and ask before the values in `.env` are used.
4. **Upload** the folder as a `.tar.gz` (without `.git` and `node_modules`) with `POST /v1/deploy?name=<name>`, and wait with `GET /v1/deploy/<id>?wait=90` until it is `live` or `failed`.
5. **If it failed,** read `diagnosis` in the answer, fix the code, and upload again with the same name (at most three rounds).
6. **If the app needs a database,** create and attach it in the same project with the person's OK (`POST /v1/projects/<project>/databases`, then `.../databases/db/attach`), then upload again.
7. Give the person the address and the dashboard link, https://app.dmaap.com.

**A public repository** (for example a Dmaap starter): clone it and deploy the folder in the same way, so the person stays in the chat. Its *Deploy on Dmaap* button (`https://app.dmaap.com/new?repo=...`) is the browser way: offer it only if they prefer that.

## Other ways, when they fit better

- **The Dmaap MCP tools** (`deploy_git`, `deploy_image`, `deploy_template`, `get_logs`, `list_projects` and more) work once the person has logged in through `/mcp`. Use them for what they are good at: repositories, images, templates, logs, variables, domains, scaling. The hosted server at `https://app.dmaap.com/mcp` cannot see local files, so deploy local folders from the chat as above. Don't ask the person to log in to MCP only to deploy a folder.
- **The `dmaap` command line,** only if the person asks for it or already has it logged in (`dmaap version`, `dmaap whoami`). It uses the same token file. Note: `dmaap up` uploads the whole folder and does not read `.gitignore`, so a `.env` file in the folder is uploaded too.

## Before deploying a folder

Check these in the project, and fix them with the person's agreement:

- A web app must listen on the port in the `PORT` variable and on `0.0.0.0`, not only on `localhost`.
- Dmaap detects Node.js (`package.json`: runs `build` if present, then `start`), Python (`requirements.txt`), Go (`go.mod`), static sites (`index.html`), or builds a `Dockerfile` if there is one. Other start commands: a `Procfile` (`web:` / `worker:`) or `platform.json`.
- For Python, set the start command, e.g. `Procfile`: `web: gunicorn main:app --bind 0.0.0.0:$PORT`, or `web: uvicorn main:app --host 0.0.0.0 --port $PORT`.
- Values that only work on the person's computer, such as `localhost` database addresses in `.env`, will not work online: say so.
- Files the app writes are lost on each deploy. Use a database, a bucket or a volume.

## When a deploy fails

1. Read the `diagnosis` of the deploy answer (or the MCP tool `get_logs`): `title`, `explanation`, `steps` and the log lines in `evidence`.
2. Common causes: listening on `localhost` or a fixed port; a missing start command; no database attached (`DATABASE_URL` missing); out of memory (512 MB per service on Free); `Function not implemented` / `Operation not permitted` (no Docker-in-Docker, VPN, FUSE or kernel modules).
3. If the cause looks like Dmaap's own, check `GET https://app.dmaap.com/v1/status` before changing code.
4. Fix the code, upload again with the same name, and confirm the address answers.

## Ask before

Deleting services, projects or databases, restoring a backup over a database, turning on a database's public TCP proxy, and changing the plan or credit. Report the live address and anything the person must do (DNS records, payment) at the end.
