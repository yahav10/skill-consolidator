# Tool roots

Where each agent tool loads skills, how to make a skill manual-only there, and which folders are
managed and must never be edited. Tools change: a live listing beats this file.

## User-level scan roots

Scan every root that exists. Skip the rest and say which were missing.

| Tool | User roots | Project roots | Nested folders | Dot-folders | Evidence |
|---|---|---|---|---|---|
| Claude Code | `~/.claude/skills`, `~/.claude/commands` | `.claude/skills` | no | no | docs |
| Codex | `~/.codex/skills`, `~/.agents/skills` | `.agents/skills` (cwd up to repo root) | yes | no | tested, 0.169.0 |
| Grok CLI | `~/.grok/skills`, `~/.agents/skills`, `~/.claude/skills`, `~/.cursor/skills` | same four | yes | **yes** | tested, 2026-12 |
| Cursor | `~/.cursor/skills`, `~/.agents/skills`, and the `.claude`, `.codex` and `.grok` skill roots | same | yes | unknown | docs and app code, 3.34 |
| Gemini CLI | `~/.gemini/skills`, `~/.agents/skills` | `.gemini/skills`, `.agents/skills` | unknown | unknown | docs |
| Antigravity | `~/.gemini/config/skills`, `~/.agents/skills` | `.agents/skills` | no | unknown | docs |

"Tested" covers user roots only. Project roots come from docs.

To list what a tool loads:
- Codex: `codex debug prompt-input "x"` (what the model sees, so manual-only skills are absent)
- Grok CLI: `grok inspect --json`

Notes:
- `~/.agents/skills` is the shared root. Every tool above except Claude Code reads it. Give Claude
  Code a symlink: `~/.claude/skills/<name>` to `../../.agents/skills/<name>`.
- Grok CLI does not read `~/.codex/skills`.
- Antigravity may also hold copies in `~/.gemini/antigravity/skills` and
  `~/.gemini/antigravity-ide/skills`. They are undocumented. Report them; do not merge into them.
- Gemini CLI is documented as replaced by Antigravity CLI. Scan both sets of roots.
- Grok CLI loads skills from `.archive` and `.trash` folders inside a skills root. Report anything
  under a dot-folder as its own bucket. Do not cluster it.
- Same-name skills in two roots are a finding: Codex shows both, other tools keep one by precedence.

## Manual-only

| Tool | How | Evidence |
|---|---|---|
| Claude Code | `disable-model-invocation: true` in `SKILL.md` | docs |
| Codex | `agents/openai.yaml` with `policy:` then `allow_implicit_invocation: false` (explicit `$name` still works). It ignores `disable-model-invocation`. | tested: hidden with the file, listed without it |
| Grok CLI | `disable-model-invocation: true` | docs |
| Cursor | `disable-model-invocation: true` | docs and app code |
| Antigravity | docs disagree: `disable-model-invocation` for plugin skills; `disable-slash-command` is a different switch and is NOT manual-only | docs |
| Gemini CLI | no documented flag; `/skills disable <name>` is the only control | docs |

A skill that must be manual-only gets every switch its target tools support. Where a tool has no
switch, say so in the merge report. Do not claim the skill is manual-only there.

## Never touch (managed or third-party)

- Codex: `~/.codex/skills/.system` (Codex overwrites edits here on start), `~/.codex/plugins/cache`, `/etc/codex/skills`
- Cursor: `~/.cursor/skills-cursor`, `~/.cursor/plugins`
- Grok: `~/.grok/bundled`, `~/.grok/managed-skills`, `~/.grok/workflows`
- Gemini and Antigravity: any `builtin` folder, `~/.gemini/config/plugins`, `~/.gemini/extensions`
- Claude Code: `~/.claude/plugins`
- Any skill whose frontmatter names an upstream pack (`origin:`, `source:`, `author:` of a third
  party). List it as "not mergeable".

## Mirrors

One skill is often copied into several roots as real folders, not symlinks. Compare whole folders
(`diff -rq`), not just `SKILL.md`: one tool's copy may carry extra files such as `agents/openai.yaml`.
Identical copies form one mirror group. Report it once, with the list of tools that can see it.

## Installing this skill in each tool

| Tool | Command |
|---|---|
| Any tool via the skills CLI | `npx skills add <owner>/skill-consolidator -g -a <agent>` with `<agent>` = `claude-code`, `codex`, `gemini-cli`, `cursor`, `antigravity` or `grok` |
| Claude Code plugin | `/plugin marketplace add <owner>/skill-consolidator` |
| Manual | copy `skills/skill-consolidator` into the tool's user root above |
