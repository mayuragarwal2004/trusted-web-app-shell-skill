# Install prompt (copy → paste into your AI)

Give your coding agent the block below. It should install the skill on **your machine** without changing the skill’s contents.

**Repo:** https://github.com/mayuragarwal2004/trusted-web-app-shell-skill  
**Skill name:** `trusted-web-app-shell`  
**Paths in repo:** `skills/trusted-web-app-shell/` (canonical)

---

## Copy from here ↓↓↓

```
Install the Agent Skill from this repository into my environment so I can use it in future sessions:

https://github.com/mayuragarwal2004/trusted-web-app-shell-skill

Skill folder name (must match frontmatter name): trusted-web-app-shell
Canonical source path in the repo: skills/trusted-web-app-shell/ (SKILL.md + reference.md)

Do this yourself — run commands, create directories, and confirm success. Do not only print instructions.

Installation rules:
1. If `gh` is available (2.90+), preview then install:
   gh skill preview mayuragarwal2004/trusted-web-app-shell-skill trusted-web-app-shell
   Pick the correct --agent for my environment (cursor, codex, claude-code, github-copilot, gemini-cli, etc.). Use --scope user unless I am inside a git repo and asked for project-only scope.
   gh skill install mayuragarwal2004/trusted-web-app-shell-skill trusted-web-app-shell --agent <AGENT> --scope user
2. If `gh` is missing or auth fails, clone or fetch the repo and copy the entire folder skills/trusted-web-app-shell/ to the correct skills directory:
   - Cursor (user): ~/.cursor/skills/trusted-web-app-shell/
   - Codex / many agents (user): ~/.agents/skills/trusted-web-app-shell/
   - Claude Code (user): ~/.claude/skills/trusted-web-app-shell/
   - Project-wide (this repo): .agents/skills/trusted-web-app-shell/ or .cursor/skills/trusted-web-app-shell/
3. Do not edit SKILL.md during install. Folder name must be trusted-web-app-shell.
4. Report: which agent/harness you targeted, final path on disk, and how I should invoke the skill (e.g. /trusted-web-app-shell in Cursor).

If anything is ambiguous (which IDE I use, user vs project scope), ask once, then proceed.
```

## Copy to here ↑↑↑

---

## Shorter prompt (repo link only)

```
Install the agent skill at https://github.com/mayuragarwal2004/trusted-web-app-shell-skill (skill name: trusted-web-app-shell) for my IDE using gh skill install when possible, otherwise copy skills/trusted-web-app-shell/ into my user skills folder. Run the steps; confirm the install path.
```

---

## Project-only variant (skill lives in current repo)

Add this line at the end of the main block before sending:

```
Use --scope project and install under this workspace only (.agents/skills/ or equivalent), not my global home skills.
```

---

## Cursor marketplace variant

If they use Cursor and prefer the plugin UI, append:

```
Alternatively, if I use Cursor: remind me I can add marketplace from GitHub URL https://github.com/mayuragarwal2004/trusted-web-app-shell-skill (plugin: trusted-web-app-shell), or run gh skill install with --agent cursor.
```

---

## After install

- **Cursor:** Customize → Skills, or `/trusted-web-app-shell` in Agent chat  
- **Other agents:** invoke by skill name per that product’s docs  
- Full agent list: [INSTALL.md](INSTALL.md)