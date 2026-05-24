# Research Pivot Memo Workflow

Use this workflow when a project aborts a deadline, changes target venue, or
needs to reframe after new evidence or supervisor feedback.

## Purpose

A good pivot memo prevents panic-driven work. It should distinguish:

- what was learned;
- what remains reusable;
- what is no longer defensible;
- what evidence is needed for the next venue;
- what to stop doing.

## Inputs

Collect:

- current roadmap, journal, and decision records;
- accepted/candidate result packages;
- latest draft/story/claim ledger;
- supervisor or collaborator feedback;
- target venue requirements;
- recent closest-work papers if the user provides them or asks to compare.

For current literature or deadline facts, verify with browsing or primary
sources when accuracy could have changed.

## Memo Structure

```markdown
# Pivot Memo: <project> -> <new direction>

## Decision
One paragraph stating what is being stopped, continued, or reframed.

## Why The Pivot Is Correct
- venue-fit issue;
- method-strength issue;
- data/modality issue;
- deadline or integration issue.

## What Worked
- reusable datasets;
- experimental infrastructure;
- validated diagnostics;
- writing/registry/review process;
- negative results that clarify the next direction.

## What Did Not Work
- weak method novelty;
- missing modality or supervision;
- unstable baselines;
- over-engineered pipeline;
- unsupported claims.

## Reusable Assets
| Asset | Reuse | Conditions |
|---|---|---|

## New Research Question
State one narrow hypothesis that can become a paper.

## Minimum Viable Next Experiment
- data;
- model;
- baselines;
- metrics;
- expected evidence threshold;
- kill criteria.

## Venue Plan
- near-term artifact;
- medium-term venue;
- what must be true before submission.

## Stop List
- experiments or claims to stop pursuing.
```

## Quality Bar

The memo should be direct and specific. Avoid emotional overcorrection: a failed
deadline does not mean the work is worthless, and a promising idea does not mean
the current evidence supports a submission.

## Kill Criteria Examples

- The method does not beat a strong non-learned baseline with paired CI.
- Multimodal features do not improve same-label disambiguation.
- The benchmark cannot support the claimed task because labels are missing.
- The target venue requires robot or perception evidence that is unavailable.
- The method cannot be explained without a long sequence of engineering patches.

## Output Template

```markdown
**Decision**
...

**Reusable Assets**
- ...

**Main Gaps**
- ...

**Next Research Direction**
...

**30-Day Plan**
1. ...
2. ...
3. ...

**Stop Doing**
- ...
```
