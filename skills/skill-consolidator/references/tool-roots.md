# Tool roots

Where each agent tool loads skills, how to make a skill manual-only there, and which folders are
managed and must never be edited. Facts come from each vendor's docs (checked 2026-12). A live
check beats this file: if a tool can list what it loads (`grok inspect --json`,
`codex debug prompt-input "x"`), trust that output over this table and say so in the report.

## User-level scan roots

Scan every root that exists. Skip the rest and say which were missing.

| Tool | User roots | Project roots | Scan depth |
|---|---|---|---|
| Claude Code | `~/.claude/skills`, `~/.claude/commands` | `.claude/skills` | one level |
| Codex | `~/.agents/skills`, `~/.codex/skills` | `.agents/skills` (cwd up to repo root) | one level |
| Gemini CLI | `~/.gemini/skills`, `~/.agents/skills` | `.gemini/skills`, `.agents/skills` | one level |
| Antigravity | `~/.gemini/config/skills`, `~/.agents/skills` | `.agents/skills` | one level |
| Cursor | `~/.cursor/skills`, `~/.agents/skills` | `.cursor/skills`, `.agents/skills` | recursive |
| Grok CLI | `~/.grok/skills`, `~/.agents/skills`, and the `.claude`, `.cursor` and `.codex` skill roots | `.grok/skills`, `.agents/skills` and the same compat roots | recursive |

Notes:
- `~/.agents/skills` is the shared root. Codex, Gemini CLI, Antigravity, Cursor and Grok read it.
  Claude Code does not; give it a symlink: `~/.claude/skills/<name>` to `../../.agents/skills/<name>`.
- Gemini CLI is documented as replaced by Antigravity CLI. Scan both sets of roots.
- Cursor's docs now sit under the Grok Build brand but still use `.cursor/` paths.
- Recursive tools load every `SKILL.md` below the root, including folders named `.archive` or
  `.trash`. Report anything under a dot-folder in a skills root as its own bucket. Do not cluster it.
- Codex does not merge same-name skills: both appear in its selector. Other tools keep one by
  precedence. Either way, a same-name pair in two roots is a finding.

## Manual-only

| Tool | How |
|---|---|
| Claude Code, Grok CLI, Cursor | `disable-model-invocation: true` in `SKILL.md` |
| Codex | `agents/openai.yaml` with `policy:` then `allow_implicit_invocation: false` (explicit `$name` still works) |
| Antigravity | docs disagree: `disable-model-invocation` for plugin skills; `disable-slash-command` is a different switch and is NOT manual-only |
| Gemini CLI | no documented flag; `/skills disable <name>` is the only control |

A skill that must be manual-only gets every switch its target tools support. Where a tool has no
switch, say so in the merge report. Do not claim the skill is manual-only there.

## Never touch (managed or third-party)

- Codex: `~/.codex/skills/.system`, `~/.codex/plugins/cache`, `/etc/codex/skills`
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
