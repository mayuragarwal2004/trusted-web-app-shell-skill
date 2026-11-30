# Install `trusted-web-app-shell`

**Repository:** [github.com/mayuragarwal2004/trusted-web-app-shell-skill](https://github.com/mayuragarwal2004/trusted-web-app-shell-skill)  
**Skill name:** `trusted-web-app-shell`  
**Slug for CLI:** `mayuragarwal2004/trusted-web-app-shell-skill`

This skill follows the [Agent Skills](https://agentskills.io/specification) format (`skills/<name>/SKILL.md`).

### Let your AI install it

Open **[INSTALL_PROMPT.md](INSTALL_PROMPT.md)**, copy the prompt block, and paste it into your agent chat (Cursor, Codex, Claude Code, etc.). The agent should run `gh skill install` or copy files for you.

---

## Recommended: GitHub CLI (any supported agent)

Requires [GitHub CLI](https://cli.github.com/) **v2.90+** ([`gh skill`](https://cli.github.com/manual/gh_skill_install)).

### 1. Preview (read before install)

```bash
gh skill preview mayuragarwal2004/trusted-web-app-shell-skill trusted-web-app-shell
```

### 2. Install for your agent

Pick **one** `--agent` (see [full agent list](#supported-agents-gh---agent) below).

**Every project** (user scope — typical for personal skills):

```bash
gh skill install mayuragarwal2004/trusted-web-app-shell-skill trusted-web-app-shell \
  --agent <AGENT> \
  --scope user
```

**This repo only** (project scope — skill lives inside the git root):

```bash
cd your-project
gh skill install mayuragarwal2004/trusted-web-app-shell-skill trusted-web-app-shell \
  --agent <AGENT> \
  --scope project
```

At **project** scope, many agents (Cursor, Codex, Copilot, Cline, OpenCode, Warp, etc.) share **`.agents/skills/`** — installing once is enough for those hosts in that repo.

### 3. Interactive wizard (repo + agent + scope)

```bash
gh skill install
# Then choose: mayuragarwal2004/trusted-web-app-shell-skill → trusted-web-app-shell → your agent
```

### Pin a release or commit

```bash
gh skill install mayuragarwal2004/trusted-web-app-shell-skill trusted-web-app-shell@v1.0.0 --agent cursor --scope user
# or
gh skill install mayuragarwal2004/trusted-web-app-shell-skill trusted-web-app-shell --pin <tag-or-sha> --agent codex --scope user
```

### Update after upstream changes

```bash
gh skill update trusted-web-app-shell
```

---

## Supported agents (`gh --agent`)

Use the **value in the Agent column** as `--agent <value>`.

### Editors & mainstream coding agents

| Product | `--agent` | After install |
|--------|-----------|----------------|
| **Cursor** | `cursor` | Restart Cursor → **Customize → Skills**, or `/trusted-web-app-shell` in Agent chat |
| **Codex** (OpenAI) | `codex` | Skill under `~/.agents/skills/` (user) or `.agents/skills/` (project). Use in Codex CLI / compatible harness |
| **GitHub Copilot** | `github-copilot` | Copilot Coding Agent / VS Code flow that loads project or user skills |
| **Claude Code** | `claude-code` | Restart Claude Code; skills from `~/.claude/skills/` or `.claude/skills/` |
| **Continue** | `continue` | Continue extension skill paths |
| **Cline** | `cline` | Cline skill discovery |
| **OpenCode** | `opencode` | OpenCode agent skills dir |
| **Windsurf-style / Warp** | `warp` | Warp agent skills |

### Google, JetBrains, others

| Product | `--agent` |
|--------|-----------|
| **Gemini CLI** | `gemini-cli` |
| **Antigravity** | `antigravity` |
| **Antigravity CLI** | `antigravity-cli` |
| **Antigravity 2.0** | `antigravity2.0` |
| **Junie** (JetBrains) | `junie` |

### Agent platforms & CLI harnesses

| Product | `--agent` |
|--------|-----------|
| **Amp** | `amp` |
| **Augment** | `augment` |
| **IBM Bob** | `bob` |
| **CodeBuddy** | `codebuddy` |
| **Command Code** | `command-code` |
| **Cortex Code** | `cortex` |
| **Crush** | `crush` |
| **Deep Agents** | `deepagents` |
| **Devin** | `devin` |
| **Droid** | `droid` |
| **Firebender** | `firebender` |
| **Goose** | `goose` |
| **Grok** | `grok` |
| **iFlow CLI** | `iflow-cli` |
| **Kilo Code** | `kilo` |
| **Kimi Code CLI** | `kimi-cli` |
| **Kiro CLI** | `kiro-cli` |
| **Kode** | `kode` |
| **MCPJam** | `mcpjam` |
| **Mistral Vibe** | `mistral-vibe` |
| **Mux** | `mux` |
| **Neovate** | `neovate` |
| **OpenClaw** | `openclaw` |
| **OpenHands** | `openhands` |
| **Pi** | `pi` |
| **Pochi** | `pochi` |
| **Qoder** | `qoder` |
| **Qwen Code** | `qwen-code` |
| **Replit** | `replit` |
| **Roo Code** | `roo` |
| **Trae** | `trae` |
| **Trae CN** | `trae-cn` |
| **Zencoder** | `zencoder` |
| **AdaL** | `adal` |

### Catch-all

| Mode | `--agent` | Notes |
|------|-----------|--------|
| **Universal** | `universal` | When unsure; `gh` picks a portable layout |

Official list may grow — run `gh skill install --help` on your machine for the latest agents.

**Example one-liners:**

```bash
# Cursor (global)
gh skill install mayuragarwal2004/trusted-web-app-shell-skill trusted-web-app-shell --agent cursor --scope user

# Codex (global)
gh skill install mayuragarwal2004/trusted-web-app-shell-skill trusted-web-app-shell --agent codex --scope user

# Claude Code (global)
gh skill install mayuragarwal2004/trusted-web-app-shell-skill trusted-web-app-shell --agent claude-code --scope user

# Copilot (project)
gh skill install mayuragarwal2004/trusted-web-app-shell-skill trusted-web-app-shell --agent github-copilot --scope project

# Gemini CLI
gh skill install mayuragarwal2004/trusted-web-app-shell-skill trusted-web-app-shell --agent gemini-cli --scope user
```

---

## Manual install (no `gh`)

Clone once, then copy the **folder** `trusted-web-app-shell` (must contain `SKILL.md`), not the file alone. The folder `name` must match the skill `name` in frontmatter.

```bash
git clone https://github.com/mayuragarwal2004/trusted-web-app-shell-skill.git
SKILL_SRC="trusted-web-app-shell-skill/skills/trusted-web-app-shell"
```

### Where to copy

| Harness | User (all projects) | Project (one repo) |
|---------|---------------------|-------------------|
| **Cursor** | `~/.cursor/skills/trusted-web-app-shell/` | `.cursor/skills/trusted-web-app-shell/` or `.agents/skills/trusted-web-app-shell/` |
| **Codex** | `~/.agents/skills/trusted-web-app-shell/` | `.agents/skills/trusted-web-app-shell/` |
| **Claude Code** | `~/.claude/skills/trusted-web-app-shell/` | `.claude/skills/trusted-web-app-shell/` |
| **Agent Skills default** | Often `~/.agents/skills/` | `.agents/skills/` |

```bash
# Example: Cursor, user-wide
mkdir -p ~/.cursor/skills
cp -r "$SKILL_SRC" ~/.cursor/skills/trusted-web-app-shell

# Example: Codex, user-wide
mkdir -p ~/.agents/skills
cp -r "$SKILL_SRC" ~/.agents/skills/trusted-web-app-shell

# Example: this project only (shared by Cursor + Codex + others)
mkdir -p .agents/skills
cp -r "$SKILL_SRC" .agents/skills/trusted-web-app-shell
```

Restart the IDE or agent session so skills are rescanned.

---

## Cursor only: install as marketplace plugin

For teammates who prefer **Customize → From GitHub** instead of `gh`:

1. Open **Customize** in the sidebar.
2. **Add Marketplace** or **From GitHub Repository**.
3. URL: `https://github.com/mayuragarwal2004/trusted-web-app-shell-skill`
4. Install plugin **trusted-web-app-shell**.

Requires [`.cursor-plugin/marketplace.json`](.cursor-plugin/marketplace.json) in this repo.

---

## Verify

1. Skill folder exists and contains `SKILL.md` with `name: trusted-web-app-shell`.
2. In **Cursor**: Customize → Skills, or type `/trusted-web-app-shell`.
3. In **Codex / Claude Code / Copilot**: use that product’s skill picker or invoke by name per their docs.
4. Optional: `gh skill list` (if your `gh` build supports it).

---

## Security

Skills can include instructions that steer the model. Always **`gh skill preview`** (or read `SKILL.md` on GitHub) before installing. GitHub does not vet third-party skills ([CLI docs](https://cli.github.com/manual/gh_skill_install)).