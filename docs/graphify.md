# Graphify

Graphify generated the repository knowledge graph from the local source corpus. The checked-out graph is:

```text
/root/git/personale/pi.dev/second-brain-stack/graphify-out/graph.json
```

Run Graphify 0.9.103 from the repository root. It reads `graphify-out/graph.json` by default:

```sh
graphify query "where is retrieval configured?" [--dfs] [--context C] [--seed X] [--budget N] [--depth N] [--graph PATH]
graphify path "src/chat-completions.js" "src/graph-projection.js" [--graph PATH] [--directed|--undirected]
graphify explain "src/chat-completions.js" [--all] [--graph PATH]
graphify affected "src/chat-completions.js" [--relation R] [--depth N] [--graph PATH]
graphify god-nodes [--top N] [--graph PATH] [--json]
graphify tree [--graph PATH] [--output HTML] [--root PATH]
graphify export html [--graph PATH] [--labels PATH] [--node-limit N] [--no-viz]
```

`graphify export <format>` also accepts `callflow-html`, `obsidian`, `wiki`, `svg`, `graphml`, `neo4j`, and `falkordb`. Use `graphify export <format> --help` for each format's options.

## `look` replacement

`look` is unavailable in Graphify 0.9.103. Use the supported graph commands instead:

- use `graphify query "<question>"` for a scoped subgraph;
- use `graphify path <source> <target>` for a relationship path;
- use `graphify explain <node>` for node context;
- use `graphify affected <node>` for reverse dependents;
- use `graphify god-nodes` for highly connected nodes;
- use `graphify tree` for the interactive tree view.

## Git hooks

`graphify hook install` installs or maintains hooks that refresh the graph after:

- commit (`post-commit`);
- checkout (`post-checkout`);
- merge (`post-merge`); and
- rewrite (`post-rewrite`, including rebase-style rewrites).

Graphify has no push hook. Pushing never regenerates the graph.

## Regeneration

For an incremental code-only update without an LLM, run this from the repository root:

```sh
graphify update .
```

For a complete code-only rebuild, run:

```sh
graphify extract . --code-only --out .
```

`graphify update` also accepts `--force` and `--no-cluster`.

The generated metadata files under `graphify-out/` are ignored; only `graphify-out/graph.json` is retained for version control.
