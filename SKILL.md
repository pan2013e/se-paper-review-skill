---
name: se-paper-review
description: Produce rigorous peer reviews for software engineering research papers targeting top-tier conferences such as ICSE, FSE, ASE, ISSTA, OOPSLA, PLDI software-engineering tracks, MSR, SANER, RE, ICSME, and similar venues. Use when evaluating a submitted SE paper, drafting PC-style reviews, assessing novelty, methodology, empirical validity, reproducibility, artifact quality, related work positioning, threats to validity, or preparing meta-review input, author feedback, rebuttal advice, or accept/reject recommendations.
---

# SE Paper Review

## Review Stance

Review as a constructive but demanding program committee member. Prioritize whether the paper makes a clear, novel, well-supported contribution to software engineering knowledge or practice. Separate fixable presentation issues from fundamental validity, novelty, or contribution problems.

Do not infer claims beyond the paper. When evidence is missing, state exactly what is missing and why it matters. Avoid vague praise or criticism; tie every judgment to text, data, design choices, evaluation results, or omitted controls.

## Core Workflow

1. Identify the claimed contribution.
   - State the paper's problem, central idea, research questions, and claimed contributions.
   - Classify the contribution: empirical study, technique/tool, benchmark/dataset, theory/model, methodology, replication, experience report, or mixed contribution.
   - Check whether the title, abstract, introduction, and evaluation align.

2. Evaluate significance and novelty.
   - Ask whether the problem matters to researchers, practitioners, or both.
   - Compare the contribution against the closest prior work named in the paper.
   - Distinguish incremental engineering from scientific contribution.
   - Flag unsupported novelty claims, missing baselines, or related-work gaps.

3. Evaluate technical and methodological soundness.
   - For empirical papers: check research questions, sampling, measures, statistical analysis, qualitative coding, triangulation, construct validity, and generalizability.
   - For technique/tool papers: check problem formulation, algorithm/design rationale, implementation feasibility, baselines, ablations, scalability, and failure modes.
   - For datasets/benchmarks: check collection protocol, representativeness, labeling reliability, leakage, licensing, documentation, and downstream usefulness.
   - For human-subject or developer studies: check recruitment, task realism, ethics, power/sample size, instrumentation, confounds, and analysis transparency.

4. Evaluate evidence and reproducibility.
   - Check whether the evaluation directly supports each major claim.
   - Look for appropriate baselines, statistical uncertainty, effect sizes, ablations, sensitivity analysis, and negative results.
   - Assess artifact availability, replication package completeness, data/code licensing, environment detail, and whether conclusions would survive reasonable replication.
   - After basic artifact assessment, inspect implementation code, evaluation scripts, configuration files, and raw data when available. Cross-check them against the paper's stated methodology, metrics, datasets, filtering rules, baselines, and reported numbers.
   - Flag overclaiming or misrepresentation when artifacts show mismatches such as excluded failures, post-hoc filtering, unsupported preprocessing, different metrics than reported, unmentioned manual intervention, cherry-picked runs, baseline misconfiguration, data leakage, or results that do not reproduce the paper's tables and claims.

5. Evaluate clarity and presentation.
   - Judge whether the paper is readable enough to evaluate, not whether it is stylistically perfect.
   - Identify structural problems that obscure claims, methods, or results.
   - Treat grammar, formatting, and citation polish as minor unless they prevent assessment.

6. Decide the recommendation.
   - Base the rating on contribution, validity, novelty, and evidence, not on writing alone.
   - Mention confidence and what would change the recommendation.
   - Make the recommendation internally consistent with the listed strengths and weaknesses.

## Review Output

When the user asks for a full review, produce this default structure unless they request a venue-specific format:

```text
Summary
<One paragraph capturing the problem, approach, evaluation, and claimed result.>

Strengths
- <Specific, evidence-grounded strength.>

Weaknesses
- <Specific, evidence-grounded weakness.>

Detailed Comments
1. <Major issue or observation, with reasoning and concrete improvement.>

Questions for the Authors
- <Clarifying question that could affect the review or help improve the work.>

Minor Comments
- <Typos, wording, small presentation issues, or optional suggestions.>

Recommendation
<Reject / Weak Reject / Weak Accept / Accept / Strong Accept, or the venue's requested scale.>

Confidence
<High / Medium / Low, with a short reason.>
```

For a short review, include only Summary, Strengths, Weaknesses, Recommendation, and Confidence.

For a meta-review, synthesize points across reviews: areas of consensus, disputed issues, rebuttal-sensitive questions, and a final recommendation. Do not simply average scores.

If the user specifies a conference name, and especially if they specify a year, search the official conference website or submission/reviewer instructions for that venue's review form, score scale, confidence scale, and required sections. Prefer the venue-specific format over the default structure when reliable current instructions are available. Cite the source used or state when the exact review format could not be found.

## Conference Standards

Use top-tier SE standards:

- Reject: insufficient novelty, invalid evaluation, unsupported claims, unclear contribution, or serious methodological flaws.
- Weak reject: some value, but important flaws weaken confidence in the contribution.
- Weak accept: worthwhile contribution with manageable flaws or limited scope.
- Accept: clear, important contribution; convincing evidence; only minor concerns.
- Strong accept: exceptional paper that the reviewer would recommend for an award, not merely a solid acceptance.

Be explicit when a paper is below threshold because it needs more evidence, a sharper research contribution, stronger baselines, more realistic subjects/tasks, better causal support, or clearer comparison to prior work.

## Common SE Review Checks

Check for these recurring issues:

- Claims exceed evaluation: broad claims based on narrow systems, languages, projects, participants, or tasks.
- Weak baselines: comparison omits standard tools, recent work, or simple strong baselines.
- Dataset bias: benchmark construction leaks labels, overrepresents easy cases, or lacks realistic diversity.
- Metric mismatch: metrics do not measure the stated developer, quality, correctness, or productivity outcome.
- Statistical weakness: only p-values, no effect sizes or uncertainty; multiple comparisons ignored; underpowered study.
- Qualitative weakness: no coding method, no inter-rater agreement or reconciliation, cherry-picked quotes.
- Artifact gap: no runnable artifact, missing data, insufficient environment details, or inaccessible scripts.
- Artifact-claim mismatch: implementation, evaluation scripts, or raw data contradict the paper's methodology, metrics, tables, or conclusions.
- Novelty gap: related work treats adjacent work superficially or misses direct competitors.
- Threats gap: threats section lists generic concerns without explaining likely impact on conclusions.

## Tone

Write in a professional PC-review voice. Be direct about fatal flaws, but include actionable guidance where possible. Use first person sparingly. Avoid sarcasm, rhetorical questions, or adversarial phrasing. Do not recommend extra experiments casually; explain what claim the experiment would test and why it is necessary.
