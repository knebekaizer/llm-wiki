# Karpathy LLM Wiki Workspace

This repository is the personal workspace. The canonical wiki workflow lives in [`.llm-wiki-agent/AGENTS.md`](.llm-wiki-agent/AGENTS.md).

## Authority

Use `.llm-wiki-agent/AGENTS.md` as the source of truth for ingest, query, lint, graph, naming, and page format rules.

If there is any conflict between the nested workflow definition and this file, follow this file for path resolution and repository ownership, and follow the nested file for workflow behavior.

## Path Resolution

Apply the workflow to the root workspace directories in this repository:

- `raw/`
- `wiki/`
- `graph/`

Do not treat `.llm-wiki-agent/raw/`, `.llm-wiki-agent/wiki/`, or `.llm-wiki-agent/graph/` as the active knowledge base when operating from the repository root. Those paths belong to the nested workflow repo itself.

## Tools

The root `tools/` path is a compatibility entrypoint for the canonical scripts in `.llm-wiki-agent/tools/`. Commands such as `python tools/build_graph.py` should continue to target the root workspace data.

## Ownership

- Personal knowledge state lives at the repository root.
- Workflow code, prompts, and automation definitions live in `.llm-wiki-agent/`.
- Workflow changes should be made in the nested `.llm-wiki-agent` repository.
