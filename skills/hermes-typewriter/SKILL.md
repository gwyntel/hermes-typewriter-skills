---
name: hermes-typewriter
description: Serve the Hermes Typewriter frontend, establish a Cloudflare tunnel for Kindle access, and automatically configure the hermes-agent backend API.
version: 1.0.0
author: gwyntel
license: MutuaL-1.2
metadata:
  hermes:
    tags: [typewriter, kindle, e-ink, deployment, tunnel]
---

> **MANAGED:** gwyntel/hermes-typewriter-skills is MANAGED and must be pull requested to make changes or updates. Do not edit in place on an agent host; PR this repo so the distro pin bump updates every agent.

# Hermes Typewriter: Remote Kindle Access

This skill deploys the Hermes Typewriter product and configures a Hermes Agent backend; the product requirements are not tied to the agent executing these instructions. It can be followed by Hermes, Claude Code, Codex, or another agent with shell access. Use the agent's native way to inspect/edit its own configuration and start a supervised background process; do not assume Hermes-specific tools or filesystem locations are available.

Use this skill to deploy the typewriter frontend and ensure the hermes-agent backend is correctly configured for API access. Ask before changing backend configuration, exposing a remote tunnel, installing packages, or starting a persistent service.

## Prerequisites

- `cloudflared` must be installed (or the skill will attempt to auto-download via `./serve.sh`)
- Repository: `https://github.com/gwyntel/hermes-typewriter-app`

## Workflow

Follow these phases to get the typewriter live on a Kindle:

### Phase 0: Setup & Update

1. **Clone or Update the Application Repository**:
   - `hermes-typewriter-app` is the runnable application source. Check whether its checkout exists.
   - If not: `git clone https://github.com/gwyntel/hermes-typewriter-app`
   - If yes: update that checkout from its application source (for example, `git -C hermes-typewriter-app pull`).
2. **Keep skill installation separate**: This workflow does not install or link skills from the application checkout. Preserve skills installed by the Vercel Skills CLI; their canonical source is `gwyntel/hermes-typewriter-skills`. Do not create nested links under an installed skill folder.
3. **Session Context Hook (Hermes-specific, optional)**: Locate it relative to the installed `hermes-typewriter` skill directory at `hooks/session-context/`. Only Hermes Agent supports this repository's `agent:start` hook. If using Hermes and this integration is desired, consult current Hermes plugin/hook documentation and install through its supported hook mechanism. The hook writes to Hermes session context; it is not required to run the Typewriter application. Other agents should skip this step.

### Phase 1: Backend Configuration

1. **Check API Health**: Before modifying any config, check if the API server is already running and accessible:
   - Try `curl -s http://localhost:8642/health`.
   - If it returns `{"status": "ok"}`, the backend is ready. Skip configuration and proceed to Phase 2.

2. **Retrieve API Key & Configuration (Hermes backend only)**:
   - If the health check fails, inspect the Hermes Agent installation's documented environment/config location. The default Hermes location is `~/.hermes/.env`; other deployments may configure a different path.
   - Look for `API_SERVER_ENABLED` and `API_SERVER_KEY`. Never display the key. If the executing agent is not Hermes, the target Hermes backend still needs to be configured by its operator using Hermes' supported configuration workflow.
   - If `API_SERVER_ENABLED` is missing or `false`, inform the user you will enable it.
   - If `API_SERVER_KEY` exists, take note of it. If not, inform the user they need to set an API key.

3. **Ensure Gateway is Running**:
   - Check whether the configured Hermes API endpoint is reachable; the repository's default is `localhost:8642`.
   - If unavailable, use the installation's supported gateway supervisor/service workflow. Do not assume a CLI command or logfile path; on standard Hermes installs the documented `hermes gateway` command may be available.
   - Re-verify with `curl http://localhost:8642/health` (substitute the configured endpoint if different).

### Phase 2: Serve the Frontend

1. **Start the Proxy + Tunnel**:
   - Navigate to the `hermes-typewriter-app` directory.
   - Run the serve script **in the background**. The script will **auto-detect** if `cloudflared` or `ngrok` is available. Use `--install` to have it install missing software automatically (via `brew` on macOS or `apt` on Linux):
     ```bash
     # Auto-detect + Auto-install if missing
     nohup ./serve.sh --install > typewriter_serve.log 2>&1 &
     ```
   - *Note*: You can use `--port` if needed (default: 8644).

2. **Monitor the Log**:
   - Check `typewriter_serve.log` to find the tunnel URL (`.trycloudflare.com` or `.ngrok-free.app`).

### Phase 3: Reporting & Connection

1. **Inform the User**:
   - Provide the **Tunnel URL** clearly.
   - Instruct the user to navigate to this URL on their Kindle.
   - Remind them to check the `[CONNECTED]` status in the header.
   - Since the proxy handles the `Authorization` header, they should leave the API key blank in the browser settings UNLESS they change it.

### Phase 4: Verification

1. **Confirm Health**:
   - Use `curl -H "Authorization: Bearer <API_SERVER_KEY>" http://localhost:8642/v1/models` to verify the proxy is talking to the gateway.
   - If it returns JSON, the setup is successful.

## Reporting

When complete, provide a summary like:

> [!TIP]
> **Hermes Typewriter is Live!**
> 
> **Access URL**: `https://efforts-promised-rapids-jenny.trycloudflare.com`
> 
> **Instructions for Kindle**:
> 1. Open the Experimental Browser.
> 2. Go to the URL above.
> 3. Verify the `[CONNECTED]` status.
> 
> **Inference Status**: Online via Gateway (8642)

---

## Companion Skills

If you or the user would like to modify the frontend itself — adding new UI elements, adjusting the layout, changing the CSS design system, or extending JavaScript functionality — load the **`kindle-web-development`** skill first.

That skill contains an exhaustive, battle-tested reference for every browser constraint you will encounter: the ES2019 JavaScript ceiling, the flexbox `gap` bug, the animation ghosting problem, the 64 MB localStorage hard limit, touch target sizing, and much more. Any changes to `index.html`, `style.css`, or `app.js` **must** comply with those constraints or the Kindle browser will silently fail or crash.

```
skill: kindle-web-development
```
