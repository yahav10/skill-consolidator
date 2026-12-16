---
name: skill-consolidator
description: Scan, cluster, and merge overlapping local skills into one unified skill while archiving originals.
disable-model-invocation: true
---

# Skill Consolidator

Find local skills that overlap, show what each uniquely contributes, then merge approved clusters safely.
Two phases. Phase 1 never writes. Phase 2 runs only after explicit approval.

Conflict rules live in `references/merge-rubric.md`. Read it before Phase 2.

## Phase 1: Read-only audit and cluster

Never create, edit, move or delete any file in this phase.

1. **Scan** these roots. Skip any that do not exist; say which were missing.
   - `~/.claude/skills/*/SKILL.md`
   - `.claude/skills/*/SKILL.md` (current project)
   - `~/.claude/commands/*.md` (and nested `**/*.md`)
   - `~/.agents/skills/*/SKILL.md`
   Do not scan plugin caches (`~/.claude/plugins/`); those are not editable.
   Resolve symlinks. Two roots pointing at the same real path count as one skill.
2. **Read** each skill fully: frontmatter (`name`, `description`, `disable-model-invocation`, `allowed-tools`),
   body, and every file under `scripts/`, `references/`, `assets/`. Note line count and bundled files.
3. **Cluster** by shared job, not shared words. Signals: near-identical trigger descriptions, same
   workflow steps, same tools or commands, one skill that is a subset of another.
   Singletons are listed but never proposed for merge.
4. **Extract uniques** per skill: hard rules (MUST/NEVER), verification gates, bundled scripts,
   non-obvious domain facts. These are what Phase 2 must preserve.
5. **Report**:
   - Inventory: count per root, total, broken or unreadable skills.
   - One table per cluster:

   | Cluster | Skills (path) | Shared job | Unique per skill | Conflicts | Proposed name | Risk |
   |---|---|---|---|---|---|---|

   - Conflicts: where two skills give contradictory instructions, quote both and name the stricter.
   - Risk: low = pure subset or duplicate; med = overlapping with unique gates; high = conflicting
     rules or scripts with side effects.
6. **Stop.** End with: "Approve clusters by number to proceed to Phase 2."

## Phase 2: Safe merge and archive

Start only when the user names specific clusters. Approval of one cluster is not approval of others.
Never merge a cluster the user has not named.

For each approved cluster:

1. **Back up first.** Copy every original, whole folder or file, preserving structure, to
   `~/.claude/archive/merged-skills-<YYYYMMDD>/<original-root-label>/<name>/`.
   Use `cp -R`. Verify the copy (`diff -r`) before touching anything else. If the dir exists, add `-2`, `-3`.
   Write `MANIFEST.md` there: date, cluster, original path to archive path, merged skill path.
2. **Synthesize** one `SKILL.md` using the rubric:
   - Union of all hard rules and gates; on conflict keep the stricter.
   - No duplicated steps. One ordered workflow.
   - Under 200 lines. Move long examples, tables and templates to `references/`, linked from the body.
   - Description under 150 chars, trigger-first.
   - Copy bundled scripts verbatim into `scripts/`; fix relative paths only. Never rewrite logic.
3. **Show the diff summary**: merged file, rules kept, rules dropped (should be none beyond exact
   duplicates), scripts carried over. Ask for a go-ahead if any rule was reworded or any conflict resolved.
4. **Retire originals.** Only after steps 1-3: remove old folders or files from active paths
   (`rm -r "${ROOT:?}/${NAME:?}"` the originals, guarded so an empty variable aborts; remove a
   symlink with plain `rm`, never `rm -r`; the archive holds the copy). Never touch plugin-managed paths.
   Commands (`~/.claude/commands/x.md`) merged into a skill are removed the same way.
5. **Verify.** Merged `SKILL.md` parses (frontmatter closed, `name` matches folder), line count < 200,
   every bundled script exists and keeps its exec bit, no leftover references to removed paths
   (`grep -r` the merged skill and sibling skills for old names).
6. **Report** archive path and how to restore: `cp -R <archive>/<name> <original path>`.

## Guardrails

- Phase 1 is read-only. No exceptions, no "small fixes".
- Never delete before the archive copy is verified.
- Never merge across a project skill and a global skill without saying the scope changes.
- Never edit plugin-provided or third-party skills; list them as "not mergeable".
- Never print secret values found in skill files; name the file only.
- If unsure two skills are the same job, leave them separate.
