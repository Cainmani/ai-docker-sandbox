# AI CLI Tools Suite - Complete Guide

## Overview

The AI Docker CLI Manager automatically installs and manages a suite of AI command-line tools, providing a unified environment for AI development and interaction.

## Installed Tools

### Core AI Tools

| Tool | Command | Description | Documentation |
|------|---------|-------------|---------------|
| **Claude Code CLI** | `claude` | Anthropic's official CLI for Claude AI | [Claude Docs](https://docs.anthropic.com) |
| **GitHub CLI** | `gh` | GitHub's official command line tool | [GitHub CLI](https://cli.github.com) |
| **OpenAI Codex CLI** | `codex` | OpenAI's coding assistant CLI | [Codex CLI](https://github.com/openai/codex) |
| **OpenAI SDK** | `python3 -c "import openai"` | OpenAI Python SDK | [OpenAI Python](https://github.com/openai/openai-python) |
| **Google Gemini CLI** | `gemini` | Google's AI assistant CLI | [Gemini CLI](https://github.com/google-gemini/gemini-cli) |
| **Vibe Kanban** | `vibe-kanban` | Orchestrate AI agents in parallel via web UI | [Vibe Kanban](https://vibekanban.com) |
| **Playwright CLI** | `playwright-cli` | Opens pages in a headless Chromium for checks and screenshots | [Playwright CLI](https://github.com/microsoft/playwright-cli) |

## Quick Start

### First Time Setup

1. **Launch the environment:**
   ```bash
   # Run from Windows
   launch_claude.ps1
   ```

2. **Configure your tools:**
   ```bash
   # In the container terminal
   configure-tools
   ```

3. **Follow the interactive wizard to set up:**
   - Claude API key
   - GitHub authentication
   - OpenAI API key
   - OpenAI Codex CLI
   - Google Gemini API key

### Configuration Commands

| Command | Description |
|---------|-------------|
| `configure-tools` | Interactive configuration wizard |
| `configure-tools --status` | Check configuration status |
| `configure-tools --claude` | Configure Claude only |
| `configure-tools --github` | Configure GitHub CLI only |
| `configure-tools --openai` | Configure OpenAI tools |
| `configure-tools --all` | Configure all tools at once |

### Management Commands

| Command | Description |
|---------|-------------|
| `update-container-tools` | Update all CLI tools in container |
| `check-container-updates` | Check for available updates |
| `config-status` | View configuration status |

## Tool-Specific Configuration

### Claude Code CLI

```bash
# First time authentication
claude auth login

# Start using Claude
claude chat "Help me write a Python script"
```

### GitHub CLI

```bash
# Authenticate with GitHub
gh auth login

# Check authentication status
gh auth status

# Common operations
gh repo list
gh issue list
gh pr create
```

### OpenAI/GPT Tools

```bash
# Set API key (done via configure-tools)
export OPENAI_API_KEY="your-key-here"

# Use OpenAI Python SDK
python3 -c "from openai import OpenAI; client = OpenAI(); print('Connected!')"
```

### OpenAI Codex CLI

```bash
# Authenticate with OpenAI
codex auth

# Start coding with Codex
codex "Write a Python function to sort a list"
```

### Gemini CLI

```bash
# Set API key
export GEMINI_API_KEY="your-key-here"

# Use Gemini
gemini "Explain quantum computing"
```

### Vibe Kanban (AI Agent Orchestration)

Vibe Kanban is a web-based tool that lets you orchestrate multiple AI coding agents in parallel through a visual kanban interface.

**Launch from Windows GUI:**
1. Click "3. LAUNCH VIBE KANBAN" in the AI Docker Manager
2. Browser automatically opens to `http://localhost:3000`

**Launch from Terminal:**
```bash
# Start Vibe Kanban server (inside container)
HOST=0.0.0.0 PORT=3000 vibe-kanban

# Then open http://localhost:3000 in your Windows browser
```

**Supported Agents:**
- Claude Code (claude)
- OpenAI Codex (codex)
- Gemini CLI (gemini)
- GitHub CLI (gh)

### Playwright CLI (browser checks and screenshots)

Playwright CLI opens a page in a real, headless Chromium, clicks through it and saves screenshots, so an AI agent can review the rendered page rather than only its code.

```bash
playwright-cli open http://localhost:5173
playwright-cli screenshot --filename=/tmp/home.png
playwright-cli close
```

- **What it opens:** only the local app you are working on and the addresses your prompt names.
- **Browser:** the container sets `PLAYWRIGHT_MCP_BROWSER=chromium`, so it uses Playwright's own Chromium, installed at first start into `~/.cache/ms-playwright`. Other Playwright installs share that folder, and `ai-docker cleanup` offers its older builds. Over SSH, add `--browser=chromium` to `open`.
- **Browser profile:** kept in memory and lost when the browser closes. `open --persistent` keeps it, cookies included, on disk in the container until you run `playwright-cli delete-data` or rebuild.
- **Output folder:** it writes page snapshots to a `.playwright-cli/` folder in the folder where it runs. Run it outside your repos, or set `PLAYWRIGHT_MCP_OUTPUT_DIR` to a folder outside them.
- **Version:** the container holds it at the version that matches its Chromium. If it prints a notice to run `npm install -g @playwright/cli@latest`, don't: that breaks the pin. New versions come with container releases.
- **Agent skill:** set it up yourself with `playwright-cli install --skills`, run from your home folder (`cd ~` first), never inside a repo. It adds the skill under `~/.claude/skills` and a config under `~/.playwright`.

## Health, Rescue and Cleanup

### `ai-docker status`

A one-line summary appears every time a terminal opens, for example:

```
AI Docker 1.6.0 - tools OK - updates checked 2 days ago - Docker disk 22 GB used
AI Docker 1.6.0: ATTENTION - last update failed (pip) 1 day ago - run: ai-docker status
```

`ai-docker status` shows the details: each tool's version, the last update's result and failed stages, disk use, and the container's current RAM usage alongside its limit, and CPU limits, with the command that fixes each problem. `ai-docker doctor` checks network, DNS and logins.

Container RAM and CPU limits follow your chosen resource profile or existing WSL settings. Setup displays them before deployment. Use **Resources...** in the Windows launcher to edit the running container's limits and save them for future recreates; no image rebuild, container recreation or restart is needed. Limits cannot exceed the currently available WSL/Docker budget. Raising that budget in `.wslconfig` requires restarting WSL/Docker after saving work.

Task Manager's **VmmemWSL** includes the whole WSL VM, Docker, other WSL processes and Linux file cache. It is not this container's RAM usage; `docker stats --no-stream` in Windows PowerShell shows that. `home ~/src` means a separate folder inside the container. Your Windows AI_Work folder is `/workspace`. Missing optional folders say `not present`; `partial` means some paths could not be read.

### Before a rebuild: `ai-docker rescue-scan`

A rebuild, recreate or uninstall replaces the container's own disk: `/tmp`, `~/src` and the rest of the home folder. Your AI_Work folder and the named volumes (logins, Claude memory, SSH keys, router data) are kept.

`ai-docker rescue-scan` lists what would be lost: git repos with uncommitted, stashed, ignored or unpushed work (any branch or tag) or no remote, and any other file outside dependency folders and known tool state (including unknown hidden folders and links to files a rebuild deletes). A repo or folder that cannot be checked makes the scan incomplete. `ai-docker rescue-scan --copy` copies it into `AI_Work\_rescued\<date>_container_rescue_vX_XX`, verifies every file, and makes rescued repos independent of the originals. The setup wizard and uninstall run this check automatically before they remove or recreate the container; if the check fails or cannot read something, they stop rather than delete.

Unknown loose dotfiles also count as work; only known shell and tool state is skipped. A link explicitly pointing to a file in a normally skipped folder protects that file too. Directory links exclude nested named volumes when copied. If scan bookkeeping cannot be created, or a recursive directory link cannot be safely copied, the operation stops.

Tracked links that need a new target are adjusted in the rescued working tree so they resolve from the copy. Git keeps their original staged content and history; the adjustment appears as an unstaged change. The original and rescued targets are recorded in `.ai-docker-rescue-metadata/link-relocations.txt` inside the rescue folder. Keep the whole rescue folder together, since a link can point to another rescued item. Initialized submodules and copied Git working-tree settings are handled before the repositories are verified.

### `ai-docker cleanup`

`ai-docker cleanup` shows what can be removed and how much space it would free (estimates). `ai-docker cleanup --apply` asks group by group:

| Group | Default |
|---|---|
| npm and pip download caches | suggested |
| Old Claude Code versions (current and newest other kept) | suggested |
| Older Playwright browser builds | opt-in (a project may need one) |
| Clones in `~/src`, temporary virtualenvs, dependency folders in agent scratch | **report only** - listed, never deleted by cleanup |

### Returning the space to Windows

Deleting files inside the container does not shrink Docker's disk file on Windows. To reclaim the space (PowerShell on Windows):

1. With Docker running: `docker run --rm --privileged --pid=host alpine nsenter -t 1 -m -- fstrim -av`
2. Quit Docker Desktop, run `wsl --shutdown`, and check `wsl -l -v` shows everything Stopped. Back up the `.vhdx` first if you have the space - it holds your volumes.
3. In an Administrator PowerShell: `diskpart`, then `select vdisk file="%LOCALAPPDATA%\Docker\wsl\disk\docker_data.vhdx"`, `attach vdisk readonly`, `compact vdisk`, `detach vdisk`, `exit`.

Never use Docker Desktop's "Clean / Purge data" or `docker system prune --volumes` to free space: they delete your volumes.

## Auto-Update System

The system automatically checks for updates weekly. You can also manually trigger updates:

### Manual Update

```bash
# Check for updates
check-container-updates

# Apply updates
update-container-tools
```

### Update Schedule

- Automatic checks: every container start (in the background, only if the last check is 7+ days old), plus a weekly cron run (Sunday 2 AM) for containers that stay up
- Missed a week because the PC was off? The next start catches up; it never delays startup. Set `AI_DOCKER_STARTUP_UPDATE=0` in `docker/.env` to turn the startup check off.
- Results: `~/.ai-docker/update-status` records the last attempt, last successful check and update, and any failed stage
- Update types:
  - npm packages (Gemini CLI, Codex CLI, Vibe Kanban)
  - Python packages (OpenAI SDK)
  - System packages (GitHub CLI)
  - Not updated: Playwright CLI and the AI routers stay at their pinned versions until a container release

### Customize Update Schedule

```bash
# Change update interval (days)
export UPDATE_INTERVAL_DAYS=3

# Force update check regardless of interval
update-container-tools --force
```

## Environment Variables

The following environment variables are automatically configured:

| Variable | Description | Set By |
|----------|-------------|--------|
| `OPENAI_API_KEY` | OpenAI API key | configure-tools |
| `GEMINI_API_KEY` | Google Gemini API key | configure-tools |
| `PATH` | Includes ~/.local/bin and ~/.npm-global/bin | .bashrc |

## File Locations

| Type | Location | Purpose |
|------|----------|---------|
| CLI configs | `/home/$USER/.config/` | Tool configurations |
| API keys | `/home/$USER/.config/{tool}/` | Secure key storage |
| Installation marker | `/home/$USER/.cli_tools_installed` | Installation status |
| Version tracking | `/home/$USER/.cli_tools_versions` | Installed versions |
| Update logs | `/workspace/.ai-docker-cli/logs/update.log` | Update history |

## Troubleshooting

### Tool Not Found

If a tool command is not found:

1. Check installation status:
   ```bash
   config-status
   ```

2. Force reinstall:
   ```bash
   /usr/local/bin/install_cli_tools.sh --force
   ```

### Authentication Issues

For authentication problems:

1. Re-run configuration:
   ```bash
   configure-tools --[tool-name]
   ```

2. Check API key:
   ```bash
   echo $OPENAI_API_KEY  # Example for OpenAI
   ```

### Update Failures

If updates fail:

1. Check logs:
   ```bash
   cat /workspace/.ai-docker-cli/logs/update.log
   ```

2. Manual update:
   ```bash
   update-container-tools --force
   ```

### Network Issues

For tools requiring internet:

1. Check connectivity:
   ```bash
   curl -I https://api.github.com
   ```

2. Check DNS:
   ```bash
   nslookup api.openai.com
   ```

## Best Practices

1. **API Key Security:**
   - Never commit API keys to git
   - Use environment variables
   - Keys are stored securely in ~/.config/

2. **Regular Updates:**
   - Let auto-updates run weekly
   - Check for updates before major projects
   - Review update logs periodically

3. **Tool Selection:**
   - Use Claude for complex coding tasks
   - Use Codex for quick code generation
   - Use Gemini for general AI queries

4. **Resource Management:**
   - Monitor API usage
   - Set rate limits where possible

## Advanced Usage

### Combining Tools

```bash
# Use GitHub CLI with Claude
gh issue list | claude "Summarize these issues"

# Pipe commands through AI tools
cat error.log | claude "Analyze these errors and suggest fixes"
```

### Custom Aliases

Add to your `.bashrc`:

```bash
# Quick AI commands
alias ai-commit="claude 'Write a git commit message for these changes:' && git diff"
alias ai-explain="claude 'Explain this code:'"
```

## Support and Resources

- **Documentation:** `/workspace/ai-docker-sandbox/docs/`
- **Issues:** Report at GitHub repository
- **Updates:** Check release notes in update logs

## Version Information

To check installed versions:

```bash
# Individual tools
claude --version
gh --version
codex --version
gemini --version
```

## Security Notes

- All API keys are stored locally in your container
- Keys are never transmitted except to their respective services
- Container isolation protects your host system
- Regular updates include security patches

---

*Last Updated: February 2026*
*AI Docker CLI Manager v2.1*
