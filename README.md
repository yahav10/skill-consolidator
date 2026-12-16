<div align="center">

<img src="assets/hero.svg" alt="Five overlapping skills slide together into one merged skill, which connects to Claude Code, Codex, Gemini CLI, Antigravity, Cursor and Grok CLI" width="900">

# skill-consolidator

**Your skills folder has grown. Some of it says the same thing three times.**<br>
Find the overlap, keep every rule, merge it safely, and keep a backup of everything.

<a href="#works-with"><img alt="Claude Code" src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white"></a>
<a href="#works-with"><img alt="Codex" src="https://img.shields.io/badge/Codex-10A37F?style=for-the-badge"></a>
<a href="#works-with"><img alt="Gemini CLI" src="https://img.shields.io/badge/Gemini_CLI-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white"></a>
<a href="#works-with"><img alt="Antigravity" src="https://img.shields.io/badge/Antigravity-34A853?style=for-the-badge"></a>
<a href="#works-with"><img alt="Cursor" src="https://img.shields.io/badge/Cursor-000000?style=for-the-badge&logo=cursor&logoColor=white"></a>
<a href="#works-with"><img alt="Grok CLI" src="https://img.shields.io/badge/Grok_CLI-1D1D1F?style=for-the-badge"></a>

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/standard-agentskills.io-8A2BE2.svg)](https://agentskills.io)
[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-D97757.svg)](#install)
[![Release](https://img.shields.io/github/v/release/yahav10/skill-consolidator?color=2ea44f)](https://github.com/yahav10/skill-consolidator/releases)

</div>

---

## The problem

Skills pile up. You write one for code review, install another that also reviews code, then a third
that adds a checklist. Each one costs context every session, and when they disagree the model picks
one at random.

Merging them by hand is risky: the one rule that mattered lives in the skill you forgot to read.

## What this does

`skill-consolidator` is a two-phase skill. It never edits anything until you say which clusters to merge.

```mermaid
flowchart LR
    A[Scan every tool's<br/>skill roots] --> B[Read every skill<br/>and bundled file]
    B --> C[Cluster by job]
    C --> D[Merge plan table]
    D --> E{You approve<br/>named clusters?}
    E -- no --> Z[Nothing changes]
    E -- yes --> F[Back up originals<br/>and diff-verify]
    F --> G[Write one merged<br/>SKILL.md + references]
    G --> H[Retire old folders<br/>and re-verify]
```

### Phase 1: read-only audit

Scans the skill folders of every tool listed under [Works with](#works-with), user and project level.
It reads frontmatter, instructions, scripts and references, then reports:

- an inventory with symlinks resolved and identical copies grouped, so one skill is never counted twice
- a separate bucket for skills hiding in `.archive` or `.trash` folders that some tools still load
- clusters grouped by **shared job, not shared keywords**
- what each skill **uniquely** adds: hard rules, verification gates, bundled scripts
- conflicts, quoting both sides and naming the stricter one
- a risk rating per cluster

Illustrative output (skill names are made up):

| Cluster | Skills | Unique per skill | Conflicts | Risk |
|---|---|---|---|---|
| 1. Pull request review | `pr-review`, `review-fix`, `review-checklist` | `pr-review`: never checks out in the main tree. `review-fix`: re-verifies every finding. | none | low |
| 2. Commit workflow | `commit-gate`, `git-flow` | `commit-gate`: ledger filter before staging | "ask before push" vs "push when green" | high |

It ends with: *"Approve clusters by number to proceed."* Phase 1 cannot write a file.

### Phase 2: safe merge and archive

Starts only when you name specific clusters. For each one:

1. **Back up** every original to `~/.claude/archive/merged-skills-<YYYYMMDD>/` and verify with `diff -r`.
2. **Synthesize** one `SKILL.md`: the union of all hard rules, one ordered workflow, under 200 lines,
   long material moved to `references/`, scripts copied verbatim.
3. **Show** what was kept, merged and reworded. Conflicts you have not seen are not resolved silently.
4. **Retire** the old folders with guarded deletes, only after the archive is verified.
5. **Verify** frontmatter, line count, script presence and exec bits, and grep sibling skills for
   references to the removed names.

A `MANIFEST.md` in the archive maps every original to its new home, with copy-paste restore commands.

## Design principles

| Principle | In practice |
|---|---|
| **Stricter rule wins** | "ask before X" beats "do X". `MUST` beats "prefer". Both originals are quoted in the manifest. |
| **Never lose a script** | Bundled scripts are copied byte for byte. Same name, different content: keep both. |
| **Back up before touching** | Nothing is deleted until the archive copy passes `diff -r`. |
| **Explicit approval** | Approving cluster 1 is not approval for cluster 2. |
| **Don't blend contradicting styles** | Preset-style skills (design aesthetics, voice packs) become a router plus verbatim presets. |
| **Leave third-party alone** | Plugin-provided, managed and bundled skills are listed as not mergeable. |
| **Copies are one skill** | The same skill in three tools' folders is one mirror group. You see which tools lose it before anything is removed. |
| **Archive outside the skills folders** | Some tools scan recursively and would load the backup as live skills. |

The full conflict rules are in [`merge-rubric.md`](skills/skill-consolidator/references/merge-rubric.md).

## Works with

The skill follows the [Agent Skills](https://agentskills.io) format, which these tools read.
Folders and switches per tool are in [`tool-roots.md`](skills/skill-consolidator/references/tool-roots.md).

| Tool | Skill folder | Manual-only switch |
|---|---|---|
| Claude Code | `~/.claude/skills` | `disable-model-invocation` |
| Codex | `~/.agents/skills`, `~/.codex/skills` | `agents/openai.yaml` (included) |
| Gemini CLI | `~/.gemini/skills`, `~/.agents/skills` | none documented |
| Antigravity | `~/.gemini/config/skills`, `~/.agents/skills` | `disable-model-invocation` (plugin skills) |
| Cursor | `~/.cursor/skills`, `~/.agents/skills` | `disable-model-invocation` |
| Grok CLI | `~/.grok/skills`, `~/.agents/skills` | `disable-model-invocation` |

Tested against the installed CLIs: the user skill folders of Codex and Grok CLI, and the Codex
manual-only switch. The rest comes from vendor docs, plus the app code for Cursor.
Where a tool has no manual-only switch, the skill can be started by the model there. Phase 1 stays
read-only either way.

## Install

With the skills CLI, pick your tool with `-a` (`claude-code`, `codex`, `gemini-cli`, `cursor`,
`antigravity`, `grok`):

```bash
npx skills add yahav10/skill-consolidator -g -a codex
```

As a Claude Code plugin, inside a session:

```text
/plugin marketplace add yahav10/skill-consolidator
/plugin install skill-consolidator@skill-consolidator
```

Or copy the skill alone:

```bash
git clone https://github.com/yahav10/skill-consolidator
mkdir -p ~/.claude/skills
cp -R skill-consolidator/skills/skill-consolidator ~/.claude/skills/
```

## Use

```text
/skill-consolidator
```

In Codex, type `$skill-consolidator`. In Grok CLI and Cursor, `/skill-consolidator`. If you installed
it as a Claude Code plugin, the command is `/skill-consolidator:skill-consolidator`.

The skill is manual-only in Claude Code, Codex, Cursor and Grok CLI. It does not run on its own
there. Gemini CLI documents no such switch. Phase 1 is read-only, so it is safe to try on a library
you do not want to touch yet.

## A real run

One pass over a library of 123 skills across three roots. Two clusters were merged and one
duplicate of a plugin skill was archived.

| | Before | After |
|---|---|---|
| Active skills | 123 | **112** |
| Skills in the merged groups | 13 | **2** |
| Description text (always in the skill listing) | 2,910 chars | **207** (-93%) |
| `SKILL.md` text loaded on invocation | 179,280 chars | **7,670** (-96%) |
| Bytes on disk for those skills | 403,569 | **176,617** (-56%) |

- 5 overlapping workflow skills became one, with the approval gates first in `SKILL.md` and the
  longer reference material in `references/`.
- 7 frontend design rule sets became one router. They contradict each other on fonts, icons and
  shadows, so each is kept verbatim as a preset and only one loads per task.
- 1 skill that duplicated a plugin skill (same 72 rule files) and 1 empty folder were archived.
- 1 conflict ("never do this" versus "do it after approval") was resolved toward the stricter rule
  and recorded in the manifest.

**Where the savings come from.** The twelve merged skills grew by 3,209 bytes, because every rule was
kept and a router was added. The byte drop is the removed duplicate (230,161 bytes). The context
savings are real, but they come from loading less per invocation, not from deleting rules.

Counts are characters and bytes of the files before (read back from the archive) and after.

## Tested across tools

Two full merges were run in isolated home folders, each by a fresh agent following `SKILL.md` as written.
The test library had six mergeable skills spread over Claude Code, Codex, Cursor, Gemini CLI and the
shared root, with real traps: three identical copies, a symlink, two different scripts with the same
name, conflicting rules, both kinds of manual-only switch, a third-party skill and managed folders.

| Check | Result |
|---|---|
| Phase 1 changed skill files | none |
| Retired files with an exact archived copy (content and mode) | 12 of 12, both runs |
| Conflicts resolved to the stricter rule | all |
| Scripts after the merge | byte-identical, still executable |
| Third-party, managed and dot-folder skills | untouched |
| Codex and Grok CLI listings after the merge | old skills gone; Grok lists the new one; Codex hides it, because it is manual-only |
| Restore | original skills back, byte for byte, both runs |

The first run exposed gaps, which were fixed before the second: a symlink copied into the archive was
broken, and a skill outside the cluster still called a retired one. The agents also miscounted folders,
so the skill now counts with a command. That last change came after the second run.

Not tested live: what Cursor, Gemini CLI and Antigravity load.

## FAQ

**Will it delete my skills?**
Only after you approve a named cluster, after the backup passes `diff -r`. Restore is a `cp -RP`.

**Does it rewrite my rules?**
It keeps them. Exact duplicates are collapsed. Anything reworded or any conflict resolved is shown to
you before the old folders are removed.

**What about skills from plugins?**
They are overwritten on update, so the skill lists them as not mergeable and does not touch them.

**Does it work outside Claude Code?**
Yes. It scans the folders of Codex, Gemini CLI, Antigravity, Cursor and Grok CLI too. See
[Works with](#works-with). Merged skills go to `~/.agents/skills` when non-Claude tools need them,
with a symlink for Claude Code.

**I have the same skill in several tools. Will it delete them all?**
It treats identical copies as one skill, lists the tools that see it, and asks before removing any copy.

## Repository layout

```text
.claude-plugin/
  plugin.json          plugin manifest
  marketplace.json     lets /plugin marketplace add find it
skills/skill-consolidator/
  SKILL.md             the two-phase workflow (under 200 lines)
  agents/
    openai.yaml        Codex manual-only switch
  references/
    merge-rubric.md    conflict-resolution rules
    tool-roots.md      per-tool folders, switches, never-touch paths
LICENSE
```

## Contributing

Issues and pull requests are welcome. Please keep `SKILL.md` under 200 lines and put long material in
`references/`. Rule changes should explain which real merge exposed the gap.

## License

[MIT](LICENSE)
