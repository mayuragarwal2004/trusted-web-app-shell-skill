# trusted-web-app-shell

Agent skill for building **trusted web applications**: a React (or Vite) SPA inside a native WebView shell, with a JSON `postMessage` bridge, Android App Links / iOS Universal Links, and Firebase push (FCM/APNs).

**Default mental model:** one app, one store listing, one web origin. Multi-tenant white-labeling is documented as an optional add-on only.

Compatible with [Agent Skills](https://agentskills.io) (Cursor, Codex, GitHub Copilot, Claude Code, and others).

## Install

Repository: **[mayuragarwal2004/trusted-web-app-shell-skill](https://github.com/mayuragarwal2004/trusted-web-app-shell-skill)**.

### Cursor — from GitHub (share this repo URL)

1. Open **Customize** in the sidebar.
2. Choose **Add Marketplace** or **From GitHub Repository**.
3. Paste: `https://github.com/mayuragarwal2004/trusted-web-app-shell-skill`
4. Install the **trusted-web-app-shell** plugin (skill loads from `skills/`).

This repo includes [`.cursor-plugin/marketplace.json`](.cursor-plugin/marketplace.json) required for GitHub import.

### GitHub CLI — one command

Requires [GitHub CLI](https://cli.github.com/) v2.90+.

```bash
# Preview first (recommended)
gh skill preview mayuragarwal2004/trusted-web-app-shell-skill trusted-web-app-shell

# Install for Cursor, available in every project
gh skill install mayuragarwal2004/trusted-web-app-shell-skill trusted-web-app-shell --agent cursor --scope user
```

Restart Cursor, then find the skill under **Customize → Skills** or type `/trusted-web-app-shell` in Agent chat.

### Manual copy

```bash
git clone https://github.com/mayuragarwal2004/trusted-web-app-shell-skill.git
mkdir -p ~/.cursor/skills
cp -r trusted-web-app-shell-skill/skills/trusted-web-app-shell ~/.cursor/skills/trusted-web-app-shell
```

For one project only, use `.cursor/skills/` or `.agents/skills/` instead of `~/.cursor/skills/`.

## Contents

| Path | Purpose |
|------|---------|
| `skills/trusted-web-app-shell/SKILL.md` | Main skill (canonical) |
| `skills/trusted-web-app-shell/reference.md` | Bridge catalog, association files, optional white-label |
| `plugin/trusted-web-app-shell/` | Cursor plugin bundle (mirrors `skills/`) |

When editing, update `skills/trusted-web-app-shell/*` then copy into `plugin/.../skills/` if you change both (or run `npm run sync` after adding the script below).

```bash
cp skills/trusted-web-app-shell/* plugin/trusted-web-app-shell/skills/trusted-web-app-shell/
```

## License

MIT — see [LICENSE](LICENSE).