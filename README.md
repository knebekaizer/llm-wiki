# Karpathy LLM Wiki Workspace

This repository is a personal LLM wiki workspace. The reusable workflow, prompts, and automation live in the vendored submodule at [`3d/llm-wiki-agent`](3d/llm-wiki-agent).

## Structure

- `raw/` — immutable source documents
- `wiki/` — compiled wiki pages maintained by the agent
- `graph/` — generated graph artifacts
- `tools/` — compatibility symlink to `3d/llm-wiki-agent/tools`
- `3d/llm-wiki-agent/` — canonical workflow repo, tracked as a submodule

## Instruction Files

The root instruction files are thin adapters:

- [`AGENTS.md`](AGENTS.md)
- [`CLAUDE.md`](CLAUDE.md)
- [`GEMINI.md`](GEMINI.md)

They direct the agent to use the canonical workflow definitions in `3d/llm-wiki-agent/` while operating on the root workspace data.

## Workflow Changes

Make workflow changes inside the submodule:

```bash
cd 3d/llm-wiki-agent
git status
```

Then update the submodule pointer in the outer workspace repo after committing there.

## Notes

- Existing commands like `python tools/build_graph.py` continue to work from the workspace root.
- The submodule README remains the authoritative product documentation for the reusable workflow itself.
