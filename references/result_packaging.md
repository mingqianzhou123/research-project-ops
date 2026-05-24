# Result Packaging Workflow

Use this workflow when raw experiment outputs need to become paper-facing
evidence.

## Inputs To Find

- Raw outputs: `results/`, `runs/`, logs, per-query JSONL, summaries, model
  checkpoints, generated tables.
- Protocol source: command, config, script, commit/hash if available, random
  seed, split definition, model/API version.
- Review trail: prior review files, decisions, accepted packages, superseded
  artifacts.

## Package Structure

Prefer a project-local convention such as:

```text
paper_results/
  candidates/
  accepted/
  superseded/
  registry/
  tables/
  figures/
```

Each package should include:

```text
metadata.md
source_pointer.txt
result.json or result.csv or summary.md
per_query.jsonl if needed for paired tests
```

## Metadata Checklist

Record:

- method name and version;
- dataset, split, query types, number of queries;
- metric definitions and primary metric;
- source artifact paths;
- command/config/script used to produce the result;
- model checkpoints or external API settings;
- random seed and hardware/runtime if relevant;
- intended paper table or claim;
- known limitations, parse/fallback/invalid rates, leakage checks;
- review status: candidate, accepted, diagnostic, appendix-only, superseded,
  do-not-cite.

## Registry Row

Use one row per paper-facing result. Recommended columns:

```text
result_id,status,method,dataset,split,query_types,n_queries,primary_metric,
primary_value,source_artifact,paper_use,review_file,supersedes,notes
```

Rules:

- Do not silently overwrite accepted results.
- If replacing an accepted result, create a new package, mark the old row as
  superseded, and state why the replacement is valid.
- If CI or per-query pairing is unavailable, say so in `notes`.
- If a result is a diagnostic upper bound or in-sample audit, label it clearly.

## Verification

Before promoting to accepted:

1. Source files exist and match the metadata.
2. Metrics in the package match raw outputs.
3. Split/query-type scope is explicit.
4. No known leakage or protocol bug is unresolved.
5. Claims are scoped to what the result actually supports.
6. Per-query files are available for paired CIs when a significance claim is
   made.

## Output Template

```markdown
**Packaging Result**
- Package: ...
- Status: candidate/accepted/diagnostic/...
- Source: ...
- Primary metric: ...
- Intended use: ...

**Checks**
- Source exists: pass/fail
- Metrics match: pass/fail
- Protocol clear: pass/fail
- Claim scope: pass/fail
- Remaining risks: ...

**Next Actions**
- ...
```
