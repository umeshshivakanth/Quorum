> **Superseded (2026-12-11):** this config is for BMAD v4. The current BMAD uses a ticket tree and has no Scrum Master. See `bmad-agents.md`.

# BMAD setup for this repo

The planning documents are already sharded, so the BMAD agents can work from them directly.

After installing BMAD into this repo (`npx bmad-method install`), make sure `.bmad-core/core-config.yaml` points at these locations:

```yaml
prd:
  prdFile: docs/prd.md
  prdVersion: v4
  prdSharded: true
  prdShardedLocation: docs/prd
  epicFilePattern: epic-{n}*.md
architecture:
  architectureFile: docs/architecture.md
  architectureVersion: v4
  architectureSharded: true
  architectureShardedLocation: docs/architecture
devLoadAlwaysFiles:
  - docs/architecture/coding-standards.md
  - docs/architecture/tech-stack.md
  - docs/architecture/source-tree.md
devStoryLocation: docs/stories
qa:
  qaLocation: docs/qa
```

**Source of truth:** edit the sharded files in `docs/prd/` and `docs/architecture/`. The single-file `docs/prd.md` and `docs/architecture.md` are kept as snapshots of v0.4 / v0.2. Re-shard only if you edit the single files instead.

**Next step:** the SM agent drafts `docs/stories/0.1.*.md` from `docs/prd/epic-0-spike-broker-integration.md`.
