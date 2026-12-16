---
name: skill-consolidator
description: Scan, cluster, and merge overlapping local skills into one unified skill while archiving originals.
disable-model-invocation: true
---

# Skill Consolidator

Find local skills that overlap, show what each uniquely contributes, then merge approved clusters safely.
Two phases. Phase 1 never writes. Phase 2 runs only after explicit approval.

Conflict rules live in `references/merge-rubric.md`. Per-tool folders, manual-only switches and
never-touch paths live in `references/tool-roots.md`. Read both before Phase 2.

## Phase 1: Read-only audit and cluster

Never create, edit, move or delete any file in this phase.

1. **Scan** every user and project root in `references/tool-roots.md` (Claude Code, Codex, Gemini CLI,
   Antigravity, Cursor, Grok CLI, plus `~/.claude/commands`). Skip roots that do not exist; say which
   were missing. If a tool can list what it loads (`tool-roots.md` has the commands), use that to
   confirm. If you cannot run it, label the report "file inspection only".
   - Do not scan or list as mergeable anything on the never-touch list (plugin caches, `.system`,
     bundled, builtin, managed). Skills naming an upstream pack are "not mergeable". Packs often
     mark only some of their skills: if unmarked skills sit in the same mirror set as marked ones,
     list the cluster but ask where they came from. Do not merge them until the user answers.
   - Resolve symlinks. Two roots pointing at the same real path count as one skill.
   - **Mirror groups:** identical copies in several roots (`diff -rq` whole folders) count as one
     skill. Report the tools that can see it.
   - Skills under a dot-folder inside a skills root (`.archive`, `.trash`) are live in Grok CLI and
     maybe other tools. Report them as a separate bucket; never cluster or merge them.
2. **Read** each skill fully: frontmatter (`name`, `description`, `disable-model-invocation`, `allowed-tools`),
   body, and every file under `scripts/`, `references/`, `assets/`. Note line count and bundled files.
3. **Cluster** by shared job, not shared words. Signals: near-identical trigger descriptions, same
   workflow steps, same tools or commands, one skill that is a subset of another.
   Singletons are listed but never proposed for merge.
4. **Extract uniques** per skill: hard rules (MUST/NEVER), verification gates, bundled scripts,
   non-obvious domain facts. These are what Phase 2 must preserve.
5. **Report**:
   - Inventory: folders per root (a symlink counts under its real root), total folders, total
     distinct skills (a mirror group is one), broken or unreadable skills. Count with a command
     (`find`, `wc -l`), never by hand. Exclude never-touch and dot-folder skills from totals.
   - Mirror groups: skill, copies, tools that see it.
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
   Do not copy a symlink: its relative target breaks in the archive. Record its path and target in
   the manifest and archive the real folder it points to.
   Write `MANIFEST.md` there: date, cluster, original path to archive path, merged skill path, and
   the restore commands in run order: remove the merged skill, then one command per original
   (`cp -RP` for folders, `ln -s` for symlinks). Quote every path.
   Put the archive outside every skills root. Grok CLI would load it as live skills.
   For a mirror group, list the tools that will lose or keep the skill and get confirmation first.
2. **Synthesize** one `SKILL.md` using the rubric:
   - Union of all hard rules and gates; on conflict keep the stricter.
   - No duplicated steps. One ordered workflow.
   - Under 200 lines. Move long examples, tables and templates to `references/`, linked from the body.
   - Description under 150 chars, trigger-first.
   - Copy bundled scripts verbatim into `scripts/`; fix relative paths only. Never rewrite logic.
   - Manual-only: set every switch the target tools support (rubric 4). Say which tools have none.
   - Where the merged skill must reach non-Claude tools, write it to `~/.agents/skills/<name>` and
     symlink it from `~/.claude/skills/<name>`.
3. **Show the diff summary**: merged file, rules kept, rules dropped (should be none beyond exact
   duplicates), scripts carried over. Ask for a go-ahead if any rule was reworded or any conflict
   resolved, unless the user already approved that exact resolution.
4. **Retire originals.** Only after steps 1-3: remove old folders or files from active paths
   (`rm -r "${ROOT:?}/${NAME:?}"` the originals, guarded so an empty variable aborts; remove a
   symlink with plain `rm`, never `rm -r`; the archive holds the copy). Never touch plugin-managed paths.
   Commands (`~/.claude/commands/x.md`) merged into a skill are removed the same way.
5. **Verify.** Merged `SKILL.md` parses (frontmatter closed, `name` matches folder), line count < 200,
   every bundled script exists and keeps its exec bit, no leftover references to removed paths
   (`grep -r` the merged skill and sibling skills in every root for old names). A sibling outside
   the cluster that names a retired skill is now broken: report it and ask. If the user agrees,
   archive the sibling first, then change only that reference.
   Where a tool can list its skills, confirm the new one loads and the old ones are gone.
6. **Report** the archive path, the manifest's restore commands, and per tool what it gained and lost.

## Guardrails

- Phase 1 is read-only. No exceptions, no "small fixes".
- Never delete before the archive copy is verified.
- Never merge across a project skill and a global skill without saying the scope changes.
- Never edit plugin-provided, managed or third-party skills; list them as "not mergeable".
- Never remove a copy from one tool's root without saying which tools lose the skill.
- Never print secret values found in skill files; name the file only.
- If unsure two skills are the same job, leave them separate.
