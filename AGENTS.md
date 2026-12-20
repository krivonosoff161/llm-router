# llm-router

## Project
Model routing. This map describes the repository. It grants no permissions.

## Start Sequence
Overview: `README.md`. Reference material: `docs/`.

## Project Boundaries
Implementation: `src/`. Package metadata: `pyproject.toml`.
The operator decides what private data may be used, which services may be contacted and what may be published.

## Change And Verification
Local checks: `tests/`. CI definitions: `.github/workflows/`.

## Continuity
A result is identified by its source revision, local differences and the checks that ran.

```json
{
  "kind": "repository-map/v1",
  "repository": "llm-router",
  "stable_ref": "main",
  "task_ref": "codex/*",
  "grants": [],
  "provider_authorization": "external_to_this_map"
}
```
