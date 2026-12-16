# Merge rubric

Rules for resolving conflicts when synthesizing a cluster into one skill.

## 1. Keep the stricter guardrail

When two skills disagree, the merged skill takes the more restrictive one.

| Conflict | Keep |
|---|---|
| "ask before X" vs "do X" | ask before X |
| MUST/NEVER vs "prefer"/"should" | MUST/NEVER |
| Gate requires tests + lint vs tests only | tests + lint |
| Lower numeric limit (lines, retries, scope) | the lower limit |
| Read-only vs may-write | read-only, unless the write step has its own approval gate |

Quote both originals in the Phase 1 report and in `MANIFEST.md`. If strictness is unclear
(rules differ in kind, not degree), ask the user. Do not pick silently.

This section applies when both rules cannot be followed at once. If both can, they are not in
conflict: keep both (section 6).

## 2. Preserve bundled scripts

- Copy every script under `scripts/` verbatim. Keep filename, exec bit and shebang.
- Two scripts with the same name and different content: keep both, suffix the source skill
  (`check-a.sh`, `check-b.sh`), and note it. Never pick one.
- Only edit script paths so they resolve from the merged skill. No logic changes in a merge.
- Scripts with side effects (network, delete, push) keep their original confirmation steps.
- Call each kept script from the workflow step its source skill used it in.

## 3. Descriptions under 150 chars

- Format: trigger first ("Use when ..."), no filler, no quotes that break YAML.
- The merged description must cover the triggers of all originals. If it cannot fit in 150 chars,
  the cluster is probably two jobs: split it.
- Count with `printf %s "$desc" | wc -c`.

## 4. Invocation mode

- If any original had `disable-model-invocation: true`, the merged skill keeps it.
- Slash-command-only skills and migrated `~/.claude/commands/*.md` files get
  `disable-model-invocation: true`.
- Never mix a manual-only skill into an auto-invoked one. Make them separate or make the result manual.
  Making it manual means the auto-invoked originals stop triggering on their own. Say which ones.
- Manual-only is per tool (see `tool-roots.md`). Codex ignores `disable-model-invocation`: it needs
  `agents/openai.yaml` with `policy.allow_implicit_invocation: false`. If any original had either
  switch, the merged skill gets both. `false` wins over `true`. Gemini CLI has no switch, so state
  that the merged skill can still be auto-invoked there.

## 5. Other frontmatter

- `allowed-tools`: union only if every original's tools are safe together; otherwise keep the
  narrower set and move the extra-tool steps to a note for the user.
- `name`: lowercase, hyphens, matches the folder. Prefer the most general existing name.

## 6. Structure

- `SKILL.md` under 200 lines. One ordered workflow, no duplicated steps.
- Move to `references/`: long examples, templates, tables, rationale. Link each from the body.
- Dedupe only exact or semantically identical rules. A rule that is merely similar is kept in
  both forms until the user agrees to reword.

## 6b. Skills that contradict by design

Style or preset skills (design aesthetics, tone-of-voice packs) often disagree on purpose: one bans
a font another recommends. Do not blend them and do not pick a winner. Merge into a router
`SKILL.md`: a preset table, a rule to pick exactly one preset, and a short list of rules all
presets share (each present in at least three sources). Keep every preset verbatim in `references/`.
Expect near-zero byte savings; the gain is loading only one preset at a time.

## 6c. Posting or acting rules

When one source says "never do X" and another lets the agent do X after approval, keep the stricter
reading as the default and narrow the exception to exactly what the permissive source covered.
Put the gates at the top of `SKILL.md`. Record both originals in `MANIFEST.md`.

## 6d. Mirrors across tools

Identical copies of one skill in several tool roots are one skill, not duplicates to retire.
Merging a mirror group changes what every listed tool sees. Name the tools, write the merged skill
to the shared root (`~/.agents/skills`), symlink it where a tool does not read that root, and
retire each mirror copy only after the user confirms the tool list. Copies that differ (an extra
`agents/openai.yaml`, a changed `SKILL.md`) are not mirrors: diff them and treat the differences
as unique content.

## 7. Never merge

- Plugin-provided, managed or third-party skills (not editable, overwritten on update). Full list
  of managed folders: `tool-roots.md`.
- Skills whose jobs differ even if keywords overlap.
- A project-scoped skill into a global one, or the reverse, without stating the scope change.

## 8. Archive and restore

- Archive: `~/.claude/archive/merged-skills-<YYYYMMDD>/`, verified with `diff -r` before removal.
- Every merge writes `MANIFEST.md` mapping originals to merged skill.
- Restore: run the manifest's command for each original, then delete the merged skill if needed.
- Symlinks are recorded in the manifest, not copied. A relative link breaks inside the archive.
