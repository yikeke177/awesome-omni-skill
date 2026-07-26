# Skill conventions

## Scope

Treat each folder under `skills/<category>/<skill-name>/` as an independently shareable unit.

## Naming

- Use lowercase letters, digits, and hyphens.
- Keep names under 64 characters.
- Prefer short, action-oriented names.
- Make the folder name match the `name` in both `SKILL.md` and `metadata.yaml`.

## Required contents

Each published skill contains:

```text
skill-name/
├── SKILL.md
├── README.md
├── metadata.yaml
└── examples/
```

`SKILL.md` is the agent-facing instruction source. Its YAML frontmatter contains only `name` and `description`. Put versioning, categorization, authorship, and lifecycle data in `metadata.yaml`.

`README.md` is for people who want to understand, install, or share the skill. Keep it concise and avoid duplicating the full instructions.

## Metadata

- Start new skills at version `0.1.0` and status `draft`.
- Use ISO dates in `YYYY-MM-DD` format.
- Use one primary capability category.
- Add only useful search tags.
- Change status to `stable` only after testing realistic usage.

## Registry

Add every published skill to `registry/skills.yaml`. Use repository-relative paths with forward slashes.

Example:

```yaml
schema_version: 1
skills:
  - name: rag-debug
    path: skills/rag/rag-debug
    version: 1.0.0
    description: Diagnose failures across a RAG pipeline.
    category: rag
    tags:
      - retrieval
      - debugging
```

## Promotion workflow

1. Capture an idea and its provenance in `inbox/`.
2. Confirm that its license or source permits reuse.
3. Convert it into original, concise instructions using the template.
4. Add realistic examples and test the skill on a real task.
5. Update the registry and changelog.
6. Commit the skill and its registry entry together.

## Future extensions

Add `tests/`, `scripts/`, `references/`, or `assets/` only when a skill genuinely needs them. Introduce automated registry generation and evaluation after repeated manual work makes automation worthwhile.

