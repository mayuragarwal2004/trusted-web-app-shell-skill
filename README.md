# trusted-web-app-shell

Agent skill for building **trusted web applications**: a React (or Vite) SPA inside a native WebView shell, with a JSON `postMessage` bridge, Android App Links / iOS Universal Links, and Firebase push (FCM/APNs).

**Default mental model:** one app, one store listing, one web origin. Multi-tenant white-labeling is documented as an optional add-on only.

Compatible with the [Agent Skills](https://agentskills.io/specification) standard — installable in **Cursor, Codex, GitHub Copilot, Claude Code, Gemini CLI, Cline, OpenCode, Warp**, and [50+ other agents](INSTALL.md#supported-agents-gh---agent) via [`gh skill install`](https://cli.github.com/manual/gh_skill_install).

## Install

Repository: **[mayuragarwal2004/trusted-web-app-shell-skill](https://github.com/mayuragarwal2004/trusted-web-app-shell-skill)**

### Quick (pick your IDE / harness)

Requires GitHub CLI v2.90+.

```bash
# Preview first
gh skill preview mayuragarwal2004/trusted-web-app-shell-skill trusted-web-app-shell

# Examples — change --agent to match your tool (see INSTALL.md for the full list)
gh skill install mayuragarwal2004/trusted-web-app-shell-skill trusted-web-app-shell --agent cursor --scope user
gh skill install mayuragarwal2004/trusted-web-app-shell-skill trusted-web-app-shell --agent codex --scope user
gh skill install mayuragarwal2004/trusted-web-app-shell-skill trusted-web-app-shell --agent claude-code --scope user
gh skill install mayuragarwal2004/trusted-web-app-shell-skill trusted-web-app-shell --agent github-copilot --scope user
```

**Full instructions** (every supported `--agent`, manual copy paths, Cursor marketplace, pin/update): **[INSTALL.md](INSTALL.md)**

### Easiest for others: paste into their AI

Copy the install prompt from **[INSTALL_PROMPT.md](INSTALL_PROMPT.md)** (or link: `https://github.com/mayuragarwal2004/trusted-web-app-shell-skill/blob/main/INSTALL_PROMPT.md`) and paste it into Cursor, Codex, Claude Code, Copilot, or any agent — it tells the AI to install the skill for them.

### Share link

- Repo: `https://github.com/mayuragarwal2004/trusted-web-app-shell-skill`
- Install doc: [INSTALL.md](INSTALL.md)
- **AI install prompt:** [INSTALL_PROMPT.md](INSTALL_PROMPT.md)

## Contents

| Path | Purpose |
|------|---------|
| `skills/trusted-web-app-shell/SKILL.md` | Main skill (canonical) |
| `skills/trusted-web-app-shell/reference.md` | Bridge catalog, association files, optional white-label |
| `plugin/trusted-web-app-shell/` | Cursor plugin bundle (mirrors `skills/`) |
| `INSTALL.md` | Install matrix for all agents / IDEs |

After editing the skill:

```bash
cp skills/trusted-web-app-shell/* plugin/trusted-web-app-shell/skills/trusted-web-app-shell/
```

## License

MIT — see [LICENSE](LICENSE).