# skill-consolidator

An [Agent Skills](https://agentskills.io) skill that finds overlapping local skills, shows what each
one uniquely contributes, and merges approved clusters into one skill. Originals are archived first.

## How it works

1. **Phase 1, read-only audit.** Scans `~/.claude/skills/`, `.claude/skills/`, `~/.claude/commands/`
   and `~/.agents/skills/`. Reads frontmatter, instructions and bundled files, then prints
   clusters and a merge plan table. Writes nothing.
2. **Phase 2, safe merge.** After you approve specific clusters: back up to
   `~/.claude/archive/merged-skills-<YYYYMMDD>/`, write one merged `SKILL.md` (under 200 lines,
   bulky content in `references/`, all hard rules and scripts kept), then remove the old folders.

Conflict rules: [`references/merge-rubric.md`](skills/skill-consolidator/references/merge-rubric.md).

## Install

With the skills CLI:

```bash
npx skills add yahav10/skill-consolidator
```

As a Claude Code plugin, inside a session:

```text
/plugin marketplace add yahav10/skill-consolidator
/plugin install skill-consolidator@skill-consolidator
```

Or copy the skill alone:

```bash
git clone https://github.com/yahav10/skill-consolidator
cp -R skill-consolidator/skills/skill-consolidator ~/.claude/skills/
```

## Use

```text
/skill-consolidator
```

The skill is manual-only (`disable-model-invocation: true`). It will not run unless you call it.

## Layout

```text
.claude-plugin/plugin.json
skills/skill-consolidator/SKILL.md
skills/skill-consolidator/references/merge-rubric.md
```

## Example run

One real pass over a library of 123 skills across three roots. Two clusters merged and one duplicate
of a plugin skill archived.

| | Before | After |
|---|---|---|
| Active skills | 123 | 112 (-11) |
| Skills in the merged groups | 13 | 2 |
| Description text (always in the skill listing) | 2,910 chars | 207 chars (-93%) |
| `SKILL.md` text loaded on invocation | 179,280 chars | 7,670 chars (-96%) |
| Bytes on disk for those skills | 403,569 | 176,617 (-56%) |

What was merged:

- 5 LinkedIn engagement skills became one `li-engage`. Approval gates sit first in `SKILL.md`;
  the nine comment types and the triage buckets moved to `references/`.
- 7 frontend design rule sets became one `frontend-taste`. They contradict each other (font bans,
  icon sets, shadows), so the merge is a router that picks one preset, not a blend. Each rule set
  is kept verbatim as a reference file.
- 1 skill that duplicated a plugin skill (same 72 rule files) and 1 empty folder were archived.

Where the savings come from, honestly: the 12 merged skills grew by 3,209 bytes in total because every rule was
kept verbatim and a router was added. The byte drop is the removed duplicate (230,161 bytes). The
context savings are real but come from loading: only the small router loads on invocation, and one
reference loads on demand. One conflict (old skills said "never auto-post", another let the agent
submit an approved reply) was resolved by keeping the stricter reading and recorded in `MANIFEST.md`.

Numbers come from counting characters and bytes of the files before (from the archive) and after.

## License

MIT
