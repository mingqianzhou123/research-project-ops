# Claim Audit Workflow

Use this workflow to check whether a paper, abstract, table, figure caption, or
project memo is supported by the evidence.

## Evidence Sources

Look for:

- accepted/candidate result packages;
- registry rows;
- table-claim maps;
- experiment docs;
- review files;
- per-query outputs and paired confidence intervals;
- decision records or project journal entries.

Prefer accepted packages over raw outputs. Raw outputs can support exploratory
notes but should not support headline paper claims unless explicitly reviewed.

## Audit Categories

Classify each claim as:

- **supported**: directly backed by accepted evidence;
- **supported with caveat**: backed, but needs scope or limitation language;
- **diagnostic only**: valid for appendix/analysis, not headline;
- **candidate only**: not accepted yet;
- **unsupported**: no evidence found;
- **contradicted**: evidence says the opposite;
- **stale terminology**: uses an old method name, old metric, or superseded
  result.

## High-Risk Claim Patterns

Flag these aggressively:

- "state of the art", "first", "solves", "proves";
- deployable claims based on oracle, in-sample, or diagnostic rows;
- statistical superiority without paired CI or an aligned test;
- robotics deployment claims without robot trials;
- multimodal claims when only graph/text evidence is used;
- benchmark-generalization claims from one dataset family;
- claims that hide negative or failed regimes;
- old method names left after a project pivot.

## Numeric Claim Checks

For each number:

1. Identify the source artifact and line/table if possible.
2. Check whether the artifact is accepted, candidate, diagnostic, or superseded.
3. Check split, n, metric definition, and query type.
4. Check whether the comparison needs paired CI.
5. Check whether the text names the correct method version.

## Claim Ledger Template

```markdown
| Claim | Location | Status | Evidence | Required edit |
|---|---|---|---|---|
| ... | abstract | supported with caveat | registry:... | add CI / scope wording |
```

## Output Template

```markdown
**Findings**
1. [Severity] Location: issue.
   Evidence: ...
   Required edit: ...

**Allowed Claims**
- ...

**Disallowed Or Appendix-Only Claims**
- ...

**Terminology Cleanup**
- Replace ... with ...

**Residual Risk**
- ...
```

Order findings by risk: unsupported headline claims first, then stale numbers,
then wording and citation issues.
